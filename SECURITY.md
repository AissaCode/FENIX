# Security policy

## Reporting a vulnerability

Please do not open a public GitHub issue for a suspected security vulnerability, exposed credential, or private-data problem.

When private vulnerability reporting is enabled for this repository, use GitHub's **Report a vulnerability** flow from the repository's **Security** tab. Otherwise, contact the maintainer through the GitHub profile linked from this repository and describe the issue at a high level first; do not attach secrets, private exported data, or personal logs unless the maintainer provides a safe channel and asks for them.

## Scope notes for FENIX 4.0.0

The 4.0.0 APK was statically inspected before this release. The published APK:

- declares no `INTERNET` permission;
- sets `android:usesCleartextTraffic=false`;
- configures its Accessibility service with `canRetrieveWindowContent=false`;
- was verified with APK Signature Scheme v2 and v3 and `zipalign`;
- had no URLs, email addresses, IP addresses, API keys, passwords, or tokens found in the preliminary DEX string scan.

This is not a source-code audit. The source project is not included in this APK-only repository, so rebuilding and source-level verification are not yet possible from this repository alone.

One hardening item is tracked in the release documentation: the packaged APK sets `android:allowBackup=true`, so future releases should review Android backup rules for local habit and usage data.
