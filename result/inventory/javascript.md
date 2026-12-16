# JavaScript Inventory

| URL | SHA256 | Route | Tested | Notes |
|-----|--------|-------|--------|-------|
| https://account.ui.com/assets/index-BAUIMHQa.js | 29983e5e6456bd59b9c4ecbf8283cecf80afca76bbed01b48be19b092855c18a | all account.ui.com | yes | 7.1MB single bundle; Session 5 full-bundle sink pass (18 dangerouslySetInnerHTML, 4 message listeners, redirect sinks AC-gated) |
| https://account.ui.com/assets/index-CYDY7PBp.js | 14c9788ebdf32e9a2d9763821836589c4703e5910a2aade9f5e55ffce2d14a1b | all account.ui.com | yes | Session 14 current build (7,150,439 B); same routes/99 API paths; new MFA/chat paths; no new app sink |
| https://unifi.ui.com/main-0.4943c3d68170aaef.js | 43393b8a50cbef169c920d7fca36bc920cbb3774426fb06e85076205d35b9209 | Site Manager | yes | Session 14 build; account-bridge origin `.endsWith(".ui.com")`, `navigation.requested` host/path validated |
| https://www.ui.com/microsite/static/index-D-lz99wc.js | 851df604e5c21167cf0149398de31407dcef62953a4882c26ab5958e348f9ec2 | www home | yes | no URL-driven source; static-config redirect |
| https://www.ui.com/microsite/static/Landing-BaDyOaz_.js | be75267c9ec1564ff7bc6314b897dfce964aa0a554003976d6ea374d317be719 | www home | yes | no sinks |
| https://www.ui.com/microsite/static/layout-CgCwx8Gc.js | 2e611cc883b237f44314bd83bc5b361ef35498a8df146f8fca4c0c8ea6709f7a | www home | yes | no sinks |
| https://www.ui.com/microsite/static/index-BfxHSOgp.js | 0722ab3b72947505fffdf3b406b68d957e204215c00a26489eba112c8eae58f9 | www home | yes | Session 15/16 current build (934,244 B); HTML sinks static/i18n; download `link` https+allowlist |
| https://unifi.ui.com/main-0.2678141fb293ea0d.js | 5bccf419e7c7f1c80db476fb3c96cd1e329c38b0036a78fd562c9d2293993a1b | Site Manager | yes | Session 16 build (459,495 B); bridge origin `.endsWith(".ui.com")`, uid portal host constrained, no new sink |
| https://unifi.ui.com/main-7.89817c7552da11f1.js | c9b7ad08ce1ef1ce9a6d5a1aa67c53475cd1cddcef225d4cde0dc9c7cab61083 | Site Manager | yes | Session 16 build (1,774,615 B); same validated bridge/navigation logic; `?link=` stored only |
| https://account.ui.com/assets/index-DUlTrD1u.js (S26) | a26e5447814525949b83fe3e5b39dde4d2145fddfad86f6fd96596782b680f5c | account-frame bridge | yes | Session 26 re-audit of `VS/FS/IS/LS/RS/WS/KS`, `Rw/Gge/Wge/kw/Yge`, Megaphone `$$`, popup `lIt`: outbound PII only to https+ui.com/ubnt.com/uisp.com parents (`'*'` non-prod only); inbound requires `source===parent`+`kw(origin)`; no sink. Build unchanged from S18+. |
| https://unifi.ui.com/main-2.99fff016d6b090e8.js | (unchanged S16 build) | Site Manager invite/SW | yes | Session 26: invite `role` forward unchanged (VULN-20261114-001); SW fetch proxy same-origin scoped |
| https://unifi.ui.com/main-3.3960a4e87c585ec0.js | (unchanged S16 build) | Site Manager sync | yes | Session 26: `BroadcastChannel` user-sync same-origin only |
| https://account.ui.com/assets/index-YVfMK5j0.js | 5cb23f647dd2ec363085f9c31da9c8d6d7fc64c0d15811f9fb129a97316c7bfa | all account.ui.com | yes | Session 28 current build (6,961,507 B): 99 API paths + sink counts identical to index-DUlTrD1u.js; redirect validator identical (`ubnt.com/ui.com/uisp.com` + http/https); added strings only Sentry 11.x messages + inline passkey SVG assets -> dependency bump |
| https://www.ui.com/_next/static/chunks/* (36 initial chunks, dpl cf2ef489…) | n/a | www Next.js | yes | Session 28 redeploy: only query source `appview` (inert); message listeners are axios library internals; download allowlist `dl.ubnt.com/dl.ui.com/fw-download.ubnt.com` unchanged |

