<div align="center">
  <a href="https://axyndra-research.org">
    <img src="./logo-banner.png" alt="Axyndra Research — Intelligence without brute force." width="290" />
  </a>

  <h3>Independent Computational Science Lab &middot; Structure-First GPU+Exact Optimization</h3>

  <p>
    <a href="https://axyndra-research.org"><strong>Website</strong></a> &middot;
    <a href="https://axyndra-research.org/q-genesis/"><strong>Proof + Tools Hub</strong></a> &middot;
    <a href="https://github.com/Axyndra-Research/axyndra-opt"><strong>axyndra-opt v0.1.2 (PyPI) + MCP</strong></a> &middot;
    <a href="https://github.com/Axyndra-Research/axyndra-rg-ising"><strong>axyndra-rg-ising v0.2.0</strong></a> &middot;
    <a href="https://github.com/Axyndra-Research/axyndra-papers"><strong>Papers #1&ndash;#3</strong></a> &middot;
    <a href="https://doi.org/10.5281/zenodo.24985386"><strong>Paper #3 DOI</strong></a> &middot;
    <a href="https://x.com/axyndraresearch"><strong>X (@axyndraresearch)</strong></a>
  </p>
</div>

---

### Mission
**Axyndra Research** builds **structure-first GPU+Exact hybrid solvers** for computational physics and hard combinatorial optimization. Instead of scaling brute-force compute blindly, we exploit exact algebraic, dual, and geometric structure inside runtime-NVRTC CUDA kernels paired with open-source exact HiGHS LP/MILP verification on a single consumer NVIDIA RTX 4090—and publish every negative control where simpler classical methods win.

---

### Live ZIB-QOBLIB Triple Crown (`395 / 395` CI-Verified, Zero Reference Leakage)
Solved strictly from raw instance files on a single RTX 4090 (`$0` cloud spend) with independent zero-shared-code exact verification mirroring ZIB's official Rust checkers (**116 strict All-Time #1 records** vs. all open PRs + **34 proven global optimalities**):

| QOBLIB Track | Live PR | Verified | vs. `main` | vs. All Open PRs | Proven Opt. | Headline Margin & Honest Boundary |
|---|---|---:|---|---|---:|---|
| **`08-network`** | [PR #109](https://github.com/ZIB-AOPT/QOBLIB/pull/109) | `13/13` | `10` new, `3` tie | **`10/10` #1** (`network14–23`) | `0` | Up to **`-20,302` (`-3.08%`)** via 32-lane warp LP duality (`259k–1.36M` digraphs/s); boundary: `network24` `+0.27%` |
| **`06-portfolio`** | [PR #110](https://github.com/ZIB-AOPT/QOBLIB/pull/110) | `192/192` | **`192/192` undefeated** | **`84` #1 + `104` tie** (`128/128` undefeated on `a200`/`a400`) | **`24`** | Up to **`-986,875`** via rank-29 spectral factorization + 5 exact-`int64` warp CUDA kernels (`0`-bit drift); boundary: `4` `a050` `l1e-02` trail PR #105 |
| **`04-steiner`** | [PR #111](https://github.com/ZIB-AOPT/QOBLIB/pull/111) | `190/190` | `147` first open, `2` imp., `39` tie, `2` `+1` | **`22` #1 + `153` tie** (`175/190` >= all PRs) | **`10`** | Up to **`-3`** vs. PR #88 (`-18` vs. PR #62) via single-launch block-sync CUDA Dreyfus–Wagner in **`19.7 s` mean** (vs. `600–5,437 s`); `15` trail by `+1..+2` |

---

### Open-Source Repositories & Publications

| Repository | Release | Summary |
|---|---|---|
| [**`axyndra-opt`**](https://github.com/Axyndra-Research/axyndra-opt) | [`v0.1.2`](https://github.com/Axyndra-Research/axyndra-opt/releases/tag/v0.1.2) &middot; [PyPI](https://pypi.org/project/axyndra-opt/) (MIT) | Unified Python + NVRTC-CUDA + HiGHS MILP suite (`solve_ising`, `solve_low_rank_qp`/`solve_portfolio`, `solve_network_qap`, `solve_steiner_packing`), automatic `detect_structure()` + `dense_full_rank_psd` gate, mandatory exact verification, **`23.35 s`** 5-regime `axyndra-opt bench`, and zero-dependency local **`axyndra-opt-mcp`** stdio server (`0.133 s` verified RAG allocation, `0.138 s` proven-optimal 3D routing). |
| [**`axyndra-rg-ising`**](https://github.com/Axyndra-Research/axyndra-rg-ising) | [`v0.2.0`](https://github.com/Axyndra-Research/axyndra-rg-ising/releases/tag/v0.2.0) (MIT) | Standalone `4L-RG-v2`, 100%-GPU `CorrCore`/`CorrTunnel-RG` (`7/7` expander wins up to `9.58x` vs `v2`, $p=0.00195$), and `AEGSelfGate` — verified **`125/125`** across Ampere, Ada, & Blackwell GPUs up to **`4,194,304` spins in `2.97 GiB` VRAM**. |
| [**`axyndra-papers`**](https://github.com/Axyndra-Research/axyndra-papers) | [`v2026.12`](https://github.com/Axyndra-Research/axyndra-papers/releases/tag/v2026.12) | REVTeX 4.2 LaTeX sources, vector figures, Overleaf ZIPs, and arXiv tarballs for **Paper #1** ([Zenodo DOI 10.5281/zenodo.24962918](https://doi.org/10.5281/zenodo.24962918)), **Paper #2** ([DOI 10.5281/zenodo.24985384](https://doi.org/10.5281/zenodo.24985384)), and **Paper #3** ([DOI 10.5281/zenodo.24985386](https://doi.org/10.5281/zenodo.24985386)). |

---

> **Scientific Integrity & Published Negative Controls:**
> Every release pairs exact verification with explicit failure boundaries:
> - **`Q-Neural` (`Q06-E004B`):** GPU `AEG-QUBO` beat `0.05 s` coordinate descent on **`0 / 192`** real `Qwen3.5 BF16` quantization rows (dense full-rank PSD Hessians, `rank=512`, `0%` cal/eval overlap). Branch terminated and encoded as the automatic `dense_full_rank_psd` router gate in `axyndra-opt`.
> - **Dense SK spin glasses & temporary MIS penalty relaxation (`P=1.15`, `0/9`):** Cleanly self-gated or rejected.
> - **QOBLIB Boundaries:** `network24` (`+0.27%`), `4` `a050` `l1e-02` instances trailing PR #105 (`+991..+4,742`), and `15/190` `04-steiner` switchboxes trailing 600–5,437 s PRs by `+1..+2` (`2` `+1` vs. `main`).

### Correspondence & External Reproduction
- **Proof + Tools Hub:** https://axyndra-research.org/q-genesis/
- **Lab Portal:** https://axyndra-research.org
- **X (Twitter):** https://x.com/axyndraresearch (`@axyndraresearch`)
- **Email:** chris@axyndra-research.org
