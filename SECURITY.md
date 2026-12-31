# Security policy

## Reporting a vulnerability

Please report vulnerabilities in private, not in a public issue: open the [Security tab](https://github.com/Acanthus-Dev/Ccf/security/advisories/new) of this repository and choose **Report a vulnerability**.

Include the package and version, what an attacker can do, and the smallest payload, schema or code that shows it. Please leave out private data.

Reports of special interest: a payload that makes a decoder hang, use memory beyond its limits, or fail with anything other than `CcfFormatException` (.NET) or `CcfFormatError` (TypeScript); a way around schema verification; one client's data reaching another.

## Supported versions

Fixes go into the latest release of the `Acanthus.Ccf.*` packages on NuGet and the `@acanthus/ccf-*` packages on npm. While the version is `0.x`, older releases do not get separate fixes.