## Session 30 (2026-11-26) — new builds
| URL | SHA-256 | Notes |
|-----|---------|-------|
| https://account.ui.com/assets/index-CGj0vhTX.js | 970b5e85d8ffc487ace4411370a024fb8f7fa696ecea35157d26f417dd9c7375 | 7,278,468 B; adds CyberSecure (6 API paths on ips/billing, new route); sinks/validator unchanged |
| https://unifi.ui.com/main-0.b06362b80fbfc61f.js | d2ea5d543f196b3834a8ab78d33ff8418a9b6aa761ee3518e985e41defc5d048 | Site Manager new deploy; API paths unchanged |
| https://unifi.ui.com/main-7.8d401a13358c5b3e.js | 43cafdad00fb552b476909e0f65faecece40dc65aa3c88cbeb450be7c5c0658a | Site Manager new deploy |
| https://unifi.ui.com/runtime.393f084b414f2652.js | 275eb2e0bcaa4907e42e50bff399efdbdd8d6d272d343962172fe767be2ebcae | runtime |
| https://unifi.ui.com/chunk-resolve-legacy-pseudonym-sweep.e88f3e91.js | aa64d07ba8582fd1effc96b470667a4cf345cb2ee693a5f064f41c16d763ba87 | legacy pseudonym IndexedDB/localStorage sweep; no user input |
| https://www.ui.com/ (Next.js) | dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60 | 36 initial chunks; no new source/sink; `?link=` inert |

## Session 33 (2026-11-27) — account bundle rebuild
| URL | SHA-256 | Notes |
|-----|---------|-------|
| https://account.ui.com/assets/index-D7cQ-F1j.js | f75b4c9c740a61e5794cd7a707e81d17dad65972fe8349a39c3da8fa82fd303a | 7,279,731 B; 116 API path literals and sink counts identical to index-CGj0vhTX.js (innerHTML 23, dangerouslySetInnerHTML 18, eval/new Function/document.write/srcdoc/insertAdjacentHTML 0); string diff is minifier variable renames only -> dependency rebuild, no new surface |
| https://unifi.ui.com/main-0.b06362b80fbfc61f.js | d2ea5d543f196b3834a8ab78d33ff8418a9b6aa761ee3518e985e41defc5d048 | unchanged from Session 30/31/32 |
| https://unifi.ui.com/main-7.8d401a13358c5b3e.js | 43cafdad00fb552b476909e0f65faecece40dc65aa3c88cbeb450be7c5c0658a | unchanged |
| https://www.ui.com/ (Next.js) | dpl=e1f4c3c34668db11c8c0f1d5e0bd0c3e76f6ce60 | unchanged |

## Session 40 (2026-12-01) — no code delta
| URL | SHA-256 / id | Notes |
|-----|--------------|-------|
| https://account.ui.com/assets/index-D7cQ-F1j.js | f75b4c9c740a61e5794cd7a707e81d17dad65972fe8349a39c3da8fa82fd303a | unchanged since S33-S39 (7,279,731 B); sink recount identical (innerHTML 23, dangerouslySetInnerHTML 18, eval/Function/document.write/insertAdjacentHTML/srcdoc/outerHTML 0, DOMPurify 0) |
| https://www.ui.com/ (Next.js) | dpl=b1fe294d1888dcd6095127bd6b12bcccf9f29471 | NEW deploy id, but all 36 initial chunks byte-identical to the S34 manifest (0 changed, 0 new) -> no code change |

