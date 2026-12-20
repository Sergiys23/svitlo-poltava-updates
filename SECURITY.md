# Security policy

## Scope

This repository distributes public application binaries and signed public data. It is not a source-code repository and must never contain secrets.

## Reporting

Do not publish exploit details, credentials, tokens, private keys, or personal data in issues. Report suspected vulnerabilities privately to the repository owner through GitHub's private vulnerability reporting feature, if enabled.

## Trust rules

- Verify Ed25519 signatures before parsing or using signed manifests and schedules.
- Verify SHA-256 hashes before offering an APK for installation.
- Reject expired, malformed, unsigned, or incorrectly signed metadata.
- Never place private signing keys or deployment tokens in this repository.
- Keep APK signing keys separate from update-metadata signing keys.
