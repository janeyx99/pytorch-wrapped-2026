# 2026 PyTorch Wrapped (Unofficial)

> **Inspiration & Credit:** Heavily inspired by [**2026 vLLM Wrapped**](https://yearbook.vllm.ai/wrapped/) (`yearbook.vllm.ai/wrapped`)

An unofficial community 2026 year-in-review web app (not affiliated with or endorsed by the PyTorch Foundation) covering **2,434 contributors** (uncapped — **58,371 PRs opened**, **36,367 PRs landed**, **12,333 issues closed**, **81 stable releases**, plus searchable issue-only profiles) across ten high-velocity PyTorch ecosystem repositories:

| Repository | Category | Landing Model |
|---|---|---|
| [`pytorch/pytorch`](https://github.com/pytorch/pytorch) | Core Framework | `git log main` + `is:merged` |
| [`pytorch/executorch`](https://github.com/pytorch/executorch) | On-Device & Edge | `git log main` + `is:merged` |
| [`pytorch/helion`](https://github.com/pytorch/helion) | Kernel DSL | `git log main` + `is:merged` |
| [`pytorch/torchtitan`](https://github.com/pytorch/torchtitan) | LLM Pretraining | `git log main` + `is:merged` |
| [`meta-pytorch/monarch`](https://github.com/meta-pytorch/monarch) | Single Controller | `git log main` + `is:merged` |
| [`pytorch/tensordict`](https://github.com/pytorch/tensordict) | Tensor Containers | `git log main` + `is:merged` |
| [`pytorch/test-infra`](https://github.com/pytorch/test-infra) | CI & HUD | `git log main` + `is:merged` |
| [`pytorch/FBGEMM`](https://github.com/pytorch/FBGEMM) | GPU/CPU Kernels | `git log main` + `is:merged` |
| [`pytorch/rl`](https://github.com/pytorch/rl) | Reinforcement Learning | `git log main` + `is:merged` |
| [`pytorch/ao`](https://github.com/pytorch/ao) | Quantization & Sparsity | `git log main` + `is:merged` |

## Highlights
- **Uncapped 2026 coverage** across all 10 repos (ground-truth `main` git history + full GitHub PR & review graph).
- **Contributor Age (0–100):** Weighted average age of the files you touched in 2026, scaled from `0` (created today) to `100` (dating back to PyTorch's May 2016 origin), plus the oldest artifact you edited and the year it was born.
- **Fast static architecture:** `index.html` (~50 KB) + `data/index.json` (~67 KB) + 64 sharded JSON recaps (`data/shards/00.json`–`3f.json`, ~32 KB each) for instant GitHub Pages loading, with live GitHub API fallback.
- **100% public GitHub data only:** Contains only public GitHub usernames, public display names, repository PR/review counts, and public git file stats.

## Run Locally

```bash
python3 -m http.server 8000
# Open http://localhost:8000/?handle=janeyx99
```
