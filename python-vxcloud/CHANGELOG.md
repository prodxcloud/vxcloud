## [2026.12.7]

- Re-pinned the brand alias to `vxsdk==2026.12.7`.

## [2026.12.2]

- Re-pinned to `vxsdk==2026.12.2` (base + `[async]` extra).
- Version-alignment release for the 2026-12-02 package set.

## [2026.11.8]

- Re-pinned to `vxsdk==2026.11.8` (base + `[async]` extra).
- Version-alignment release for the 2026-11-08 vxnode fleet image.

## [2026.11.1]

- Re-pinned to `vxsdk==2026.11.1` (base + `[async]` extra).
- Version-alignment release for the refreshed vxnode fleet image.

## [2026.10.29]

- Added conversation list/search/paging plus history, save, rename and delete helpers.
- Added sync/async SSE agent and workflow chat streams with model/approval event passthrough.
- Added explicit-confirmation workflow chat and Mission Control command helpers.# vxcloud Python — Changelog

All `vxcloud` releases are thin shims over `vxsdk`. Each version pins the
matching `vxsdk` release exactly. Versioning is **CalVer** (`YYYY.M.D`) to
stay aligned with the vxnode fleet release tags (e.g. `v2026.6.10-1`); the
0.1.x preview line predates this switch.

## 2026.10.28

- Re-pinned to `vxsdk==2026.10.28` (base + `[async]` extra).

## 2026.8.28

- Re-pinned to `vxsdk==2026.8.28` (base + `[async]` extra).
- Contact address is now `joelwembo@outlook.com`; `engineering@vxcloud.io` was
  not a monitored mailbox. No code changes.

## 2026.8.27

- Re-pinned to `vxsdk==2026.8.27` (base + `[async]` extra). No code changes.
- Version-alignment release: every vxcloud surface (SDKs, `vxcli`, node image,
  desktop app) now reports the same number.

## 2026.8.26

- Re-pinned to `vxsdk==2026.8.26` (base + `[async]` extra).
- **Inherited from `vxsdk`:** `AsyncClient` now accepts `tenant_id=` and
  `organization=`, matching the sync `Client` — passing them used to raise
  `TypeError` on the async path.
- First `vxcloud` release on PyPI since `2026.8.14`. `2026.8.17` was tagged but
  never published, so its **BREAKING** `INFINITY_*` → `VXCLOUD_*` environment
  rename (see below) reaches `pip install vxcloud` users for the first time
  here.

## 2026.8.17

- Re-pinned to `vxsdk==2026.8.17` (base + `[async]` extra).
- **BREAKING (inherited from `vxsdk`):** the `INFINITY_*` environment variables
  are removed, not deprecated — nothing reads them, so a stale config falls back
  to defaults silently instead of erroring. `VX_INFINITY_URL` / `INFINITY_URL`
  collapse into `VXCLOUD_URL`; `INFINITY_API_URL` → `VXCLOUD_API_URL`;
  `INFINITY_WS_URL` → `VXCLOUD_WS_URL`. The node vars `VX_NODE_URL` / `NODE_URL`
  are unchanged.

## 2026.8.14

- Re-pinned to `vxsdk==2026.8.14` (base + `[async]` extra). No code changes.
- README gains a **SalesShift** section with runnable examples (prospect pool,
  reveal quota, pool → lead → contact, email, opportunities, tasks, social
  distribution, billing) and the matching `vxcli salesshift …` commands.
- Cross-language install table, Links block, and author attribution.

## 2026.8.13

- Re-pinned to `vxsdk==2026.8.13` (base + `[async]` extra), which brings the
  leads / prospect pool, `Sandboxes`, and the full SalesShift platform surface
  (billing, social, opportunities, tasks, campaigns) through the alias.
- No shim-side API changes: `import vxcloud` still re-exports every public name
  from `vxsdk`, and `import vxcloud_async` forwards to `vxsdk_async`.

## 2026.6.10

- Adopt CalVer (`YYYY.M.D`) — version now matches the vxnode fleet release
  date, in lock-step with `vxsdk 2026.6.10`.
- Re-pinned to `vxsdk==2026.6.10` (base + `[async]` extra).

## 0.1.1

- Docs only — no code or API changes; still a pure re-export of `vxsdk 0.1.0`.
- Rewrote the PyPI landing page (README): badges, tagline, quick start,
  capability map, async + error-handling sections.
- Clearer package summary describing what the SDK does.

## 0.1.0 — initial

- Brand-name alias package over `vxsdk 0.1.0`.
- Re-exports `Client`, `VxCloud`, `vxcloud`, all `Vx*` errors, all resource
  classes, and the module-level `load_from_vxcli` helper.
- Optional `async` extra re-exports `vxsdk_async` as `vxcloud_async`.
## [2026.11.28]

- Rebuilt `vxcloud` and pinned its `vxsdk` dependency to 2026.11.28.

## [2026.12.5]

- Re-pinned the brand alias to `vxsdk==2026.12.5`.

