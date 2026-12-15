# FA11 r017 code7 connection repair — 2026-10-13

## Mechanism and scope

Code5/code6 bundled r017 at `https://localhost`; public settings and home CMS requests returned HTTP200 with application code302001 / `agent not found`, despite Agentcode=FA11. The same public requests with owned-domain origins `https://www.fanbirr.com` and `https://fanbirr.com` returned code0/data. These are unauthenticated Python HTTP controls, not captured WebView traffic, browser CORS acceptance, authentication, or proof of tenant isolation.

The code7 candidate sets supported Capacitor `server.hostname: "fanbirr.com"` and `server.androidScheme: "https"`. This changes the real document origin while preserving the bundled `webDir: "apk-public"`; it does not override Origin/Referer headers, use server.url, enable cleartext, allow remote main-frame navigation or introduce a native HTTP proxy. API remains the existing absolute FA1M HTTPS origin. Remote static resources remain `https://www.fanbirr.com/statics/production`, a different host, so Capacitor's local host interception does not shadow those images. No custom WebViewClient/static-resource bypass is needed.

Official references: [Capacitor config](https://capacitorjs.com/docs/config), [owned-domain autofill example](https://capacitorjs.com/docs/guides/autofill-credentials), [Android local-content guidance](https://developer.android.com/develop/ui/views/layout/webapps/load-local-content). Installed Capacitor8.0.2 Bridge/CapConfig/WebViewLocalServer sources confirm bundled local hosting at the configured HTTPS hostname.

## Important remaining evidence limits

- User installs the APK. No ADB installation, helper installation, emulator setup, phone unlock request, real payment/game transaction or production login is part of this rebuild.
- Actual native document Origin, public API/CORS, app startup, images, login/session/token refresh, WebSocket and all parity-matrix device cases remain UNVERIFIED until the new APK is exercised. Complete API/tenant contract and provider integrations remain BLOCKED pending authoritative or actual acceptance evidence.
- Changing origin changes origin-scoped auth storage. A new login may be necessary; no automatic credential/storage migration is implemented.
- The authoritative public website remains `https://www.fanbirr.com`. Existing FA11 native referral transforms preserve that public base; do not reinterpret apex as the public website. An apex HEAD attempt failed TLS EOF, so its real remote reachability is UNVERIFIED. Local bundled virtual hosting does not need a live apex root endpoint.
- Existing payment/OAuth code derives some return URLs from document origin. Child-only `/windowClose` already accepts the configured local origin (now apex) and exact public www callback. This does not establish external-browser reentry, publicly reachable apex callbacks, OAuth redirect registration or provider POST/session continuity. No unverified outgoing callback rewrite was added. Test these separately before accepting those flows.
- All code6 callback/HTML/native behavior is retained. HTML POST followed by external GET can still lose the child session at browser handoff; no new child-session policy was approved or introduced.

## Rebuild and acceptance

Use cumulative `../assets/fa11-r017-code7.patch` against NX baseline `45fa9881befde39a1880b98bcd6e1c721b37b627`; check before applying and do not layer it on code5/code6 cumulative patches. Branding, mapped trial overlay/config provenance and authorized signing identity follow the existing trial record. Code7 is 0.0.7/versionCode7; future versions must increase from the actual distributed version.

After changing Capacitor configuration run Node22 `node_modules/.bin/cap sync android` inside the isolated root. Inspect the generated and packaged capacitor.config.json, HTTPS origin and absence of server.url/cleartext/allowNavigation. Check every packaged web asset against the prior code6 bytes if reusing the unchanged web output. Run callback regressions, web-adapter tests and the native release build; verify ZIP, identity/version, signature, certificate continuity, alignment and delivery digest.

No permitted dedicated typecheck exists for this isolated configuration change: record TYPECHECK_UNAVAILABLE, and use actual Capacitor config loading/sync and native compilation as focused checks, without labeling them a typecheck or native functional pass.

User test order: install code7 → reopen and verify home/settings/images load without agent-not-found → authorized login → game/payment URL and HTML entry → child return/back/reopen. Report exact failing screen and time; build success alone does not establish these cases.

## Delivered artifact and verification

NX `dist/apk/FA11-r017-connection-20261013/FA11.apk`: 0.0.7/code7, 11049535 bytes; SHA256 `ccc28974d42b8707800692fec16256a47c104032c954c2d059f3f949c5bbef06`; original FA11 certificate retained. `cap sync android` PASS; `bash ./gradlew :app:assembleRelease --no-daemon --console=plain` PASS (16s,224tasks); `node --test apps/r017/build/fa11NativeBundle.test.mjs` 5PASS; Java21 callback regressions74+22PASS; apksigner/ZIP/zipalign/identity PASS. All519 packaged web files matchcode6; cumulative patch check/apply reproduces13affected paths.

Apex regression source is `../assets/FanpesaApexCallbackPolicyTest.java`; compile it with the production CallbackPolicy and existing CallbackPolicyTest, then run both Java main classes. Native runtime/auth/provider cases remain as limited above. Durable artifact folder contains full verification.json, public probe scripts/results, build/sync logs, source.patch, source/resources archive, mapped configuration provenance and REBUILD.md. Route: Specialist Judgment → bounded Execution → main integration; zero correction rounds.
