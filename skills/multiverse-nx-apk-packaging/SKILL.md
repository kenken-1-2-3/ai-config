---
name: multiverse-nx-apk-packaging
description: Prepare, package or repackage bundled Android APKs for the NX Nuxt/Capacitor member app (新架構包 App、打包 APK、內建版型). Use for ordinary packaging and packaging fixes when an APK is the deliverable. Exclude remote WebView tests, legacy Quasar/Cordova, iOS, ordinary web changes, diagnosis-only questions and upload-only requests.
---

# Multiverse NX APK Packaging

Use the existing Nuxt static application and Capacitor Android shell. Build the selected tenant, apply the selected site's overlay, synchronize the resulting web assets, then build and sign Android. Do not substitute a remote website for bundled content, reuse the legacy Cordova command or claim its FA11 fixes already exist here.

Read [repository findings and native gaps](references/repository-findings.md) before choosing the packaging path, then [the build procedure](references/build-procedure.md) when preparing a package. For FA11 and subsequent new-architecture packages requested with the final FA11 behavior, also read [the mandatory FA11 parity matrix](references/fa11-final-parity.md) before any build. That matrix is the retained/removed acceptance baseline; compilation cannot replace its native checks. For this concrete baseline and rebuild artifacts, read the [FA11 r017 trial record](references/fa11-r017-trial.md).

When device testing is explicitly requested, check the actual installed new-architecture FA11 APK and follow the [native usability diagnosis](references/fa11-native-usability.md). Use the old APK only as a behavior reference; do not substitute old-app tests for the requested new-app acceptance.

## Bind the requirement

- Resolve the current ticket/user request and corrections into: tenant (e.g. r017/r033), parent/agent, environment, authoritative runtime-config directory and layout if applicable, public website URL, app name, application ID, icon/splash, versionName/versionCode, signing identity, APK or AAB, and delivery scope. Tenant, backend agent and Android identity are separate values.
- Find these facts in authoritative sources before asking. Missing target details do not block read-only assessment or skill maintenance; they block producing a target package. Do not default to r001, GSI2, FA11, or a staging key.
- For upgrades, inspect the installed/distributed prior APK's identity, certificate and versionCode. Preserve application ID and authorized signing identity with an increasing code; a new key or ID is not a seamless update. Missing original signing material blocks that upgrade path.
- Preserve the existing native capabilities across tenant changes unless the user specifies differences. Check internal navigation, game and payment URL/HTML flows, POST/session and return URLs, customer service, external app schemes, referral sharing, back/reopen, uploads/camera, safe areas, keyboard, pinch zoom and hidden native controls. Apply the linked FA11 retained/removed matrix to that lineage unless the user changes it. Ionic/IAB plugins and the old Java hook are implementation history, not mandatory Capacitor dependencies.

## Protect source and inputs

- Record revision and working-tree baseline. Preserve unrelated changes and the established task branch. Prepare site-specific native edits in an isolated task directory/worktree; assert its cwd before each mutation. Do not overwrite the shared checkout's `android/`, root Capacitor config, tenant environment files or generated output for another task.
- Include only required source and explicitly scoped changes. Exclude private `.env` values, credentials, signing material, stale assets and unrelated edits from the copy. Do not import the old repository's `src/env/environment.json`.
- Inspect actual lockfile and installed versions before commands. Keep changes to dependencies and native configuration reproducible; retain required patches/hooks and evidence in durable task-owned files instead of only `/tmp`.

## Produce the target package

1. Check the toolchain against the active source: Node/pnpm pin, Capacitor packages, JDK, Gradle wrapper and SDK. NX's Java 21/API 36 path differs from the historical Cordova Java 17/API 34 setup. Resolve missing tools before claiming build readiness.
2. Build a clean selected tenant with its real Nx target and production mode. Bypass stale cache for packaging when environment inputs are not fully captured. Verify a real `index.html` and `_nuxt` assets exist at that tenant's output path.
3. Apply the current `apply-site-overlay.mjs` mechanism to an isolated copy of the clean public output. Use authoritative site runtime config; preserve required theme/layout/head/SEO behavior. Each site starts from a fresh clean copy. Inspect the script's AWS read requirements; do not silently omit required overlay content on permission failure.
4. Verify effective agent, HTTPS API/CDN origins, static resource resolution and disabled test fixtures in the final HTML/bundle. The native package has no Vite/Nitro or deployed nginx proxy. Empty or relative API origins and localhost fallbacks are not valid target config.
5. Align Capacitor `appId`, `appName`, `webDir` with Android applicationId/namespace, Java package/manifest launch activity, strings and resources. Set versions and approved icons/splash in native sources; `cap sync` does not perform every rename in an existing Android project.
6. Run Capacitor sync only after the overlaid assets are final, then verify copied bytes and generated native plugin paths. Do not add another Android platform over the existing one or hand-edit generated pnpm dependency paths as the durable fix.
7. Build the Android release APK with the wrapper, align/sign using the authorized key and verify the actual delivery bytes. Keep passwords outside tracked source, CLI logs, skill files and assets. A debug APK or unsigned `assembleRelease` output is not a signed release.

