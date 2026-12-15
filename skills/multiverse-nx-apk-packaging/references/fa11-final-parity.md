# Final FA11 behavior required in the new architecture

User requirement, 2026-10-12: “新架構也要照最後FA11那版的功能 要保留跟不要的都幫我寫進skill … 新架構r017”. Apply this baseline to the requested new-architecture packaging lineage; bind each site's own identity separately. Do not downgrade it to an optional historical example.

## Identity and source of truth

This trial is bundled **NX r017**, parent **FA1M**, agent **FA11**, name **Fanpesa**, public site **https://www.fanbirr.com/**, application ID **gsi.cordova.app_FA11**, icon `/Users/kenyu/Downloads/PLAYSTORE.png`. Keeping this ID/key permits an update only after checking the prior artifact certificate and increasing versionCode. Never copy secrets into the skill.

Final reference: old repository `dist/apk/GSI-979-no-zoom/FA11.apk`, v0.0.4 / code4, SHA256 `fcd0444f4d4122910b29854a7720bd5d4b09181e6f442c8bb74f002ce1805201`.

The old reference path was absent on 2026-10-13; the preceding identity/hash are historical evidence. Keep the behavior baseline, but locate and verify actual bytes before claiming old-artifact runtime acceptance.

Certificate SHA256: `1381ba9de52aa58c158ce58d310b9caf7ca348faeb20fdd851c81ef5dd2e75d2`.

The prior temporary repaired sources may be gone. On 2026-10-12 the compiled home source was recovered from that APK's `assets/www/assets/index.448f286a.js`; the old `/private/tmp/FA11-full-quasar` files were absent. Preserve new source/patches durably with the trial artifact.

## Mandatory retain / remove matrix

| Area | Retain / required result | Remove / forbidden regression | Required evidence |
| --- | --- | --- | --- |
| App content | Complete selected NX r017 build, real FA11 runtime identity and required assets | Tiny URL-only replacement, remote `server.url` workaround, stale r001/other-agent assets | Build, overlay, APK asset inspection |
| Startup | Working launch, routes, reload, recovery/reopen; correct branding | Persistent white screen, dev server/proxy dependencies, visible browser chrome | Cold start and navigation on Android |
| Internal navigation | Internal app routes remain inside the app; intended own-site navigation remains usable | Opening every internal route externally; weak substring host checks | Parsed URL tests and native navigation |
| External URLs | External destinations open system browser/app; supported custom schemes work | Trapping external content in the main member WebView; silently dropping failed intents | Native URL and custom-scheme cases |
| Customer service | `bundlejs01.unuschat.com` opens externally, including `window.open` and target-blank links after navigation/reload | Lost chat bridge/handlers, blank popup | Native chat cases; exact hostname matching |
| Browser controls | Full app view without IAB address bar, toolbar or redundant native close UI | Address/URL bar, toolbar, obsolete shell controls | Android screenshot |
| Zoom | Preserve pinch zoom and hide Android `+ / −` controls | Disabling pinch as the way to hide buttons | Installed Capacitor source + physical/emulator gesture test |
| Native capabilities | Retain required uploads/camera, file handling, status/safe-area/keyboard behavior | Removing current useful plugins simply because old Cordova used different names | Plugin inventory and required native cases |
| New windows | Preserve usable games, payments, writable HTML windows and return flow | Overriding all `window.open` to return null; discarding HTML writes; treating all blank windows as URL-only | Actual URL + HTML + POST + return cases |
| Public URLs | Referral/share links use the authoritative public website; payment callback follows its verified contract | Publishing native `https://localhost` links; inventing a callback endpoint | Generated links and actual callback/network evidence |
| Back / reopen | Back traverses app or child history appropriately; users can return/reopen after external flow | Unexpected exits, trapped blank child, lost usable route | Native back/return/relaunch |
| Delivery | Increasing version, same authorized certificate/identity, actual signed APK | Debug signing, unrelated BBF1 branding, credentials, live reload, test fixtures, unrequested S3 upload/release | Signature, manifest, ZIP, asset and digest checks |

