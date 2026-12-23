# Verification — integrated implementation

## ZFB 10.1.0 upgrade verification

Date: 2026-12-23. Both apps pin the SDK/runtime to exact **10.1.0**; `scripts/verify-zfb.mjs` and the docs now name 10.1.0. Toolchain unchanged (Node.js 26.13.1, pnpm 12.26.0). Local Linux x64: `node scripts/verify-zfb.mjs`, `pnpm typecheck` and `pnpm test` exited 0. The full `pnpm b4push` gate (real zfb builds and browser groups) runs in CI on the upgrade PR; its result is recorded there.

## ZFB 10.0.1 upgrade verification

Date: 2026-12-20. Both apps pin the SDK/runtime to exact **10.0.1**. Toolchain: Node.js 26.13.1 and pnpm 12.26.0 via `mise.toml`. TypeScript stays on 5.9.3 because 6.0+ deprecates and 7.0+ removes `module: AMD` and `outFile`, which the diagnostic native workbench still uses. Python Playwright is 1.66.1. The public showcase and local HTTP/SQLite UI already use bundled zudo-react with authored CSS and `wind: false`; they do not use Tailwind, Preact, or Vite, so no frontend rewrite and no Vite+ migration were required. `@takazudo/zfb-adapter-cloudflare` is unused because this recipe has no Cloudflare adapter.

Local environment: Linux x64, Node 26.13.1, pnpm 12.26.0, TypeScript 5.9.3, Python Playwright 1.66.1. `pnpm typecheck`, `pnpm test` (80 passed) and `PYTHON=python3 pnpm b4push` all exited 0, including exact 10.0.1 SDK/runtime/binary preflight, both real zfb checks/builds, 29 workbench browser checks and the real-zfb browser groups, with no uncaught browser exceptions.

## ZFB 9.0.3 upgrade verification

Both apps pin the SDK/runtime to exact 9.0.3. On macOS arm64, the frozen
install and full `pnpm b4push` gate passed, including 80 offline tests,
both real ZFB checks/builds and actual local Chrome for synthetic showcase
and local HTTP/SQLite. The public build sent no API, model or external
requests. No production resource or provider was invoked.

## zfb 4.7.0 upgrade verification

Date: 2026-10-22. Base main: `b738f58`. Local environment: Linux x64, Node 22.22.0, pnpm 10.12.1. Both apps pin SDK/runtime to exact published **4.7.0** (4.6.0 → 4.7.0: Rolldown becomes the default page/island bundler and the JS engine moves to the direct V8 host; commands, config and the island contract are unchanged).

- `pnpm b4push` — exit 0 (Python Playwright 1.57.0, preinstalled Chromium via `CHROMIUM_PATH`): verify-zfb (both apps), Node tests, both real zfb checks/builds, workbench browser checks and real-zfb browser groups all PASS, no uncaught browser exceptions.
- `pnpm typecheck`, `pnpm build` and `pnpm test` — exit 0, as on the 4.6.0 baseline run in the same checkout.
- Built showcase output keeps the same file set; the island bundle bytes and hash change, as expected with the Rolldown bundler.
- Browser: the built showcase in headless Chromium mounts its island and island buttons respond with no page or console errors.

The `scripts/verify-zfb.mjs` binary-version regex is updated to 4.7.0 along with the package pins. No application source migration was needed. No resources were deployed.

## zfb 4.6.0 upgrade verification

Date: 2026-10-21. Base main: `783981e`. Local environment: Linux x64, Node 22.22.0, pnpm 10.12.1. Both apps pin SDK/runtime to exact published **4.6.0** (4.5.4 → 4.6.0; the changelogs list build fixes only and no runtime change).

- `pnpm b4push` — exit 0 (Python Playwright 1.57.0, preinstalled Chromium via `CHROMIUM_PATH`): verify-zfb (both apps), Node tests, both real zfb checks/builds, workbench browser checks and real-zfb browser groups all PASS, no uncaught browser exceptions.
- `pnpm typecheck`, `pnpm build` and `pnpm test` — exit 0, identical to the 4.5.4 baseline run in the same checkout.
- Built showcase output differs from 4.5.4 only in the per-release island build token (`data-zfb-build` and the hashed `islands-*.js` name).
- Browser: `zfb preview` of the showcase in headless Chromium hydrates its island with no page or console errors.

