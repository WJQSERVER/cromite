# Staged compilation to defeat the 6 h GitHub-hosted job limit (Cromite 159)

Reference mimicked: **`vpday/ungoogled-chromium-windows`** `win_cross`
(V2EX `t/1253032`: "针对 GitHub Actions 单次 6 小时的限制，我把编译拆成了多个
Job，打包传递中间产物来分段持续编译"). Verified by reading:

- `.github/workflows/reusable-build.yml`
- `.github/actions/stage/action.yml` + `index.js`
- `.github/actions/prepare/action.yml`
- `.github/workflows/build-x64-nightly.yml`

This doc is the **faithful, adapted blueprint** for **WJQSERVER/cromite**
(Chromium **159.0.8154.33**, Cromite patch rebase-159, Android arm64).

---

## 1. Can we mimic it? Honest answer

**Mechanism: yes, fully.** Time-budgeting, `timeout`+reserve, zstd artifact
resume + ninja incremental, job-created-at, `finished` outputs, `complete`,
retry/unmount are all plain GitHub Actions + bash; nothing in vpday is
Windows-specific in the *control flow*.

**Disk: my earlier claim was too strong.** Stock GitHub-hosted = **14 GB**.
vpday **does** make Chromium fit on stock hosted by:

1. `jlumbroso/free-disk-space@v2` (`android/dotnet/haskell/large-packages/
   docker-images: true`, `preinstalled-runtimes:false`, `swap-storage:false`)
2. **deep free-disk-space**: `sudo rm -rf` ~70 preinstalled paths
3. **30 GB swapfile** (`fallocate`→`dd`, `swapon`)
4. staged artifact: only restore `src` (+`out`); not full history.

We ship **`.github/actions/prepare-cromite`** mimicking `prepare`.

**But vpday builds Windows ungoogled-chromium; Cromite 159 builds Chromium
Android arm64**, heavier (this repo's `docs/HOW_TO_BUILD.md`: ~37 GB Chromium
+ deps + `out/arm64`, **~55 GB total, recommends ≥100 GB**, + Android SDK/NDK,
+ PGO/AFDO fetches, + 4-core RAM pressure). Even with free-disk + swap +
staging, **stock 14 GB hosted is not guaranteed** for Cromite Android. Safer:
`runs-on:` **larger hosted runner** or **self-hosted**. And on **self-hosted**
you don't need staging at all (5-day cap + your disk) — use the already-shipped
**`.github/workflows/build-cromite.yaml`** instead.

**Not shipped as a ready `.yaml`** because it cannot be verified here (no
runner, no ~100 GB, no network guarantee, Cromite-Android disk > vpday
Windows target). Follow the blueprint.

---

## 2. Control flow (from vpday reusable-build.yml, verbatim shape)

```yaml
jobs:
  build-1:
    runs-on: ubuntu-latest            # or larger / self-hosted
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/prepare-cromite
        with: { ref: '${{ github.sha }}', path: 'cromite' }
      - prepare Chromium 159 + apply Cromite patches + `gn gen`   # stage 1 only
      - id: stage
        uses: ./.github/actions/stage-cromite   # see §3
        with: { finished: false, from_artifact: false, ... }
    outputs: { finished: '${{ steps.stage.outputs.finished }}' }

  build-2:
    needs: build-1
    if: needs.build-1.outputs.finished != 'true'
    ... uses prepare-cromite ...
    - id: stage
      uses: ./.github/actions/stage-cromite
      with: { finished: '${{ join(needs.*.outputs.finished) }}', from_artifact: true, ... }
    outputs: { finished: '${{ steps.stage.outputs.finished }}' }
  # ... build-3..build-N identical, needs chained, from_artifact: true ...

  complete:
    needs: [build-1, ..., build-N]
    if: always() && !contains(needs.*.result,'failure') && !contains(needs.*.result,'cancelled')
    steps:
      - run: |
          # exit 0 if any needs.*.outputs.finished == 'true', else fail
```

`build-1` does `from_artifact: false`; later stages `from_artifact: true`.
`if: needs.build-k.outputs.finished != 'true'` stops once finished.

---

## 3. `stage-cromite` (what §2 calls) — correctness-critical parts

Adapt vpday `stage`. **Order + paths matter.** Minimal correct version:

```bash
# --- time budget (mimic stage/index.js) ---
NOW=$(date +%s); RESERVE=${RESERVE_SECONDS:-2100}; MAXSEC=${MAX_BUILD_SECONDS:-18900}
TOTAL_ELAPSED=1800   # conservative fallback
CREATED=$(curl -sS -H "Authorization: token $GITHUB_TOKEN" \
  "$GITHUB_API_URL/repos/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID/jobs?per_page=100" \
  | python3 -c 'import json,sys,os; j=json.load(sys.stdin).get("jobs",[]); \
n=os.environ.get("GITHUB_JOB",""); r=os.environ.get("RUNNER_NAME",""); \
m=next((x for x in j if x.get("status")=="in_progress" and (x.get("runner_name")==r or x.get("name")==n)),None); \
print(m.get("created_at","") if m else "")' 2>/dev/null)
[ -n "$CREATED" ] && TOTAL_ELAPSED=$(( NOW - $(date -d "$CREATED" +%s 2>/dev/null || echo $NOW) )) || true
REMAINING=$(( 21600 - TOTAL_ELAPSED - RESERVE ))         # 21600s = 6h from job created_at
SECS=$MAXSEC; [ "$REMAINING" -lt "$SECS" ] && SECS=$REMAINING
[ "$SECS" -lt 60 ] && { [ "$FROM_ARTIFACT" = true ] && { echo finished=false; exit 0; }; exit 1; }

# --- restore cache (stage k>1) ---
if [ "$FROM_ARTIFACT" = true ]; then
  # actions/download-artifact@v4 name=cromite-build-cache path="$RESTORE_DIR"
  tar -I 'zstd -d -T0' -xf "$RESTORE_DIR/artifacts.tar.zst" -C "$CHROMIUM_PARENT"   # extract src (+out)
fi

# --- run build under GNU timeout (SIGINT, then SIGKILL after 5m) ---
START=$(date +%s)
timeout -v -k 5m -s INT "$SECS" \
  python3 "$DEPOT_TOOLS/siso.py" ninja -C "$CHROMIUM_SRC/$OUT" $TARGET --offline
RC=$?; DUR=$(( $(date +%s) - START ))
TIMED_OUT=0; [ $RC -eq 124 ] && TIMED_OUT=1
[ $RC -eq 137 ] && [ $DUR -ge $(( SECS - 60 )) ] && TIMED_OUT=1   # not early OOM

if [ $RC -eq 0 ]; then
  # upload FINAL artifact; outputs.finished=true
  echo "finished=true"; exit 0
elif [ $TIMED_OUT -eq 1 ]; then
  # pack WHOLE chromium src + out, excluding FUSE mounts; upload cache; NOT a failure
  tar -I 'zstd -3 -T0' -cf artifacts.tar.zst -C "$CHROMIUM_PARENT" src \
      --exclude='src/third_party/depot_tools/win_toolchain/vs_files' ...
  # actions/upload-artifact@v4 name=cromite-build-cache path=artifacts.tar.zst retention-days:4 compressionLevel:0
  # (deleteArtifact name first; retry 5; unmount ciopfs; SIGTERM/SIGINT cleanup)
  echo "finished=false"; exit 0
else
  echo "::error::build failed rc=$RC"; exit 1
fi
```

### Path gotcha (learned, vpday uses `$BUILD_DIR/src`, we must match)

Set `CHROMIUM_PARENT=$HOME/chromium`, `CHROMIUM_SRC=$CHROMIUM_PARENT/src`.
`OUT=out/ci-...`. `tar -C "$CHROMIUM_PARENT" src` + restore
`tar -x -C "$CHROMIUM_PARENT"`. `out/` is **inside** `src`, so `src` alone
carries `out/`. (My earlier draft incorrectly `tar src out`; fixed.)

---

## 4. `prepare` (already shipped) = `.github/actions/prepare-cromite`

Mimic vpday `prepare`, adapted: **free-disk + 30 GB swap + system deps +
checkout WJQSERVER/cromite**. (Cromite's `docs/HOW_TO_BUILD.md` `flatten()`
submodule-ification, `gclient sync -D --no-history --nohooks`, `git am`
patch loop are in the self-hosted `build-cromite.yaml`; reuse them.)

---

## 5. Required secrets/vars

- `GITHUB_TOKEN` (auto; job-metadata API + `actions/*artifact`) — `actions: read`.
- `CROMITE_PREF_HASH_SEED_BIN` (optional, 64 hex; `cromite.gn_args` `getenv()`;
  do not publish `out/`).
- signing only if you later add `release`: `KEYSTORE*` (unset = debug key).

## 6. What is NOT verified

No runner registered; no ~100 GB; no `chromium.googlesource.com` guarantee;
no artifact round-trip; no ninja resume proven; Cromite Android disk >
vpday Windows. vpday's own claim isn't re-measured here. **Start from shipped
self-hosted `build-cromite.yaml`.** Numbers (6h/5d, 14 GB, ~37/~100 GB,
`maximumBuildSeconds`/`reserveSeconds`, `21600`, SIGINT/k5m, `124`/`137`,
retention4d, retry) are from upstream sources cited above.
