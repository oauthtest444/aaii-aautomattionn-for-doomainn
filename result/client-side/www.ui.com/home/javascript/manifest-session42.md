# JS Manifest — www.ui.com rebuild (Session 42)

Deploy `dpl=1307abe336eb4c872f2f42237966f37a8de5a287` (CloudFront edge date 2026-12-02).
This is a **new Turbopack rebuild** vs Session 34/40 (`dpl=d6fbc335…`/`b1fe294d…`):
all 36 initial chunk filenames and bodies changed (0 reusable). `account.ui.com` is
unchanged (`assets/index-D-5vDsy0.js` sha256 `0c2076d2…68ea`, same as Session 41).

Retrieved 2026-12-03 via curl with a desktop Chrome UA + Chrome DevTools MCP.

Sink counts (initial 36 chunks): `dangerouslySetInnerHTML` 28, `innerHTML` 11,
`insertAdjacentHTML`/`document.write`/`eval`/`new Function`/`srcdoc`/`outerHTML` 0.
All `dangerouslySetInnerHTML` sites are React/Next internals, styled-components
"style" injection, or static i18n text (`t(A.title)`/`n(e.description)`), not
URL/API-driven. Only app-consumed query param in the initial chunks is `appview`
(toggles a view; no sink). The account-menu code reads `sso.ui.com
/api/sso/v1/user/self` (credentials:true) and renders `displayName`/`email` as
React text and `picture` as an `<img src>` — no HTML sink.

Lazy route chunks loaded for `/download/unifi/download-started`:
`085_aw0d4hm9j.js`, `1o0hecik4p0yh.js`, `1n7hzpiyv4s3i.js`, `1sx_dchlb0l43.js`.
Only sink is `dangerouslySetInnerHTML:{__html:e("downloadStarted.hero.title")}`
(static translation). The `?link=` download is still validated by
`u(e)`: `decodeURIComponent` -> `URL.canParse` -> `https:` protocol -> hostname in
`["dl.ubnt.com","dl.ui.com","fw-download.ubnt.com"]`. The validated link is
auto-downloaded via a synthesized `<a href>` click; no `javascript:`/external host
possible.