The `scripts/verify-zfb.mjs` binary-version regex is updated to 4.6.0 along with the package pins. No application source migration was needed. No resources were deployed.

## zfb 4.5.4 upgrade verification

Date: 2026-10-20. Base main: `3154e7e`. Local environment: Linux x64, Node 22.22.0, pnpm 10.12.1 (corepack), Python Playwright 1.57.0 driving the preinstalled Chromium via `CHROMIUM_PATH`. Both apps pin SDK/runtime to exact published **4.5.4** (4.3.0 → 4.5.4; the intervening changelogs list no breaking change for zudo-react, runtime or CLI usage here).

- `pnpm b4push` — exit 0: verify-zfb (both apps), Node tests, both real zfb checks/builds, workbench browser checks and real-zfb browser groups all PASS, no uncaught browser exceptions.
- Dogfood: a server-only edit to `apps/showcase/layouts/default.tsx` (page title) left `dist/assets/islands-*.js` byte-identical (the 4.5.4 island build-identity fix); `zfb dev` served `/` with 200 and picked up the same edit live.

No application source migration was needed. No resources were deployed.

## zfb 4.3.0 upgrade verification

Date: 2026-10-10. Refreshed main: `a21cc1081f656027d075c1e09c425e65f368f3ae`. Local environment: Linux x64, Node 24.19.0, pnpm 10.12.1 invoked through npm exec. Both apps pin SDK/runtime to exact published **4.3.0**; native preflight reports 4.3.0 and embedded esbuild 0.25.12. No adapter is used, no bundler override was added, and historical design/reference evidence is retained.

Local commands passed:

- `npm --cache /tmp/zfb-npm-cache view @takazudo/zfb@4.3.0 version dependencies optionalDependencies dist.integrity --json`
- `npm --cache /tmp/zfb-npm-cache view @takazudo/zfb-runtime@4.3.0 version dist.integrity --json`
- `npm --cache /tmp/zfb-npm-cache exec --yes --package=pnpm@10.12.1 -- pnpm install --store-dir /workspace/shared/pnpm-store`
- `node scripts/verify-zfb.mjs` (both apps)
- `node scripts/test.mjs` (80 passed, zero failed/skipped)
- `npm --cache /tmp/zfb-npm-cache exec --yes --package=pnpm@10.12.1 -- pnpm --dir apps/showcase check`
- `npm --cache /tmp/zfb-npm-cache exec --yes --package=pnpm@10.12.1 -- pnpm --dir apps/local check`
- `python3 -m py_compile tests/browser/zfb_smoke.py` and `git diff --check`

The managed approval policy rejected runtime-bridge restoration and the read-only personal-context loader for accessing `/root/.codex`. No workaround was attempted. Local heavy builds/browser runs were not run without the required shared guard; the unchanged Verify workflow owns the complete `pnpm b4push` gate on the draft PR. Consult the PR's exact-head CI result for both actual builds, 29 workbench checks and 16 real-zfb browser groups, including the new asset-failure assertion. Pending or failed CI is not a pass.

Tests use checked-in synthetic scenarios and temporary SQLite databases in a fresh checkout. No private conversation data was read or uploaded. The only workflow verifies and uploads synthetic test evidence; it has no publish/deploy job. Upstream #3879 and existing consumer issues/PRs were inspected; no new upstream defect was established or filed. macOS/Windows/native ARM, Firefox/WebKit/Safari, hardware IME, real D1/Queues and live providers remain unverified.

## zfb 3.1.0 upgrade verification

Date: 2026-10-01. Environment: Linux x64, Node 24.13.1, pnpm 10.12.1, Python Playwright 1.57.0 / Chromium 143.0.7499.4. Exact SDK, runtime and native binary: **3.1.0**.

The full `PYTHON=.venv/bin/python pnpm b4push` gate ran inside the machine-wide browser guard and the repository heavy-guard wrapper: `verdict=PASS`, exit 0. All 80 Node tests, both real zfb checks/builds, public/local bundle isolation, 29 native workbench browser checks and 15 actual zfb browser groups passed, with no uncaught browser exceptions. Direct browser evidence includes local HTTP/SQLite restart persistence, mobile geometry and public network isolation.

