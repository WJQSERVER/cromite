# CI for WJQSERVER/cromite (Cromite rebase-159 / Chromium 159.0.8154.33)

This repo is the **Cromite patch set + build config + docs**, not the Chromium
source. CI workflows were migrated & adapted from
[`uazo/cromite`](https://github.com/uazo/cromite) `.github/workflows/`.

## Current state of this repo

- Branches: `main` (Chromium 158.0.8127.36 + fork patches) and
  `rebase-159` (Chromium **159.0.8154.33**, rebased patch set).
- `build/RELEASE` = `159.0.8154.33` on `rebase-159`.
- `.github/` previously had **no workflows**; nothing ran in CI.
- **No self-hosted runner is registered** (`repos/WJQSERVER/cromite/actions/runners`
  → `total_count: 0`).
- This repo has **no `tools/images/`** (upstream uazo has `tools/images/*` for its
  containerized build).

## The key constraint: can Chromium 159 be built on GitHub Actions?

**Time:** GitHub-hosted runners cap a job at **6 h**; **self-hosted** allows **5 days**.
Upstream `build_cromite.yaml` sets `timeout-minutes: 1440` and builds Chromium
for real. A full Cromite/Chromium compile on 4 cores is long; **6 h is often not
enough** (the user's concern).

**Disk:** stock GitHub-hosted `ubuntu-latest` = **4 vCPU / 16 GB / 14 GB SSD**.
Cromite 159's own `docs/HOW_TO_BUILD.md` requires **~37 GB Chromium checkout +
2 GB git + 1.3 GB depot_tools + 3–4 GB build dir ≈ 55 GB total; recommends
≥100 GB free**. **14 GB hosted runners cannot hold Chromium 159.**

### Known way to beat the 6 h limit: *staged compilation* (NOT sufficient for disk)

Reference given: **`vpday/ungoogled-chromium-windows`** (V2EX `t/1253032`:
"针对 GitHub Actions 单次 6 小时的限制，我把编译拆成了多个 Job，打包传递中间产物来分段持续编译").

What it actually does (verified in
`.github/workflows/reusable-build.yml` + `.github/actions/stage/index.js`):

1. A **reusable workflow** chains **N sequential jobs** (`build-1..N`, N=8),
   `needs` previous, `if: needs.*.outputs.finished != 'true'`.
2. Each job re-checks-out + prepares, then runs the real build wrapped in
   **GNU `timeout -v -k 5m -s INT <secs>`**.
3. `secs = min(maximumBuildSeconds ~= 5h15m, 21600 - totalElapsed - reserveSeconds ~= 35m)`.
   `21600`s = **6 h from job `created_at`**. `totalElapsed` is read via
   **GitHub API `GET /repos/{o}/{r}/actions/runs/{id}/jobs`** (counts queue,
   respects `run_attempt`, matches `runner_name`), else fallback
   `actionElapsed + 30m`. **`reserveSeconds` reserves time to stop, unmount,
   compress, upload.**
4. `SIGINT` then `SIGKILL`. **`retCode==124 || (137 && elapsed≥timeout-60)` =
   timeout, not failure.** Other non-zero = fail. Too little time + no artifact =
   error; if `from_artifact`, keep cache artifact for next stage.
5. **On timeout:** `tar -I "zstd -3 -T0"` the whole `build/src` (incl. already
   built `out/`), excluding FUSE mounts; **upload cache artifact** (retry 5,
   retention 4d, `compressionLevel:0`, `deleteArtifact` first). **On success:**
   upload final artifact, `finished=true`.
6. **Next job** `from_artifact=true`, downloads + restores `src` (retry 3), and
   **resumes with ninja (incremental)**. `complete` job
   `if: always() && !failure && !cancelled`, fails if no `finished==true`.
7. Cleanup: unmount `ciopfs`, handle `SIGTERM`/`SIGINT`, `pip install`
   toolchain bits, `@actions/artifact`.

**But:** that project builds **Windows** Chromium on a smaller target; the
staged trick solves **time, not the 14 GB disk**. Every stage still must fit
all of Chromium. For **Cromite 159 Android** it does **not** work on stock
hosted runners. You need **larger hosted runners** *or* **self-hosted**.

### Recommended for Cromite 159: **self-hosted**

On a self-hosted runner **both limits vanish**: **5-day** job cap + **your
disk**. (This machine: `/data` ~137 GB free + workspace ~25 GB.)

Register a runner (not currently registered):
```bash
# registration token (needs admin):
gh api repos/WJQSERVER/cromite/actions/runners/registration-token --jq .token
# or use upstream's tooling in uazo/cromite tools/images/github-runner
```
Upstream `uazo/cromite` ships `tools/images/github-runner`. This repo does not.
**A no-container self-hosted Debian-13 path already exists in
`docs/HOW_TO_BUILD.md`**, which explicitly lists upstream container steps to skip.

## Migrated workflows

| File | From upstream | Runner | Notes |
|---|---|---|---|
| `check-git-apply.yaml` | `check-git-apply.yaml` | `ubuntu-latest` | Patches apply + round-trip; **PR creation optional** (`CROMITE_PULLS` → `GITHUB_TOKEN` fallback). |
| `build-cromite.yaml` | `build_cromite.yaml` | **self-hosted** | Chromium **159.0.8154.33**, no containers/`uazo/*`, no `tools/images`, `workflow_dispatch`. `timeout-minutes:1440`. |
| `update-patches-doc.yaml` | `update-patches-doc.yaml` | `ubuntu-latest` | Regenerate `docs/PATCHES.md` (`tools/extract-all-patch-data.sh`). |
| `check-nist.yaml` | `check_nist.yaml` | `ubuntu-latest` | NIST CVE check; PR optional. |
| `stale.yml` | `stale.yml` | `ubuntu-latest` | Unchanged aside from version bump. |
| `gerrit-sync.yaml` | `gerrit-sync.yaml` | `ubuntu-latest` | Gerrit sync (`tools/gerrit`, Node 22). |

### Adaptations applied

- `uazo/cromite` → `WJQSERVER/cromite`; `master` → `main` (+ `rebase-159`).
- `actions/*` bumped (`checkout@v4`, `cache@v4`, etc.; upstream used v2).
- Hard-coded `uazo/cromite` checkout removed → checkout `.` / this repo.
- Secrets reduced; **no `CROMITE_PULLS` requirement**, **no signing required**
  (`USE_KEYSTORE` unset → debug key; see HOW_TO_BUILD "What this guide does not cover").

## Upstream workflows NOT migrated (and why)

| Upstream | Reason |
|---|---|
| `build_cromite.yaml` *as-is* | Requires **uazo self-hosted `ci`/`dev`** runners + **Docker** + **uazo/* images** + `tools/images/` + `/storage`,`/win_sdk`, kythe, `ninjatracing`, `mtool`, `secrets.KEYSTORE*`. **Migrated in simplified no-container form** instead. |
| `build_additional_targets.yaml`, `release_additional_targets.yaml` | Same self-hosted + uazo image + secrets stack. |
| `release.yaml` | Self-hosted + signing keystore + publishing secrets + uazo image. |
| `execute-tests.yaml` | Self-hosted + `uazo/bromite-build` + KVM; references **bromite**, not Cromite 159. |
| `build-images.yaml`, `build-sysbox.yaml` | Builds/pushes **uazo-namespaced** Docker images / patched sysbox; needs registry creds + `tools/images`. |
| `update_fdroid_repo.yaml` | Self-hosted + `uazo/fdroidserver` + proxy/socat + fdroid secrets. |
| `check_nist`/`stale`/`gerrit-sync`/`update-filters`/`update-patches-doc` | Migrated (stock runner) where applicable. |
| `update-filters.yml` | Partially; uses `pages` branch + ad-block filter sources. Not migrated verbatim. |

## Required secrets (all optional unless noted)

- `CROMITE_PULLS` — auto-PR token (falls back to `GITHUB_TOKEN`).
- `CROMITE_PREF_HASH_SEED_BIN` — 64 hex; stable pref-hash seed for updates
  (this repo's `build/cromite.gn_args` reads it via `getenv()`); **do not**
  publish build dirs since GN writes it into `out/`.
- `USE_KEYSTORE`, `KEYSTORE`, `KEYSTORE_PASSPHRASE`, `KEYSTORE_PASSWORD` —
  release signing; **unset = Chromium debug key** (see HOW_TO_BUILD).
- `CROMITE_PREF_HASH_SEED_BIN`/`TARGET_ISDEBUG` env read by `cromite.gn_args`.

## Runner requirements (full build)

- Self-hosted Linux (recommended **Debian 13 amd64**), `sudo`, `git`, `python3`,
  `curl`, `lsb-release`, `file`, `xz-utils`, `bzip2`, `unzip`, `dos2unix`,
  `wiggle`, `patchutils`.
- `depot_tools` on `PATH`, `DEPOT_TOOLS_UPDATE=0`, `python3_bin_reldir.txt`.
- **Chromium Android build deps**: `build/install-build-deps.sh`.
- Android SDK/NDK (depot_tools pulls prebuilts via `gclient`).
- **Disk ≥100 GB free** (src ~37 GB + deps + `out/`); **RAM ≥16 GB** recommended.
- Network to `chromium.googlesource.com`, `storage.googleapis.com`,
  `dl.google.com`, `pypi.org`, `registry.npmjs.org`, `github.com`.
- `CROMITE_PREF_HASH_SEED_BIN` in every shell that runs `gn`/build.

## What is NOT verified

- **No end-to-end Chromium 159 compile has been run.** No runner is registered;
  `chromium.googlesource.com` was intermittently unreachable from this host
  (though reachable in CI generally); `SuperPatchUtils` internals not read;
  `uazo/*` Docker images not pulled. Structure, naming, reference rewrites,
  and GN/ninja steps are taken from **this repo's `docs/HOW_TO_BUILD.md`** +
  upstream workflows, not from a successful run.
- The staged-hosted pattern is **documented above + referenced**, but **no
  staged variant is shipped** here because it cannot rescue the 14 GB disk for
  Chromium; `build-cromite.yaml` uses **self-hosted**.
