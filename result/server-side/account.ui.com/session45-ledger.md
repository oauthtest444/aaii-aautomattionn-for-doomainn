# Session 45 ledger — 2026-12-05

- Builds: account.ui.com unchanged (`index-D2KefnwA.js`, 5fd82858…f32ea). www.ui.com
  new Turbopack deploy `dpl=7a3f0ac4…`; full chunk-filename rotation but identical
  safety model (React/axios internals only, no app HTML sink; see client-side traffic).
- Fresh A email-OTP login succeeded; /user/self 200.
- Zendesk `search_tickets` / `search_ccd`: reachable but reCAPTCHA-gated (400 BAD_REQUEST
  "reCAPTCHA token was not provided"); no captcha bypass attempted. Unresolved.
- Zendesk lists requester-scoped: open `[]`, closed = A's own ticket, ccd `[]`.
- Stored-XSS renderer: only `html_body` is parsed (Zendesk-escaped); ticket `description`
  not parsed. Not Vulnerable (consistent with VULN-20261111-001).
- Message listeners safe (exact origin / parent + allowlist). CORS/clickjacking still
  need an attacker-controlled `https://*.ui.com` origin — none found.
- No new high-impact finding. confirmed-vuln.txt unchanged. No Discord notification.
