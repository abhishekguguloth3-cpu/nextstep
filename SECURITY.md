# Security notes

This starter is a static browser app. It does not have user accounts, a server, a database, payments, or an API key. Saved paths use local browser storage only. Do not put private student records or credentials in this version.

The page includes a restrictive Content Security Policy meta tag, a strict referrer policy, local JavaScript, and safe `rel="noopener"` on external links. Treat user-entered text as untrusted: the guide escapes angle brackets before displaying it. Keep dependencies minimal and review any future external script or embed before adding it.

For a public deployment, configure security headers at the hosting layer (including CSP, HSTS, `X-Content-Type-Options: nosniff`, and an appropriate `Permissions-Policy`), use HTTPS, update dependencies, and test the deployed configuration. `frame-ancestors` cannot be enforced from a meta CSP; set it as an HTTP response header. If adding real AI, accounts, or student data, use a secured server-side API, authentication, rate limits, input/output validation, consent, and a privacy review. Never expose an AI provider secret in browser JavaScript.

No website can be guaranteed unhackable. These controls reduce common risks; they do not replace deployment and ongoing security review.