## Session 42 (2026-12-03) — www.ui.com rebuild
| URL | SHA-256 / id | Notes |
|-----|--------------|-------|
| https://www.ui.com/ (Next.js/Turbopack) | dpl=1307abe336eb4c872f2f42237966f37a8de5a287 | NEW rebuild; all 36 initial chunk filenames+bodies changed vs S34/S40. Sink counts: dangerouslySetInnerHTML 28 (React internals/styled-components/static i18n), innerHTML 11; no URL/API-driven HTML sink. Full manifest: `result/client-side/www.ui.com/home/javascript/manifest-session42.md`. |
| https://www.ui.com/_next/static/chunks/085_aw0d4hm9j.js | lazy (download-started) | only static-translation dangerouslySetInnerHTML; `?link=` https+hostname allowlist kept |
| https://www.ui.com/_next/static/chunks/1o0hecik4p0yh.js | lazy | download catalog/search; no sink |
| https://www.ui.com/_next/static/chunks/1sx_dchlb0l43.js | lazy | `?product_line=` enum-validated (`unifi`/`uisp`) |
| https://account.ui.com/assets/index-D-5vDsy0.js | 0c2076d214acea6288930a28cdf17cb6d2126d8604dd9803158b9518891c68ea | unchanged vs S41; sink recount identical (innerHTML 23, dangerouslySetInnerHTML 18) |

## Session 49 (2026-12-08) — www.ui.com new deploy
| URL | SHA-256 / id | Notes |
|-----|--------------|-------|
| https://account.ui.com/assets/index-D2KefnwA.js | 5fd8285864d3e2edf04172e0f7148692fcabfa1818d13fd6c14aa367268f32ea | unchanged S43-S49 (7,210,324 B) |
| https://www.ui.com/ (Next.js/Turbopack) | dpl=4d3bc89451fb11d0c58f192c16825aaf24bc96d7 (route nav dpl=e8a6a58…) | NEW deploy; 36 initial chunks fetched (200). Sinks: dangerouslySetInnerHTML 13, dynamic location.assign/replace 4, location.href= 1, createElement(script) 2, innerHTML 4; all `__html` static CSS/CMS/i18n. Full manifest: `result/client-side/www.ui.com/traffic/session49-www-chunk-hashes.txt` |
| www lazy chunk 2mfcc1egccg1c.js | a1f355ec172e787e8a15ed74a8b8d97060c2ff9fa9b1b2fc382bde4a82efb02a | download-started; `?link=` https+exact-hostname allowlist (dl.ubnt.com/dl.ui.com/fw-download.ubnt.com); static i18n dangerouslySetInnerHTML only |
| www lazy chunk 3acl1w_-ow7_0.js | 2afb40afb319edfe5b7c8389ce33003999b24082ec42d9447e28335e81693e9f | same download-started link validator; no dynamic sink |
| www lazy chunk 2qanuf2swpcc2.js | 95c0affd0b8dd528a4139d6335ad6226603fda116cd51c4622b91f7410f3eb28 | download list; no sink |
| www lazy chunk 0e6ikhb2wn066.js | 6a3fa2f96cf58c1a1a5db4ac90816fd7726ed27d5003c784a12b77f2c1a80d71 | UI internals; no sink |

## Session 50 (2026-12-08) — account.ui.com rebuild
| URL | SHA-256 / id | Notes |
|-----|--------------|-------|
| https://account.ui.com/assets/index-CimrGal6.js | 061429ed5e6199882b7f6ced4151b7690dac5b2d1ae51caa89f77361224f0916 | NEW build (7,216,462 B); identical sink/listener/API/route counts to index-D2KefnwA.js (dangerouslySetInnerHTML 2/18, innerHTML 16, postMessage 4, listeners 4, location assign/replace 13, href= 13, /api literals 104, path: literals 42); API/route literal diff empty; string diff = minifier renames + Sentry bump -> rebuild, no new surface. Redirect `FL` + origin `LVe` + Megaphone Zod validators intact. Evidence: result/client-side/account.ui.com/session50/audit.md |
| https://www.ui.com/ (Next.js/Turbopack) | dpl=4d3bc89451fb11d0c58f192c16825aaf24bc96d7 | unchanged vs S49 (already audited) |