| File | SHA256 | Bytes |
|------|--------|-------|
| 01qmqzoejkodo.js | e437fa48b0d6d6db12595a63968da61556011d974c6d21f58fdac660353253a4 | |
| 06o36-cp_hy_-.js | aef5c2db42f34e2e7da487c3dc31e09bb95bc70a3a0b6afb2f72b2d75817e91c | |
| 0cc52ptbkwsqp.js | 6d3d3543e9d7aca33140d9adccc0c53ed4706e4f4ab5883a67334b5d673c8e34 | |
| 0cf17f0ff3_mu.js | cda9d5f915eae641eb81b49e73c98ed0c2dff576fe2e0e51d223036f856ed7c6 | |
| 0cz1d0mv5g_q7.js | 0973c1d64c88adc8e3c950410cb58b288f72118d5965b78049438deb8f2f9683 | |
| 0hxou8mqgnr8j.js | d3ca05cabea46e4f6366c19e933f9533f82c028f2dc4344985ae93f04b23fc20 | |
| 0l38pm-w7u26f.js | 67181394ad84f2875fa76a85c41f275f3e2b295ba57403d1532d5c5ef41347fc | |
| 0lbmakmgwxx1g.js | 7720ea01824d580e24d0b2e3120eb3814c6b77b5b9cb096a91518e6fe2a062b3 | |
| 1-7kls4w3prcw.js | 29c3282b64331965e9df6c5ad6e313ed913ad2c85f52c0352b4b7b71d1b4bd3b | |
| 1-p9fkr-w8t_7.js | f17715726249606387a2c096652c1d258c3ce1882f47b982c0519b53a5131ebf | |
| 130-7owhsw279.js | 3f366d8941911e528d88424e6cf87b5ae233eaddce0f255e3da2a0422e3259bf | |
| 18sqixgo1-ber.js | c2de317965e5e7d6ac1913ac4d28bd2e35a809147cdda34250b108220b3c8e0e | |
| 1ddghde049om6.js | 5bd3bc984f4add6fc38961accd98d3cf329b4371d74d1e021d575baa2322c826 | |
| 1i6wmndn4lju4.js | fa469c84a07b8b7f9052a3d483ae5144701f61bc7fb6d97031e2ce7fabf0bbb4 | |
| 1k8yrv6ys8cro.js | 90bdef84f9fdba5e0560ef442b6d577e7e8e694fdc47fc822f60934df5990467 | |
| 1nnzgyh0r97i7.js | 9846f6a6c9c3371f851afa45dcbcc2d4d413769e69732f631640a6eb215fbf10 | |
| 1rkq_syf64dfs.js | d4f20a86483ef7b1f95bce1f0a8ad8278b2ee8d895e740dfdec889c77fa7bd9c | |
| 1y_vsat1ebvsv.js | 9f23074972899a12977bcdb748a27ffb1f4e12c422797c0c984cd5e16235bf34 | |
| 2-xj9gwghlie6.js | 53aacc0ab27d745e7e0ecab4848be8b666285be6e18e212bb013fa39d2cd80c6 | |
| 26lzu8eu1xr6o.js | 5d063b8f7f36972ef909fe42cc57b5ebcb5022456b228417304c7bc52afdf93e | |
| 2p_9r_8lz6k9n.js | 6ae6c86fd63f421f24bb845df28ee07725d0f5bfb657840729f903584ebf9acc | |
| 2tckj1y_urlws.js | 7168fe5d7cca4a839f6be3fffa54580ff73a605330dcac4532c196fb2a2b2df0 | |
| 37a_-aeckn650.js | eaa672994881a16b493712c61151950a30f7433119db11b06809eb8aea2ea738 | |
| 3_p-06u6zfz3c.js | b6366dd16a60b42d1760b46b016ab8903db25566724a2d2a561d3f32d733cdb5 | |
| 3_w-1emub4gzj.js | 98088acea419ea2321eb93aec8c57b7235c5851698167515f51bb3a9676da20f | |
| 3chob85ar90nl.js | 2d42f2ed29c6d021b62b1bdf7b11485c2f97c2eecfe92301bdff70e4df345489 | |
| 3gomt5m37pu_v.js | be58393f97f92f5198273217322dc84c8b3ab1a4e31715699c77ec3232ce2330 | |
| 3kvln4yzsmp90.js | 3e8d6596068f6fe13e0d3df3f7de671433a65f65094e2db15a4ab279d410f74e | |
| 3l_dl_gv8wo7d.js | de538034f06adc6409deaf2c60cd0b66f721c1b74e079bfa7080d8e869341741 | |
| 3twez9kms2yck.js | c01cecd75ece36a3e4faa957a71435bde610bc46535c004047a0b724a133fc62 | |
| 3u3t1jtwf2nf2.js | 89c5c35239e657d8492da7023e4c0d5040487e34c1fe7d42cf43f2c5d45a7976 | |
| 3vkyhgdizmyez.js | aa7fc1489c8e528fcb1de3530ffbff58efe50a78ed3ebd26fc5c8ef2ba77261f | |
| 3wjats0_z-x9f.js | 5431a3bac9fe34187e87418ddf5983384c45f78d9264c4d23f56be03bf3673aa | |
| 3xv_xy75_2-30.js | 83161444d154239e3708b916715d2209315f8a6a8f0e1c8ee4db7bc56d9f9732 | |
| 3zckhu3bhpi5e.js | 821a1cc600d2456b4e879df7fc60a98b26795b6396af14437a8633a1fa203a5d | |
| turbopack-077hmtqrhcoji.js | 3f0ba0c36a0758d76b55b6717fd77e65f46ae1295bb22fa441476e1eb7854d51 | |

Conclusion: marketing/Contentful rebuild only; no new attacker-controlled
source->sink flow, no open redirect. **Not Vulnerable.**