No application source migration was needed. Real D1/Queues, production authentication/providers, Safari and hardware IME remain outside this evidence as described below. No resources were deployed.

## Historical zfb 3.0.0 integration evidence

Date: 2026-10-01. Environment: macOS arm64, Node 24.13.0, pnpm 10.12.1, TypeScript 5.8.3, Python Playwright 1.57.0 / Chromium 143.0.7499.4. Exact zfb SDK, runtime and native binary: **3.0.0** (embedded esbuild 0.25.12).

### Passed locally

The complete `PYTHON=../venv/bin/python pnpm b4push` gate passed under the machine-wide heavy/browser guards (`verdict=PASS`, exit 0). The Python path points to the session's isolated environment; use your own virtual environment as shown in README.

| Check | Result |
| --- | --- |
| Installed zfb SDK/runtime/native version preflight and resolved pnpm lockfile | PASS |
| Strict core/client/controller/Worker TypeScript | PASS |
| Actual zfb check and static build, public showcase and separate local UI | PASS |
| Node unit/contract/integration tests | **80 passed, 0 failed, 0 skipped** |
| Native diagnostic workbench, direct browser HTTP | **29 checks passed**, no exceptions |
| Actual zfb UI, direct browser HTTP | **15 groups passed**, no exceptions |
| Public source closure and built bundle isolation | PASS; no HTTP/SQL adapter markers in public bundle |
| Public runtime network requests | PASS; no API, model or external requests |

The browser suites now use normal localhost navigation, native fetch, native Web Crypto, and the actual generated zfb hydration scripts. No HTML injection or crypto/HTTP bridges are used by the full gate.

The zfb groups cover pre-hydration typing; stable composer/caret, keyed messages and open diffs; exact review and confirmed CMS draft changes; rename/export; skill save/restore and pinned historical context; search/archive/restore; stale proposals; retry without duplicated turns; IME Enter protection and text safety; reconnect/replay; cancellation; independent thread drafts; paged-history scroll anchoring; jump-to-latest; mobile dialogs and geometry at 360/390/768/1440; public isolation; and the separate local app's HTTP/SQLite request → review → apply → process-restart persistence flow.

Screenshots of standalone/mobile, skills, embedded CMS and SQLite UI were inspected. Expected: composer remains in the viewport, transcript scrolls separately, narrow-screen navigation/details/skill pickers remain accessible, no horizontal page overflow. Observed: these requirements pass geometry checks and screenshot inspection; Details remains visible on mobile. Hardware keyboard/accessibility behavior is a separate limit below.

The 80 Node tests include memory/SQL contract parity, scoped access/idempotency, atomic acceptance/outbox, expired-lease fencing, cancellation, retained retry inputs, immutable skills, stale approvals, ambiguous-effect receipts, protocol validation and actual HTTP/SQLite restart persistence. A new regression covers browser-native fetch being invoked with the correct receiver; the direct-browser suite confirms the fix. Another regression verifies that replay updates sidebar run status along with the selected transcript.

CI runs the same gate on main pushes and pull requests. See the GitHub Actions run for the pushed commit for its independent result; this file records local evidence. Generated logs/reports/screenshots are ignored locally and uploaded by CI, not committed as binary source artifacts.

### Explicit limitations

- **workerd/D1 and actual Cloudflare Queue delivery are not exercised.** Node SQLite tests validate SQL behavior through an adapter. The Worker handler factory is tested with injected ports and remains disabled by default.
- Production authentication, real host authorization, a live provider, cost policy, retention/erasure and workspace quotas are not implemented. No resources were deployed and no model calls were made.
- Current conversation enumeration loads scoped records before pagination; context selection is bounded recent history, not semantic summarization. Caching is disabled.
- UI drafts and unresolved skill-write descriptors are in memory. Durable accepted state persists; reload recovery of unsent UI state requires host-approved storage integration.
- Safari, Android/Samsung hardware and real Japanese IME were not run. Synthetic composition events do not establish device behavior.

`reference/checkpoint-test-results.md` preserves the original archive's historical evidence. It is superseded by this report for the integrated code.