## Session 51 — new builds (rebuild only)
- account.ui.com `assets/index-ByohfFOG.js` sha256
  `e346bf4d223d7cb6e85042eb5d1177e54f8d7afbc319715780ecdf207130f89d` (7,216,472 B;
  +10 B vs S50 `index-CimrGal6.js`). 105 `/api` literals, 39 `path:` literals, sink
  counts and redirect-allowlist host counts all identical → no new route/endpoint/sink.
- www.ui.com deploy `dpl=a1b2886af4667393fc44cae55eafe1d9caa07690`; 36/36 initial
  Turbopack chunks fetched. dsiHTML 28 / innerHTML 7 / eval,Function,document.write,
  insertAdjacentHTML,srcdoc,outerHTML 0. All `__html` static i18n/CMS or framework
  internals; `createServerReference` is React runtime definition only. App API
  literals: `/api/geo-ip`, `/api/geoip` (404), `/api/sso/v1/user/self`.

## Session 53 (2026-12-11) — no build delta
| URL | SHA-256 | Notes |
|-----|---------|-------|
| https://account.ui.com/assets/index-Bj_a5ntT.js | 4ae3e72e491df1a812b69501edb2c531fe5b52973f17d3143dc4e58d0313faa4 | identical to S52 (7,185,182 B); no new bundle to audit |
| https://www.ui.com/ (Next.js/Turbopack) | dpl=bb86664e32dc87f955cfb153ecddd407640ef4b0 | identical to S52; 37 initial chunks; no new chunk bodies |

## Session 58 (2026-12-15) — account.ui.com new build
| URL | SHA-256 | Notes |
|-----|---------|-------|
| https://account.ui.com/assets/index-q8wgwIKJ.js | d3d2ee6de6c0ae60d74353319116454896ccffd5017e2dbb3bebca6a56c57786 | NEW (7,278,462 B) vs S54–S57 index-bUTN-Kxd.js. Routes 42=42, hosts/sinks/listeners identical (dsiHTML 18, innerHTML 23, postMessage 4, message listeners 4). /api literals 106 -> 107; only addition `/api/fabrics/base/msp/v1/idp/permissions/check` (fabric.svc, out of scope). New checkMspIdpPermissions hook + 9 UPPER IdP/license error keys. No new in-scope surface. Evidence: result/client-side/account.ui.com/traffic/session58-build.txt |
| https://www.ui.com/ / ui.com apex | dpl=d5cc6df7ff8b1e495531d0e542f6d6fef51d20d9 | unchanged (374,396 B) |

## Session 60 (2026-12-16) — new account build + www rebuild
| URL | SHA-256 / id | Notes |
|-----|--------------|-------|
| https://account.ui.com/assets/index-DyXNXtzg.js | 3609b932cd69fb122ca939fd163d705c5dcea44957adf168fe0bfe6904a481bf | NEW (7,316,816 B) vs S58/S59 index-q8wgwIKJ.js. Route literals + `/billing/:orgId` (re-added); /api 106 -> 107 only + `/api/v2/organizations/{orgId}/sites` (enterprise.svc, out of scope). Sinks/listeners unchanged (dsiHTML 18, innerHTML 18, postMessage 4, message listeners 4, eval/Function/write/insertAdjacent/srcdoc/outerHTML 0). Evidence: result/client-side/account.ui.com/traffic/session60-build.txt |
| https://www.ui.com/ (Next.js/Turbopack) | dpl=14e28755e13bc7084a6570a600b9c496f1fdb121 | NEW deploy (prev e1a190d4…); 40/40 initial chunks 200; dsiHTML 28 / innerHTML 8 / others 0; only app query param `appview`; `?link=` evil stripped at runtime. Rebuild only. Evidence: result/client-side/www.ui.com/traffic/session60-www-build.txt |
