# Security policy

## Reporting a vulnerability

Please **do not** open a public GitHub issue for a security problem.

Email **contact@mosagix.com** with:

- the repository and, if possible, the commit or file
- a short description of the impact
- steps to reproduce, without a weaponized exploit

We will acknowledge receipt, assess the report, and follow up. Please give us a reasonable window before any public disclosure.

## Scope

This policy covers software published under [github.com/mosagix](https://github.com/mosagix), including mosagix.com and Mosagix products.

Out of scope: social engineering, physical attacks, and denial of service against production.

## Secrets

Never commit API keys, `.env` files, credentials, or private keys. If a secret is leaked, rotate it first, then tell `core`.
