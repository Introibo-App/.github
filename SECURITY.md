# Security Policy

## Reporting a vulnerability

Please report security vulnerabilities **privately** — do not open a public issue for a security problem.

Use GitHub's **private vulnerability reporting** on the affected repository
(*Security → Report a vulnerability*), or email **security@directorium.org**.

Please include:

- the repository and version/commit affected,
- a description of the vulnerability and its impact,
- steps to reproduce (a proof of concept if you have one), and
- any suggested remediation.

We aim to acknowledge a report within **72 hours** and to provide a remediation timeline after triage. We
will keep you informed of progress and will credit you in the advisory unless you prefer to remain anonymous.

## Supported versions

Directorium is pre-1.0. Security fixes are applied to the latest released minor version of each repository.
Once 1.0 ships, this policy will name the specific supported version ranges.

## Scope

This platform serves liturgical reference data and has no user-account or payment surface in its open
components. The most security-relevant areas are the API service (`Api`), the website/admin (`Site`), and
the WordPress plugin (`Ordo`). The engine (`Core`) is a pure computation library with no runtime I/O.

## Non-security contact

For conduct reports or other confidential matters, the same **security@directorium.org** address may be used.
