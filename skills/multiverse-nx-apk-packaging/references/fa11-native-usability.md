# FA11 native usability diagnosis, 2026-10-13

The user clarified the functional target: “現在是要確認新架構的app包起來 能不能用有什麼不能用”. Test the actual bundled r017/FA11 package first. Report working functions, reproduced failures and untested functions separately. Do not silently replace this with testing the legacy remote-site wrapper or changing how HTML opens. The user then specified the order: “現在是要重包一個 在做測試”; rebuild the scoped fixes first, then test that exact new artifact.

## Current delivery preference

User correction, 2026-10-13: “不用你安裝 我這邊自己安裝 所以skill不用同步執行安裝”. Deliver the signed APK and testing checklist for the user to install. Do not continue the historical installation attempts or ask for unlock/helper approval unless device installation/testing is explicitly requested later. The previous failed install records below remain historical evidence; they do not block artifact delivery or establish native success.

## Bind the tested artifact (only for separately authorized device testing)

`adb shell pm path gsi.cordova.app_FA11`, pull the returned base APK and compare its SHA-256 with the delivered file. On the connected Redmi 5 Plus / Android API27, the installed 0.0.5/code5 was 11,049,535 bytes and matched `467379e089923902bea6f637587dd37d84d9fc553076ee96b4d5563ac6748d8d` exactly. This establishes installed identity, not functional success.

The original NX checkout was clean at `e09747a48f1b6a03839d1d9993d9da07fe034234`; the installed trial still comes from `45fa9881befde39a1880b98bcd6e1c721b37b627` plus the retained patch. Never claim the installed trial contains later main-branch changes.

## Historical code5/code6 API blocker

Python HTTP probes supplied the expected native Origin derived from Capacitor source; they did not capture actual APK traffic. Actual WebView Origin and browser CORS remain UNVERIFIED. Public unauthenticated GET `/v1/player/settings` at the configured FA1M API returned HTTP200 / application code302001 under `Origin: https://localhost` with `Agentcode: FA11`; the official website Origin returned code0. Existing axios and preload already supply Agentcode. Adding it again is not a fix.

Read-only controls on 2026-10-13 also failed with absent Origin, native or website Referer, localhost scheme/port variants (including9000), and the existing source-supported `/v1/player/settings/FA11` path. Website Origin succeeded without Agentcode; OPTIONS returned204. This demonstrates origin-dependent application routing, not the precise backend implementation. OPTIONS204 does not establish browser CORS acceptance or resolve agent selection.

The initial diagnosis proposed: API/gateway/config owner supplies and enables the supported native agent-identification contract, then repeat the same public GET from the actual APK and exercise authorized authentication/API/WebSocket paths. Do not guess a new header, spoof the public hostname/Origin, or enable cleartext. There was no backend source/configuration available in the inspected workspace, so no frontend-only connection fix had been established at that point. The later [code7 owned-origin repair](fa11-code7-connection.md) supersedes any inference that only a backend change is possible. It changes the real bundled document origin using supported Capacitor configuration; it does not manually spoof request headers. Full native integration still needs actual acceptance.

The old final FA11 opens the public website inside InAppBrowser, while the new trial bundles r017 under Capacitor's secure localhost origin. This explains the source difference; old website success does not prove new native API support.

## HTML and return findings; code6 bounded repair

- Legacy `src/common/composables/useBank.ts` supplies `/windowClose`; `src/common/pages/WindowClose.vue` posts the close event and calls `window.close()`. The route is close-only, not a destination for the primary member screen.
- Trial `FanpesaWebChromeClient.routeChildGet` forwards any local child GET into the main WebView, while NX has no `/windowClose` page. The bounded repair is to consume the exact callback and close only that child, preserving the main URL/history/form. This repair is implemented in code6 and is absent from code5. Direct predicate tests/build passed; device callback behavior remains BLOCKED by installation.
- Match the configured local origin or exactly `https://www.fanbirr.com` at effective443, reject userinfo, and require raw encoded path `/windowClose`. Query/fragment may exist but must not mean payment success. Reject suffix hosts, subpaths, encoded-path aliases, alternate ports/schemes and hash-route guesses. Recognition of an incoming callback does not authorize rewriting outgoing provider callback URLs.
- HTML POST may stay in the child because GET interception does not capture it; a later external GET currently switches to the system browser and discards the child. POST body/cookie continuity cannot be inferred from that handoff. A real provider browser-handoff contract or an explicit user decision about keeping HTML sessions in the child is still required. The user requested rebuild then testing, without approving the proposed child-session exception.
- The trial already preserves genuine writable blank-window handles in two game helpers and deposit. Keep those handles and sever opener before writing HTML. Also inspect game `pup` / forced-new-tab / forced-href branches: default-branch tests do not prove every HTML mode works. Do not treat HTML text as a URL or introduce a primary `data:` fallback.

