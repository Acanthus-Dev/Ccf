# Framework support

The NuGet packages support .NET 10 and .NET 11. The TypeScript packages support Node 20 or later and current browsers.

| Package | Runs on |
| --- | --- |
| `Acanthus.Ccf.AspNetCore` | ASP.NET Core on .NET 10 and .NET 11 |
| `Acanthus.Ccf.Client` | .NET 10 and .NET 11 |
| `Acanthus.Ccf.Core` | .NET 10 and .NET 11 |
| `Acanthus.Ccf.Scalar` | ASP.NET Core on .NET 10 and .NET 11 |
| `@acanthus/ccf-client` | Node 20 or later, current browsers |
| `@acanthus/ccf-typegen` | Node 20 or later |

Every .NET test runs on both .NET versions. The TypeScript tests run on Node 20 and 22, and in Chromium, Firefox and WebKit.

## Not supported

- **.NET 8 and .NET 9.** Both reached the end of their support in November 2026.
- **.NET Standard 2.0**, and with it .NET Framework, Mono and Unity.
- **Other languages.** There is no client for Java, Python, Swift or Kotlin.

An application on one of these can still call an API that uses CCF. It does not ask for the format, so it gets the same JSON as before, without the smaller responses.

## If you need another framework

[Open an issue](https://github.com/Acanthus-Dev/Ccf/issues) and say which framework you use, and whether you need the server or only a client. Support can be added later without a breaking change. The rules for adding and dropping a runtime are in the [versioning policy](VERSIONING.md).
