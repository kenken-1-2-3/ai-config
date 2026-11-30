# Static Resources Rules

Asset placement applies to WOW/GSI requirements that add, replace or change runtime asset references. Repository operations below apply to `static-resources`.

## Asset placement

- Before choosing a destination, inspect the relevant existing asset and consumer in the app, `/Users/kenyu/wow/static-resources/README.md` and the task-scoped library paths. Reuse a compatible asset; do not scan or migrate unrelated images. Design references, screenshots and test fixtures are evidence, not runtime assets to publish.
- Prefer `STATIC_RESOURCES` for fixed activity icons, banners and reusable member-side artwork that can be served independently of application code. Preserve site/template/theme ownership in the path. Choose `APP_LOCAL` when the asset must ship with its component version, startup or offline/native bundle; record that reason rather than assuming every image belongs in the library. Choose `CMS_UPLOAD` for customer/admin uploads managed by the existing upload/API contract; do not put them into the tracked library. The library's root `public/` is untracked customer uploads, not a Git destination.
- Record the chosen repo/path or upload contract, actual consumer/resolver and rationale in the existing task record. In a spec, use Asset Placement to reference existing source, REQ, DEC and VT IDs; keep rationale in Decision Log and checks/evidence in Verification Plan. When there are no runtime asset additions, replacements or reference changes, record `NONE — <reason>`; do not create asset work for a logic-only requirement. Routine technical placement within authorized scope needs no new user confirmation; unresolved product/scope choices retain their existing owner.
- For `STATIC_RESOURCES`, the linked decision must specify the target environment paths (`statics/staging/...` and/or `statics/production/...` as required by the task), the existing environment-aware URL resolver, versioned filename or verified cache-refresh strategy, and resource/application publication order and owner. Check local dev/preview and native behavior only where affected. Do not hardcode a staging URL into production or invent a config/API field solely to hold a fixed image. Planning production paths does not authorize publication; retain existing Git, deployment and cross-site authorization gates.
- Reusing existing images or selecting a destination does not authorize relocating, deleting, recompressing or replacing unrelated files. The placement record is not a migration request.

## Scope

- Only add, replace, or remove assets named by the user or required by the task.
- Do not optimize, rename, recompress, or convert unrelated assets.
- Preserve existing folder naming and asset naming conventions.

## Verification

- Confirm changed asset paths and file types.
- For affected assets, the linked VT must check the resolved URL in each required environment, successful image response/decoding and intended dimensions/content (including cache freshness after replacement), and explicitly reference [rendered UI acceptance](/Users/kenyu/wow/ai-config/rules/code_change_safety.md#rendered-ui-acceptance) for affected states/viewports. Do not shorten that gate to screenshot capture: opening/inspection and rendered visibility/bounds read-back remain required. Preserve applicable build, functional and API/persistence checks. A local file, HTTP 200 or spec-check pass alone cannot establish visual or deployed acceptance; unavailable evidence remains `UNVERIFIED`.
- Avoid broad asset scans unless needed to locate the requested resource.
