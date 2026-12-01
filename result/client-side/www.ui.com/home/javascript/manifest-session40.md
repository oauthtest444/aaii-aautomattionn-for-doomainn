# JS Manifest — www.ui.com deploy check (Session 40)

Deploy `dpl=b1fe294d1888dcd6095127bd6b12bcccf9f29471`; retrieved 2026-12-01T01:45Z.
This is a **new deploy id** vs Sessions 34-39 (`dpl=d6fbc335af54cb2739a6c9ebd9f765dc52426e14`),
but the 36 initial `/_next/static/chunks/*.js` bodies are **byte-identical** to the
Session 34 manifest (36/36 same SHA-256; 0 changed, 0 new). No new code.

Sink counts unchanged for the currently served account/www builds:
- `account.ui.com` `assets/index-D7cQ-F1j.js`: innerHTML 23,
  dangerouslySetInnerHTML 18, eval/new Function/document.write/insertAdjacentHTML/
  srcdoc/outerHTML 0; no DOMPurify/sanitizer library. All sinks library-internal;
  only app-level HTML parser is the Zendesk `html_body` html-react-parser (escaped
  server-side; VULN-20261111-001 stays Not Vulnerable).
- `www.ui.com`: no app-level URL-driven source/sink in the initial chunks.

Access: `https://www.ui.com/` HTML + 36 chunks via curl with a desktop Chrome UA.
