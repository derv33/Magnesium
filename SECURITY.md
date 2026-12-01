# Security Policy

## Supported Versions

Only the latest major release of **Magnesium** receives active security patches, dependency updates, and bug fixes.

| Version | Supported          |
| ------- | ------------------ |
| 1.0.0   | :white_check_mark: |
| < 1.0   | :x:                |

## Responsible Use & Authorization Disclaimer

**Magnesium** is a network discovery, packet inspection, and Bluetooth Low Energy (BLE) auditing utility intended strictly for authorized security assessments, diagnostics, and educational environments.

- Only run active scans, packet captures, or GATT probes on networks and devices you own or have explicit written authorization to audit.
- The maintainers assume no liability for misuse or unauthorized network scanning performed with this software.

## Reporting a Vulnerability

If you discover a security vulnerability in **Magnesium** (such as unsafe privilege elevation, arbitrary file write, command injection, or parser crashes when handling malformed packets/BLE advertisements):

1. **Do NOT open a public GitHub issue.**
2. Report it privately through GitHub's **Private Vulnerability Reporting** feature (*Security* → *Advisories* → *Report a vulnerability*) or contact the repository maintainer directly.
3. Include:
   - Affected version and operating system (Windows / Linux).
   - Step-by-step reproduction instructions or a sanitized sample packet/snapshot.
   - Potential security impact.

### Response Timeline

- **Initial Acknowledgment:** Within **48 hours** of receiving the report.
- **Triage & Status Update:** Within **5 business days**, confirming whether the issue is accepted and providing an estimated remediation window.
- **Patch & Disclosure:** Once a fix is released, a security advisory will be published crediting the reporter (unless anonymity is requested).
