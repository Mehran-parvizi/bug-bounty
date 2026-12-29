# Testing Methodology

A repeatable process for authorized security testing.

## 1. Scope

- Read the program policy and confirm what is in scope.
- Note excluded assets, rate limits and rules of engagement.
- Never test outside the defined scope.

## 2. Reconnaissance

- Enumerate subdomains and endpoints within scope.
- Identify technologies, frameworks and versions.
- Map authentication and authorization flows.

## 3. Mapping

- List all input points: query parameters, headers, cookies, JSON bodies, file uploads.
- Identify state-changing requests and privileged actions.
- Note where user-controlled data reaches a sink.

## 4. Testing checklist

- Access control: IDOR, missing function-level checks, privilege escalation.
- Authentication: enumeration, weak flows, token handling.
- Injection: SQLi, XSS, command injection, SSTI.
- Server-side: SSRF, file upload, path traversal.
- Client-side: CSRF, DOM XSS, open redirect.
- Business logic: price manipulation, workflow bypass.

## 5. Validation

- Reproduce every finding at least twice.
- Confirm the impact with evidence.
- Distinguish confirmed impact from potential impact.

## 6. Reporting

- Use the report template.
- Include clear steps to reproduce, impact and remediation.
- Redact secrets, tokens and personal data.

## 7. Ethics

- Test only within authorized scope.
- Do not access, modify or exfiltrate data beyond what is needed to demonstrate the issue.
- Report findings responsibly.