For the FA11 `agent not found` connection rebuild, read [the code7 owned-origin repair](references/fa11-code7-connection.md). A supported site-owned Capacitor document origin is distinct from manually overriding Origin/Referer headers. Keep the backend/native acceptance gates below; public HTTP probes alone do not pass them.

## Device installation ownership

The user installs the APK themselves. A packaging/repackaging request ends with the signed APK, artifact checks, known issues and a concise device-test checklist; it does not authorize automatic `adb install`, a test-helper installation or emulator setup. Do not request phone unlock or installation approval as a prerequisite to delivering the package. Only perform device installation/testing when the user explicitly requests that separate step. Without device evidence, keep native behavior `UNVERIFIED` and existing integration blockers unchanged.

## Native acceptance gates

- **Startup/config:** cold start, asset requests, runtime overlay/theme, route navigation/reload/back, launch activity and absence of persistent white screen. Do not copy the Cordova hash-router fix without reproducing an NX route failure.
- **Backend:** verify the actual APK WebView Origin, `Agentcode`, API/auth requests, cookies/tokens, WebSocket and remote locale/CDN loading. A desktop localhost:9000 pass does not establish HTTPS localhost native permission/routing. If the native-origin contract is unverified or rejected, report exact endpoint/origin/evidence and keep affected integration `BLOCKED`; coordinate with the API/config owner instead of spoofing the website origin or enabling cleartext to hide it.
- **Public URLs and external flows:** require the authoritative public site URL for referral/share/payment callbacks. Inspect origin-based callers before packaging; do not let generated links point to native localhost. Exercise actual game URL/HTML, payment URL/HTML/return, customer service/new-window/custom-scheme flows on Android when required. Missing native handling is a gap, not permission to disable required controls or silently drop actions. Shared fixes need the relevant scope authorization.
- **Requested device behavior:** verify uploads/camera permissions, status/safe-area/keyboard overlap, requested zoom controls and retained gestures, exit/reopen and network-failure recovery. Inspect the actual Capacitor engine/plugin before translating a Cordova option or hook. Do not add unused plugins or remove existing capabilities just to mimic the old APK.
- **Artifact:** ZIP integrity, effective package/version, launcher assets, required plugin list, no private/local data or live-reload `server.url`, signature/alignment and certificate continuity; record SHA-256 and compare the delivery copy. File size alone proves neither completeness nor parity.
- Run project-required checks for changed code; no `tsc --noEmit`. Record `TYPECHECK_UNAVAILABLE` and applicable risk-equivalent checks if the project lacks an allowed type-check. Distinguish source checks, web harnesses and actual native tests; never label mocks as API or native success.

Use port **9000** for desktop local member testing, inspect its existing listener, and reuse matching Chrome tabs before opening another. In local/dev/stg login testing, use authorized test accounts and click login-related consent without asking again; credential environment restrictions still apply. Device tests run on the APK's actual native origin, not a fabricated port 9000 origin.

## Deliver

Deliver the requested APK and a small verification record: source revision/diff, tenant/site identity, config provenance, versions, tooling, byte count, SHA-256, certificate fingerprint, exact commands/results, retained patch location, and `PASS`/`FAIL`/`BLOCKED`/`UNVERIFIED` for each applicable gate. Native testing not performed means native behavior remains `UNVERIFIED`, even if the APK compiles.

Packaging does not itself authorize deployment, S3 overwrite, permission changes, commit or push. Preserve existing approval gates; when publishing is explicitly requested, verify the target object and read back the exact uploaded result.
