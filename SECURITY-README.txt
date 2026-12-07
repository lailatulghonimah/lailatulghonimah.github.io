SECURITY NOTES – LAILATUL GHONIMAH PORTFOLIO

1) GitHub Pages deployment
- The Content-Security-Policy and Referrer-Policy are included as HTML meta policies in index.html.
- GitHub Pages does not currently support custom HTTP response headers. Therefore the root _headers file is NOT enforced by GitHub Pages.
- Do not assume X-Frame-Options, X-Content-Type-Options, Permissions-Policy, HSTS, or header-based frame-ancestors are active while hosted directly on github.io.

2) If deploying to Cloudflare Pages later
- Place this _headers file in the published output directory. Cloudflare Pages reads it and applies the response headers.
- HSTS is appropriate only when the domain is HTTPS-only and all relevant subdomains support HTTPS. Review before enabling includeSubDomains on a custom domain.
- For the existing inline JavaScript and inline CSS, the CSP currently allows 'unsafe-inline'. This is a compatibility compromise. A stricter policy would require moving inline scripts/styles to external files or using generated hashes/nonces.

3) The _headers file is provided as a future hosting configuration, not as an active GitHub Pages setting.
