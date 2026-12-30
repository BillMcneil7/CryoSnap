# Security Policy

## Supported Versions

Only the latest major release of **CryoSnap** receives active security updates and patches.

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Security Architecture

- **SHA-256 Integrity Enforcement:** Every snapshot generates a companion `.sha256` manifest. The `restore` command strictly refuses to extract archives if the digest is missing or altered.
- **Path-Traversal Protection:** Archive extraction uses safe data filtering (`filter="data"`) to prevent malicious archives from writing outside the target `--dest` directory.

## Reporting a Vulnerability

We take the security of our software seriously. If you discover a security vulnerability, please **do not** open a public issue.

Instead, report it privately using one of the following methods:

1. **GitHub Security Advisories:** Submit a private report via the **Security** tab of this repository (**Report a vulnerability**).

### What to Include
- Description of the vulnerability and potential impact
- Steps to reproduce or a minimal proof of concept
- Affected version (`v1.0.0`, OS, Python/PowerShell version)

## Response Timeline
- **Acknowledgment:** Within 48 hours of receiving your report
- **Initial Assessment:** Within 5 business days
- **Fix & Disclosure:** Coordinated patch release once a fix is verified
