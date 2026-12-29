# Security Policy

## Reporting a vulnerability

Please do not publish exploit details, private diagnostic archives, device identifiers, or credentials in a public issue.

Use GitHub private vulnerability reporting / Security Advisories for this repository when available. Otherwise, contact the repository owner privately through the GitHub profile for `48ytw4q7zg-sudo`. Include the affected commit or release tag, minimal reproduction steps, and sanitized logs.

Reports are handled on a best-effort basis; no fixed response or remediation SLA is promised.

## Diagnostic-data privacy

Android bugreports and diagnostic ZIP files can contain personal data, device identifiers, network details, installed-app information, and usage traces. **Never attach an unredacted real diagnostic ZIP** to a public issue, pull request, test fixture, or CI artifact.

Use synthetic or carefully anonymized fixtures. Do not publish IMEI/serial numbers, account identifiers, Wi-Fi/network details, user paths, or screenshots containing private device data. The project is intended to analyze diagnostic data locally; avoid adding telemetry or network upload behavior without explicit review and documentation.
