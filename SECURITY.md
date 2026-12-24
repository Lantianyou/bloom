# Security Policy

## Pre-Alpha Toolchain Notice

Bloom is built on **Blood `v0.0.22`**, which is currently a pre-alpha language and standard library.

In particular, Blood's pure-Blood cryptographic primitives (`std.crypto`), JWT implementation (`pkg/jwt`), and TLS stack (`pkg/tls`) are **unaudited** and should **not** be treated as production-hardened security boundaries. Bloom is currently intended for open-source development, architecture exploration, and local/controlled evaluation environments rather than production internet-facing enterprise deployments.

## Reporting a Vulnerability

If you discover a security vulnerability in Bloom (authentication bypass, WebSocket framing bugs, SQL injection, capability leaks, or local storage issues):

1. **Do not** open a public GitHub issue with exploit details.
2. Report it privately using GitHub Security Advisories:
   `https://github.com/Lantianyou/bloom/security/advisories/new`
3. Include a clear description of the issue, affected package(s), reproduction steps, and potential impact.

We will acknowledge reports promptly and coordinate a fix before public disclosure.
