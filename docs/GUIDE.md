# Opt-in guide: adding CCF to an ASP.NET Core API

CCF is an optimisation, never a dependency. JSON remains the default; a client gets CCF only when it asks for it with `Accept: application/vnd.ccf` (optionally `; features=d`). Everything CCF cannot serve is answered in JSON, so enabling it cannot break an existing client.

## 1. Before you start

- Measure first. CCF pays off on tables whose columns repeat, are numeric or are small ([benchmarks](BENCHMARKS.md): dictionary-mode decode 1.9x–5.8x faster than System.Text.Json source-gen in .NET across the four 500 and 5,000-row sets, and 11%–13% of the raw JSON size on repetitive data). It does **not** help payloads dominated by long, mostly unique strings ([when not to use CCF](BENCHMARKS.md#when-not-to-use-ccf)): compress CCF responses there, or keep those endpoints on JSON.
- Packages (MIT license): NuGet `Acanthus.Ccf.AspNetCore` on the server (it brings `Acanthus.Ccf.Core`), `Acanthus.Ccf.Client` for .NET callers, npm `@acanthus/ccf-client` for browsers and Node 20+ (and `@acanthus/ccf-typegen` for generated types). Namespaces match the package names (`using Acanthus.Ccf.AspNetCore;`; the core types are in `Acanthus.Ccf`). The NuGet packages need .NET 10 or .NET 11; see [framework support](FRAMEWORK-SUPPORT.md).

Install the server package:

```bash
dotnet add package Acanthus.Ccf.AspNetCore
```

## 2. Enable it

```csharp
builder.Services.AddControllers();
builder.Services.AddCcf();                 // options bind from the "Ccf" configuration section

var app = builder.Build();
app.MapControllers();
app.MapCcfSchemas();                       // GET /ccf/schemas/{id}: clients fetch schemas here
```

`AddCcf` adds the output formatter and the negotiation rule; nothing runs unless a request asks for CCF. `MapCcfSchemas` is required: a client that receives CCF fetches the schema once from the same origin and caches it forever (the id is a content hash).

Try it: `curl -H 'Accept: application/vnd.ccf; features=d' http://localhost:5000/products -o out.ccf` (the response `Content-Type` tells you what you got). In Development, set `Ccf:AllowQueryOverride` to `true` and use `?ccf=d` in a browser.

## 3. Choosing which endpoints serve CCF

| Endpoint kind | Default | How to opt in / out |
| --- | --- | --- |
| MVC controller action returning a supported type | CCF is available to clients that ask | Opt **out** per action or controller with `[Produces("application/json")]` (CCF is never offered there). |
| Minimal API | JSON only | Opt **in** per endpoint: `return CcfResults.Ok(value);` instead of `Results.Ok(value)`. |
| Unsupported type, `null`, a scalar, or data that fails to encode | JSON, automatically | Nothing to do. The reason is logged (category `Ccf`) and counted (`ccf.encode_failures`). |

Rollout order we recommend: one read-mostly list endpoint with repetitive columns, then the others, watching the [metrics](OBSERVABILITY.md) after each step. There is no global "off" switch needed: clients that stop sending the CCF `Accept` header get JSON immediately, and removing `AddCcf` returns the server to JSON-only.

## 4. Contract pitfalls

The schema mirrors what System.Text.Json would emit (names, order, nullability), with these differences to check on each type ([full table](ARCHITECTURE.md), section 5):

- **Enums mirror JSON.** An enum that your JSON options write as a string (`JsonStringEnumConverter` globally, or `[JsonConverter]` on the property or the enum type) is a CCF enum column with the same names, naming policy included. Any other enum is written as a number in JSON and is an integer column here (`int32` for the usual `int` enums), so the two contracts always agree. MVC and minimal APIs each follow their own JSON options. `[Flags]` enums written as strings, and enums with a custom converter, are JSON-only.
- **Decimals have a fixed scale.** `[CcfDecimal(scale)]`, else `Ccf:DefaultDecimalScale` (2). A value with more fractional digits than the scale makes the whole response fall back to JSON (counted as an encode failure), so set the scale to what the data really has.
- **Dates:** `DateTime`/`DateTimeOffset` become UTC datetimes with millisecond precision (the wire format stores whole milliseconds, so finer ticks are rounded down, while JSON keeps them). Where the finer part matters, send the value as a `long` of `Ticks` or as a string.
- **Unsupported members make the whole type JSON-only:** `object`, dictionaries, `JsonElement`/`JsonNode`, polymorphic types, `[Flags]` enums written as strings, `char`, `byte[]`, `TimeSpan`, `DateOnly`/`TimeOnly`, recursive types, nesting deeper than 8, custom `JsonConverter`s on a member.
- **Reference types without nullable annotations are treated as nullable.** Enable nullable reference types to get smaller non-nullable columns.
- **Hints:** `[CcfDelta]` on ids, counters and timestamps that grow steadily (delta-coded).
- **Lazy sequences** (`IEnumerable<T>`, EF queries) returned as the response are enumerated exactly once. Sequences nested inside an object are enumerated by the encoder and would be enumerated again by a JSON fallback; materialise them in the handler.
- **Naming.** CCF follows the JSON options of the path that serves it (MVC `JsonOptions` for controllers, `ConfigureHttpJsonOptions` for minimal APIs). If the two differ, the same type gets two schemas and ids, and a warning is logged at startup.

## 5. Pre-registering schemas (several instances)

Schemas are registered lazily the first time a type is encoded. Behind a load balancer a client may receive CCF from instance A and ask instance B for the schema before B has ever encoded that type, which gives a 404 and a JSON retry. Register at startup so every instance knows every schema:

```csharp
var registry = app.Services.GetRequiredService<ICcfSchemaRegistry>();
registry.Register<List<Product>>();            // MVC naming
registry.Register(typeof(List<Order>), registry.HttpSchemaOptions);   // a type served by minimal APIs
```

`Register` throws if the type is unsupported or its id collides with another schema, so a bad type fails at startup instead of in production. A schema's id changes whenever the type's schema changes; during a rolling deployment both versions' schemas must stay reachable, which holds as long as each instance registers its own types at startup.

## 6. HTTP infrastructure

- **Caches and CDNs must honour `Vary: Accept`.** CCF sends it on every response to a request that mentioned `application/vnd.ccf` and on JSON responses of CCF-capable endpoints. A cache that ignores `Vary` can serve CCF to a JSON client.
- **Schema endpoint:** `Cache-Control: public, max-age=31536000, immutable` on hits; 404s are not cacheable. It must be reachable on the **same origin** as the API (clients refuse schemas that arrive after a cross-origin redirect).
- **Compression:** the CCF format applies none (out of scope), but HTTP response compression works on it exactly as on JSON, and compressed CCF is 44–61 % of compressed JSON on repetitive data (78–84 % on mostly unique strings; [benchmarks](BENCHMARKS.md)). ASP.NET Core's response compression does not include `application/vnd.ccf` by default; add it:

  ```csharp
  builder.Services.AddResponseCompression(o =>
      o.MimeTypes = ResponseCompressionDefaults.MimeTypes.Append("application/vnd.ccf"));
  app.UseResponseCompression();
  ```

  The parameter (`; features=d`) does not affect matching. Browsers and Node `fetch` decompress transparently; a .NET `HttpClient` needs `AutomaticDecompression` on its handler, as for compressed JSON. Compressing over HTTPS has the usual BREACH considerations (`EnableForHttps`); they are the same as for JSON.

## 7. Configuration reference

Bound from the `Ccf` section of configuration (`appsettings.json`, environment, …) and/or `AddCcf(o => …)`. Validated on start.

| Option | Default | Meaning |
| --- | --- | --- |
| `DictionaryThreshold` | `0.5` | A string column uses dictionary mode when fewer than this fraction of its present values are distinct and the client allowed feature `d`. `0 < x <= 1`. 0.5 is the conformance default; other values produce valid but non-reference bytes. |
| `DefaultDecimalScale` | `2` | Scale of `decimal` properties without `[CcfDecimal]`. 0–18. |
| `Limits.MaxRows` | `100000` | Most rows in any one table, root or child. A larger response is served as JSON. |
| `Limits.MaxPayloadBytes` | `33554432` | Largest payload (32 MiB). |
| `Limits.MaxStringBytes` | `1048576` | Longest single string (1 MiB). |
| `SchemaPathPrefix` | `/ccf/schemas` | Route prefix of the schema endpoint; clients use the same default. Must start with `/`. |
| `AllowQueryOverride` | `false` | `?ccf=d` requests CCF without an `Accept` header. Honoured only in the Development environment. |

In code, `Limits` is an init-only object: `o.Limits = new CcfLimits { MaxRows = 50_000 };`.

## 8. Clients

There are clients for .NET and for TypeScript. Both ask for CCF, fetch and check the schema, and fall back to JSON. Any other client keeps getting JSON.

### .NET

```bash
dotnet add package Acanthus.Ccf.Client
```

```csharp
using Acanthus.Ccf.Client;

using var http = new HttpClient { BaseAddress = new Uri("http://localhost:5000") };
var products = await http.GetFromCcfAsync<List<Product>>("/products");
```

To set options, create one `CcfClient` and keep it, because it holds the schema cache:

```csharp
var client = new CcfClient(http, new CcfClientOptions { SchemaPathPrefix = "/ccf/schemas" });
var products = await client.GetAsync<List<Product>>("/products");
```

### Browser and Node

```bash
npm install @acanthus/ccf-client
```

```ts
import { createCcfClient, IndexedDbSchemaCache } from "@acanthus/ccf-client";

interface Product { id: number; name: string; price: number }

const ccf = createCcfClient({
  baseUrl: "http://localhost:5000",
  schemaCache: new IndexedDbSchemaCache(), // browsers only: keeps schemas across page loads
});
const products = await ccf.get<Product[]>("/products");
```

- `int64` and `uint64` values beyond 2^53 throw a `RangeError`, because a JavaScript number cannot hold them exactly. Pass `int64: "bigint"` to receive them.
- `decimal` values become numbers. Pass `decimal: "string"` for the exact digits.

`@acanthus/ccf-typegen` writes the TypeScript interfaces for you, from a schema file or its address:

```bash
npx @acanthus/ccf-typegen schema-Product.json -o product.ts
```

### When a client falls back to JSON

A client repeats the request once and asks for JSON when:

- the payload is damaged, or the schema cannot be fetched or does not match its id;
- in .NET, your type cannot hold the data but JSON might, for example a `double` property for a `decimal` field. The warning in the log names the field. Correct the type, because every call costs a second request until you do.

This happens only for `GET` and `HEAD`, and for requests you mark as safe to repeat (`IsIdempotent` in .NET, `idempotent: true` in TypeScript). For any other request the error reaches your code. HTTP errors such as 404 or 500 are never repeated.

## 9. Seeing CCF in OpenAPI and Scalar (optional, development)

`Acanthus.Ccf.Scalar` makes CCF visible in your OpenAPI document and in the Scalar API reference:

```csharp
builder.Services.AddOpenApi(o => o.AddCcf());
app.MapCcfViewer();                                  // POST /ccf/decode + script, Development only
app.MapScalarApiReference(o => o.WithCcfViewer());   // the "CCF decode" toggle
```

Operations whose response type has a CCF schema list an `application/vnd.ccf` response (minimal APIs must declare `Produces<T>()`). In Scalar, send a request with `accept: application/vnd.ccf`: with the **CCF decode** toggle OFF (default) you see the raw binary response, with it ON the decoded JSON; the toggle applies to the next request. The decode endpoint has no authentication and is mapped only in Development unless you enable it and protect it (`MapCcfViewer(o => o.EnableOutsideDevelopment = true).RequireAuthorization(...)`). The [package README](../dotnet/src/Acanthus.Ccf.Scalar/README.md) has more.

## 10. Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Always JSON although `Accept: application/vnd.ccf` is sent | Minimal API without `CcfResults.Ok`; `[Produces("application/json")]`; an unsupported type (check the debug log of category `Ccf`); a JSON range with higher `q` listed explicitly; the proxy strips `Accept`. |
| `ccf.encode_failures` rising | Decimal with more digits than its scale, a null in a non-nullable column, a limit exceeded. The warning log names the schema id and reason. |
| Client logs "repeating the request as JSON" | The payload failed to decode, your type cannot hold the data (.NET; the warning names the field), or the schema fetch failed (404 behind a load balancer: pre-register schemas; redirect to another origin; cache/proxy altering bytes). |
| Times differ slightly between JSON and CCF | CCF stores whole milliseconds and JSON keeps finer ticks. See [contract pitfalls](#4-contract-pitfalls). |
| Other JSON and CCF values differ | A naming-policy mismatch between the MVC and minimal-API options (check the startup warning), or a custom converter CCF does not know about (such types are JSON-only, so this should not happen: report it). |
