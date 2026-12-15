# Whitelabel GSI Platform Multiverse NX Rules

Apply these rules to `whitelabel-gsi-platform-multiverse-nx`.

This repo has its own `AGENTS.md` describing structure, scope, and Nx/Nuxt tooling — follow it as the primary repo guide. The notes below are supplementary and intentionally avoid duplicating it.

## Relation To Old Multiverse

- This is the new-generation 會員端 (member side), an Nx rewrite of `Whitelabel_GSI_Platform_Multiverse`.
- The older `Whitelabel_GSI_Platform_Multiverse` is currently the primary repo; treat this NX repo as the in-progress next version unless the user says otherwise.
- Do not carry over old-Multiverse assumptions (the `template/<siteKey>` layout, `yarn deploy` release flow) — they do not apply here.

## Page Migration

- When migrating pages from the old Multiverse member side into this NX repo, reuse the original i18n translation keys. Do not rename or replace compatible keys. If the original page has no matching key for required text, follow the common WOW/GSI remote-i18n search, reuse, create, and report flow instead of inventing a local key or stopping at the gap.

## Tooling

- Package manager is pnpm (`pnpm-lock.yaml` / `pnpm-workspace.yaml`); use `pnpm` and `nx`, not `yarn` or `npm`.
- Nx monorepo: tenant apps live in `apps/<tenant>`, shared code in `libs/shared/ui-layer`.
- Do not run `tsc --noEmit`.

## Android Packaging

- For NX Android packaging, select one workflow from the Skills Index. Use `multiverse-nx-app-packaging` only for an explicitly requested remote WebView test. Use `multiverse-nx-apk-packaging` for ordinary packaging and bundled tenant builds. A public URL for site configuration or callbacks alone does not select remote loading.

- For FA11 parity, use the selected skill's retained/removed matrix. The bundled r017 trial requires `references/fa11-final-parity.md`. Remote tests use `references/fa11-acceptance.md` and cannot establish bundled acceptance. Evidence: user「新架構也要照最後FA11那版的功能 要保留跟不要的都幫我寫進skill」.
