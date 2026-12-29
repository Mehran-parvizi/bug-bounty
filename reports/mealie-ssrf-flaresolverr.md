# Mealie — SSRF guard bypass via FlareSolverr redirect

- **Status:** Reported (private advisory, pending disclosure)
- **Advisory:** GHSA-5gmf-vwff-4xjp
- **Severity:** High (CVSS 7.7)
- **Class:** CWE-918 Server-Side Request Forgery
- **Affected:** Mealie <= 3.33.0
- **Reported:** 2026-12-29

## Summary

When `SCRAPER_FLARESOLVERR_URL` is configured, an authenticated user can bypass the `safehttp` SSRF guard by supplying a URL that passes validation but returns a bot-challenge response. Mealie escalates the fetch to FlareSolverr, which follows redirects without re-validation, allowing access to loopback/private addresses and reading the response body.

Full details are withheld until the advisory is disclosed.
