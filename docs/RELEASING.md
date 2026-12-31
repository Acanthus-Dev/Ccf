# Releasing

For maintainers. The version rules are in [`VERSIONING.md`](VERSIONING.md).

## Releasing to nuget.org

`.github/workflows/release.yml` publishes the four NuGet packages when a version tag is pushed. The npm packages are not published by it.

One-time setup:

1. On nuget.org, under **Trusted Publishing**, add a policy: repository owner `Acanthus-Dev`, repository `Ccf`, workflow file `release.yml`, environment `nuget`. The policy names the repository, so update it if the repository is renamed.
2. In the GitHub repository settings, create the environment `nuget` **with required reviewers** before pushing the first tag. GitHub creates a missing environment by itself, without reviewers.
3. Add the repository variable `NUGET_USER` with the nuget.org profile name (not an email address).

Each release:

1. Set `VersionPrefix` in `dotnet/src/Directory.Build.props` (and the version of the npm packages, which share the number) and merge to `main`.
2. Tag that commit and push the tag: `git tag v0.1.0 && git push origin v0.1.0`. A pre-release adds a suffix, such as `v0.1.0-preview.1`; the part before it must still equal `VersionPrefix`.
3. The workflow checks the tag, builds, tests and packs. Approve the `publish` job to push to nuget.org.

The npm packages are published by hand, from the tagged commit, by a member of the `acanthus` organization on npm. The client goes first, because typegen depends on it:

```bash
cd js && npm ci && npm run build && npm test
npm publish --workspace packages/client --tag latest    # npm asks for an explicit tag on pre-releases
npm publish --workspace packages/typegen --tag latest
```

npm may hold an upload as *staged* until a maintainer approves it with two-factor authentication, on npmjs.com or with `npm stage approve <stage-id>`. Until then a new package shows only an empty `0.0.0-stage` version. The release is done when `npm view @acanthus/ccf-client dist-tags` shows the new version as `latest`.

Use `--tag next` for a pre-release once a stable version exists.

A published version cannot be replaced, only unlisted; fix a bad release with a new version.

## The website

[acanthuslabs.org/ccf](https://acanthuslabs.org/ccf/) takes its docs, changelog and benchmark table from the latest release tag, so a documentation fix reaches it with the next release. Before you tag, check that the changelog has an entry with today's date. When NuGet and npm show the new version, press "Run workflow" in the `AcanthusLabs` repository.

These files are published there: `docs/GUIDE.md` (one page for each of its ten sections), `BENCHMARKS.md`, `SPEC.md`, `OBSERVABILITY.md`, `VERSIONING.md` and `FRAMEWORK-SUPPORT.md` in `docs/`, `CHANGELOG.md`, and the first benchmark table of `README.md`. Do not rename them, change the number of sections in the guide or add images without changing the site too.
