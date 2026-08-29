# Security policy

## Supported versions

STRATA Shell is experimental software. Use the latest Stable release for supported security updates.

## Reporting a vulnerability

Please use GitHub's private vulnerability-reporting feature for this repository if it is enabled. Do not open a public issue for a vulnerability that could:

- break sign-in or create a shell crash loop;
- bypass Explorer recovery;
- execute an unintended command;
- expose local files, credentials, tokens, or account data;
- cross an elevation or secure-desktop boundary; or
- allow untrusted WebView2 or CLI content to escape its intended boundary.

Include the affected release, Windows edition and version, reproduction steps, and observed impact. Redact account names, SIDs, paths, logs, and secrets that are not necessary to reproduce the issue.

If private reporting is unavailable, contact the repository owner through their GitHub profile and request a private channel before sharing details.

## Operational safety

- Test preview before default-shell activation.
- Keep `%USERPROFILE%\Strata Recovery\Return-To-Explorer.cmd` available.
- Keep passwords, API keys and other credentials out of public reports, screenshots, and diagnostic attachments.

See [Installation and recovery](docs/INSTALLATION.md) for supported activation and rollback.
