# Security Policy

## Reporting a vulnerability

Use GitHub's private vulnerability reporting for this repository when
available. Do not open a public issue with credentials, tokens, private keys,
or sensitive paths.

## Safe use

An ignore rule is not a secrets-control boundary. Secret-bearing files should
also be excluded from local shells, build artifacts, and logs. If a secret was
committed, revoke it immediately before rewriting repository history.
