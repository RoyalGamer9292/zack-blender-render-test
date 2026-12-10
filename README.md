# zack-blender-render-test

Step 0 benchmark: prove Blender renders on free GitHub Actions runners
(Cycles CPU speed test). Test repo only — no production code.

## Provenance

- `.github/workflows/benchmark.yml` and `scripts/bench_scene.py` are copied
  verbatim from `tahseen-javed/zack-d-films-blender` (public repo), which renders
  Zack D. Films-style 3D Shorts in Blender on GitHub Actions.
- The benchmark renders 3 frames at 4 sample/bounce settings (32/12, 16/12,
  16/4, 8/4) at 1080x1920 and prints `BENCH ... sustained=<s>` per setting,
  plus `$(nproc)` cores, in the job summary.

## How to run

Actions tab -> **benchmark** -> Run workflow. No secrets needed.
Expected cost: ~20-40 runner-minutes, $0 on a public repo.

## What it proves

That Blender 5.3.0 downloads and runs on the free runner, and the real
seconds-per-frame on the actual hardware — the number every later render-time
estimate depends on.