## Native test method and current limits

Use a separate test-only instrumentation APK with the same signer when needed; keep fixture code out of the delivered product. Verify actual origin and public response code without logging tokens/cookies/full payloads. Exercise real WindowProxy/document.write, bridge isolation, exact callback close, ordinary external intents, back/resume and main form preservation. Controlled fixtures establish shell mechanics only; they do not establish provider or payment integration.

On 2026-10-13, the separate test helper compiled and signed, but installation returned `INSTALL_FAILED_USER_RESTRICTED: Install canceled by user`. Device policy showed secure keyguard active and display off; black screenshots were not App rendering evidence. Do not bypass device lock or change global USB security. The earlier unlock/helper request is superseded by the user-owned installation preference above; native results remain unverified without new evidence. `am start` returning success and an app PID only establish activity launch, not a rendered or usable page. No WebView debug socket was available.

Re-run smallest relevant checks and distinguish their scope:

- `node --test apps/r017/build/fa11NativeBundle.test.mjs`: 5/5 PASS on the isolated trial; helper transforms only.
- `apksigner verify --verbose --print-certs FA11.apk` and `zipalign -c -P 16 4 FA11.apk`: PASS; unchanged authorized certificate and v2/v3 signatures.
- Public API controls: native routing BLOCKED as above; no authentication, payment or game launch performed.
- Real startup UI, API traffic, HTML window/POST/callback, external apps/chat, hardware back, pinch, camera/upload and keyboard remain UNVERIFIED until actually exercised. Do not label these either working or broken solely from build/source evidence.

Chrome inventory also failed with `Unable to load browser request-header policy`; a desktop fallback cannot pass native checks. Retain per-case results with the APK instead of overwriting the historical build report.

## Rebuilt code6 and reproducibility

New artifact: NX `dist/apk/FA11-r017-callback-20261013/FA11.apk`, 0.0.6/code6, 11,049,535 bytes, SHA256 `129d6d97c7587ead6d49ee722c60e182eae5c3b245ded9e0856b341a08c2fe4d`. Same FA11 ID/certificate. Only the native close-only callback predicate/dispatch and version changed from code5; all519 web files are byte-identical. No API repair or HTML-session policy change is claimed.

Apply `../assets/fa11-r017-code6.patch` instead of the historical code5 patch to a fresh matching45fa9881 baseline after `git apply --check`; do not apply the two cumulative patches consecutively. Actual check+apply reproduced all13 affected paths exactly. Preserve branding/config staging from the trial procedure and use the requested next version for future builds. Source/resource archive and config provenance are retained beside this artifact.

Regression source is `../assets/FanpesaCallbackPolicyTest.java`. From an isolated build root with Java21, compile the production `android/app/src/main/java/gsi/cordova/app_FA11/FanpesaCallbackPolicy.java` plus that test into a task-owned class directory using `javac -d`, then run `java -cp <classes> gsi.cordova.app_FA11.FanpesaCallbackPolicyTest`. All74 cases passed on2026-10-13. Android `bash ./gradlew :app:assembleRelease --no-daemon --console=plain` passed in21s (224 tasks); signed ZIP/alignment/manifest/certificate checks and packaged DEX inspection passed. No web rebuild/sync was needed for unchanged web inputs; compare packaged bytes before accepting reuse.

An actual `adb install -r` of this signed code6 was attempted once and rejected with `INSTALL_FAILED_USER_RESTRICTED: Install canceled by user`. Readback remained code5; secure keyguard/display-off state persisted. Do not claim code6 is installed or tested. No code6 native startup/callback/HTML/back/zoom/capability result was obtained; subsequent installation belongs to the user, and these checks remain UNVERIFIED pending actual evidence. Do not uninstall or clear data to force the update.

Durable evidence beside the code6 APK: `verification.json`, `api-diagnosis.md`, `html-diagnosis-before-fix.md`, `callback-fix.md`, `native-test/results-code6.json` and test-only harness source/APK. The before-fix report is historical; the callback source gap is repaired in code6, while API/provider and native-runtime gaps remain. Route: Specialist Judgment diagnosis/review → Execution at high → main integration, zero correction rounds. No production login, real payment/game transaction, upload, deployment, commit or push.
