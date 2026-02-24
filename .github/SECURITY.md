# Security policy

## Our commitment

Security matters for the Studio Camera website. The application handles OAuth authentication, subscription verification, webhook processing, and user data, so we prioritize secure defaults, encrypted communication, and safe session handling.

## Supported versions

The Studio Camera website is currently in early development. Security fixes are provided for the `main` branch (latest commit). Once the site reaches general availability, we'll publish a more detailed support matrix.

## Reporting a vulnerability

Please use GitHub Private Vulnerability Reporting (Security Advisories) on this repository. If that's unavailable, email us directly.

- **Email:** security@studio-camera.com
- **Subject:** `[SECURITY] <short summary>`
- **Include:**
  - Affected version or commit
  - Impact and attack scenario
  - Reproduction steps or proof of concept (keep it safe and minimal)
  - Any mitigations you're aware of

**Don't include real credentials, API keys, or tokens in reports.** Use synthetic values only.

### What to expect

- **Acknowledgment:** within 48 hours
- **Initial triage:** within 7 days
- **Fix timeline:** depends on severity and complexity

### Severity levels

| Severity | What it means | Examples |
|----------|--------------|----------|
| Critical | Remote code execution, auth bypass, credential exfiltration | OAuth token leak, session hijack, arbitrary code execution |
| High | Privilege escalation, significant data exposure, session fixation | Unauthorized API access, subscription bypass, webhook forgery |
| Medium | Limited impact, requires specific conditions or user interaction | Stored XSS, CSRF on non-critical endpoints, timing side-channels |
| Low | Minor issues, information disclosure with minimal impact | Verbose error messages, missing security headers |

Critical and high issues get patched immediately. Medium and low issues are addressed in the next release unless the risk changes.

## Coordinated disclosure

We follow coordinated disclosure. Please don't publish details until a fix is available, unless we agree otherwise.

## For contributors

If you're contributing code, keep these in mind:

- Never commit secrets, private keys, API tokens, or credentials.
- All external communication must use TLS.
- Validate and sanitize all user input. Use parameterized queries for database access.
- Security-relevant changes need tests, documentation updates, and threat model notes where applicable.
