# FA11 r017 signed trial, 2026-10-12

This is build evidence, not complete native or production acceptance.

The [2026-10-13 usability follow-up](fa11-native-usability.md) verified that the same code5 APK was installed on the connected phone and extended the API/HTML diagnosis. Historical “not installed/no device” statements below describe the original build turn only; they do not supersede that follow-up.

- Source: NX revision `45fa9881befde39a1880b98bcd6e1c721b37b627`, isolated archive, r017 / FA1M / FA11 / Fanpesa.
- Local artifact directory in the NX repository: `dist/apk/FA11-r017-trial-20261012/`.
- `FA11.apk`: 0.0.5 / code5, `gsi.cordova.app_FA11`, 11,049,535 bytes, SHA256 `467379e089923902bea6f637587dd37d84d9fc553076ee96b4d5563ac6748d8d`.
- Same certificate as final legacy FA11 v4: `1381ba9de52aa58c158ce58d310b9caf7ca348faeb20fdd851c81ef5dd2e75d2`; v2/v3 signatures passed. No key or password is stored with the skill or artifact.
- PASS: real r017 production web build with native-only guarded transforms; 5 focused tests; overlay on35 HTML files; Capacitor sync; `bash ./gradlew :app:assembleRelease --no-daemon --console=plain` (224 tasks including lintVital); signing; manifest; ZIP; alignment;519 web files byte equality; three custom native classes in packaged DEX; actual isolated Gradle output directories.
- Toolchain: compatible Node22.22.3, JDK21.0.2, Gradle8.14.3, AGP8.13, platform36, required Build Tools35; Build Tools36 signing tools. Initial wrapper timeout and SDK license/build-tools failure were resolved without changing application behavior. Details are in the artifact logs and `toolchain.md`.
- BLOCKED: public GET with the expected native Origin returned code302001 / `agent not found`; game/payment provider HTML POST/session handoff and public callback/native-return contract are unverified. The trial overlay maps verified legacy values into NX; no authoritative checked-in NX FA11 config exists. SEO is a documented public-CDN snapshot, not verified production S3 input.
- UNVERIFIED: actual Android startup, navigation, customer service, external apps, back/resume, pinch and native permissions; `adb devices -l` found no device. Chrome smoke was blocked by the extension request-header-policy loader (two attempts). TYPECHECK_UNAVAILABLE under project rules.
- No production login, financial transaction, install on a user device, S3 upload, deployment, commit or push was performed.

The directory contains `artifact.json`, a per-row `verification.json`, `source.patch`, exact source/resource snapshots, config provenance, build logs and `REBUILD.md`. The reusable source patch is also retained in this skill's `assets/fa11-r017-trial.patch`. Preserve the [mandatory parity matrix](fa11-final-parity.md); do not turn a successful signed build into a claim that its blocked or unverified rows passed.
