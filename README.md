<div align="center">
  <a href="https://axyndra-research.org">
    <img src="./logo-banner.png" alt="Axyndra Research — Intelligence without brute force." width="290" />
  </a>

  <h3>Independent Computational Physics &amp; Discrete Optimization Research</h3>

  <p>
    <a href="https://axyndra-research.org"><strong>Website</strong></a> &middot;
    <a href="https://axyndra-research.org/q-genesis/"><strong>Project Q-Genesis</strong></a> &middot;
    <a href="https://github.com/Axyndra-Research/axyndra-rg-ising"><strong>4L-RG Replication Repo</strong></a> &middot;
    <a href="https://doi.org/10.5281/zenodo.24957788"><strong>DOI: 10.5281/zenodo.24957788</strong></a> &middot;
    <a href="mailto:chris@axyndra-research.org"><strong>chris@axyndra-research.org</strong></a>
  </p>
</div>

---

### Mission
**Axyndra Research** develops sparse, structure-aware algorithms for frustrated spin glasses, discrete optimization, and computational physics—prioritizing collective dynamics and real-space renormalization over brute-force compute scale.

### Flagship Release — Project Q-Genesis (`4L-RG`)
Our open-source MIT replication package [**`axyndra-rg-ising`**](https://github.com/Axyndra-Research/axyndra-rg-ising) introduces **4-Level Recursive Real-Space Domain Renormalization (`4L-RG`)**, a pure $O(n\Delta)$ sparse, engine-agnostic collective tunneling operator accelerating both GPU Discrete Simulated Bifurcation (`dSB`) and fused native CUDA C++ 128-replica Parallel Tempering + Isoenergetic Cluster Moves (`PT+ICM`) up to **$n = 65,536$ spins** in `< 380 MB` VRAM.

| Benchmark Suite | Scale ($n$) | Verified Result (RTX 4090, FP64-Audited, Full Wall-Clock) |
|---|---:|---|
| **Stanford G-set Max-Cut (`G11`–`G81`)** | 800 – 20,000 | **`99.906%`** mean of published records; **`5/5`** wins vs native CUDA `PT+ICM` on `7k–20k` (`G77`/`G81` exceed classic records in 10–12 s) |
| **NP-Hard 3D Edwards–Anderson (`30³`)** | 27,000 | **`3.66×`** wall-clock TTT speedup vs identical 37.7B-updates/s native CUDA `PT+ICM` |
| **Non-Planar Chimera (`44×44`, $K_{4,4}$)** | 15,488 | **`8.77×`** wall-clock TTT speedup (`5/5` multi-seed wins, Wilcoxon $p = 0.0098$) |
| **2D Frustrated Torus (`256×256`)** | 65,536 | **`>9.80×`** wall-clock TTT speedup in `< 380 MB` VRAM |
| **3D Exact Tile-Planted vs Exact Solvers** | 512 – 13,824 | **`5/5`** certified `0.000%` optimal in `0.03–0.33 s` (HiGHS MILP & 16-thread CP-SAT timed out at `15–29 s`) |

> **Scientific Integrity & Honest Scope:** Every release includes a clean-room mathematical specification ([`PAPER_SPEC.md`](https://github.com/Axyndra-Research/axyndra-rg-ising/blob/main/PAPER_SPEC.md)), zero-shared-code verification tests, and explicit negative controls documenting where `4L-RG` does *not* help (dense SK spin glasses, random 3-SAT at $\alpha = 4.26$, random 3-regular expanders for `dSB+4L-RG`).

### Correspondence & External Reproduction
We actively welcome independent external reproduction, stronger baselines, and adversarial counterexamples:
- **Lab Portal:** https://axyndra-research.org
- **Project Q-Genesis:** https://axyndra-research.org/q-genesis/
- **Email:** chris@axyndra-research.org