FA11's old implementation used IAB6 `beforeload` callback(url), external `_system` routing, an injected `openSystem` chat bridge, exit/reopen handling and hidden zoom controls. Preserve the observable requirements, not those Cordova APIs. The old artifact's device UI/pinch/external-app checks were UNVERIFIED; never inherit a claimed device pass.

## NX-specific implementation and contract gates

- Capacitor8 already calls `setDisplayZoomControls(false)`; set its supported `zoomEnabled:true` to retain pinch. Do not patch shared node_modules or port the old hook blindly.
- Capacitor's main WebView `launchIntent` handles many navigations but does not by itself establish target-blank, writable popup, POST or back behavior. Preserve existing permission/dialog/fullscreen handling when extending its WebChromeClient.
- Payment provider HTML can submit POST; Android URL interception does not generally intercept POST. A child WebView is not proof of an external-browser payment handoff.
- NX `useDeposit.createWindowCloseUrl` currently uses `window.location.origin/windowClose`, while the inspected NX tree contains no windowClose page. The correct callback/native return contract must be verified before that integration is accepted; do not guess a replacement or disable payment controls.
- No checked-in NX FA11 runtime config was found on 2026-10-12. The old FA11 production config proves API/CDN/agent values, but any mapped trial overlay must record field provenance and missing NX/SEO inputs. A production config owner must resolve unknowns; a trial package does not establish readiness.
- Each matrix row must receive PASS, FAIL, BLOCKED or UNVERIFIED with actual evidence in the delivery record. Static or desktop tests do not pass Android-only rows. Stop affected integration work on unknown contracts, finish independent packaging work, and clearly mark the trial's limitations.

## Observed FA11 native-origin blocker (2026-10-12)

For the later live controls, exact installed-APK comparison, close-only callback repair criteria and runtime limits, read the [2026-10-13 native usability diagnosis](fa11-native-usability.md). These are diagnosed gaps; the historical code5 patch below does not contain their repairs.

Read-only `GET https://api-fa1m.gpsriowdl.com/v1/player/settings` with `Agentcode: FA11`: `Origin: https://localhost` returned HTTP200 / code302001 / `agent not found`; `Origin: https://www.fanbirr.com` returned code0 with data. HTTP200 alone is not success. The backend/config owner must confirm FA11 native-origin support. Do not spoof the website Origin, silently use a remote shell or label authentication/API integration passed. Public `/windowClose` returned the same HTML size as `/env.js`; that SPA fallback is not proof the callback route works.

## Reusable native source patch

`../assets/fa11-r017-trial.patch` preserves the actual r017/FA11 trial source changes against NX revision `45fa9881befde39a1880b98bcd6e1c721b37b627`: native popup/back/navigation, pinch setting, identity, guarded referral/game-HTML transforms, tests, download timeout and isolated library build outputs. This patch does not resolve the API/provider blockers above. Apply only to a fresh matching isolated baseline after `git apply --check`; review drift instead of forcing it. Its FA11 identity and 0.0.5/code5 are historical trial inputs, not defaults for another site or later upgrade. Regenerate branding from the authorized source icon; never ship the old baseline icons. Set `FA11_NATIVE_BUILD=1 NUXT_PUBLIC_AGENT_CODE=FA11` for this patched web build. Run `node --test apps/r017/build/fa11NativeBundle.test.mjs` and the full web/native build after applying. No key, password or production config is included.


## Code6 callback repair

For the subsequent0.0.6 rebuild, use `../assets/fa11-r017-code6.patch` (cumulative against the same45fa9881 baseline) and `../assets/FanpesaCallbackPolicyTest.java`. Read [current usability evidence](fa11-native-usability.md) for the exact artifact and validation. This patch adds strict close-only callback matching; it does not resolve API routing, provider POST/session handoff or external-browser app reentry. Do not apply both cumulative trial patches. All native acceptance rows still require actual new-package testing.

## Code7 connection candidate

Use [the code7 connection record](fa11-code7-connection.md) and cumulative `../assets/fa11-r017-code7.patch` for the next rebuild. It retains code6 behavior and configures bundled HTTPS `fanbirr.com`, while remote static assets/public referral links remain on `www.fanbirr.com`. The earlier localhost failure remains historical evidence; code7 public API probes pass, while actual native/auth/provider acceptance remains unverified. Apply exactly one cumulative patch to its matching baseline.
