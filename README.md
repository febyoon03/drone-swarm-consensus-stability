# Drone Swarm Consensus Stability Analysis

Monte Carlo validation of stochastic consensus stability theory for a drone swarm modeled as a random geometric graph, using Lyapunov/graph-theoretic tools (Laplacian eigenvalues) to predict — and then verify — steady-state formation error under noise.

## The most important thing about this project isn't a number — it's a caught bug

The theoretical steady-state MSE formula originally used here, `σ²/(2ε) · Σ(1/λⱼ)`, is a **small-step (continuous-time) approximation** of the true discrete-time consensus dynamics — valid only when `ε·λⱼ ≪ 1` for every Laplacian eigenvalue. With `ε = 0.15` and `λ_max` in the 5-9 range for these graphs, `ε·λ_max` is close to 1, not small, so that approximation was systematically wrong. The tell: the ratio between the theory formula's prediction and the Monte Carlo result was *not* random scatter — it was a constant multiple (~4x) across every noise level tested, which is the signature of a missing scaling factor, not simulation noise.

The fix: the exact discrete-time AR(1) steady-state variance per graph mode is `σ²/(1-(1-ε·λⱼ)²)`, not the small-step approximation. Accounting for that, plus the two independent spatial dimensions and the per-node mean (both already present in the simulation but missing from the original theory function), brings theory and simulation into agreement to within ~1%. See `theoretical_delta_ss()` in [`monte_carlo_consensus_stability.ipynb`](monte_carlo_consensus_stability.ipynb) for the corrected formula and the comment explaining why the original one was wrong.

## Motivation

A drone swarm trying to hold formation under communication-graph constraints and sensor noise needs both a theoretical stability condition (how does connectivity, encoded in the graph Laplacian's eigenvalues, bound the noise gain?) and empirical confirmation that the theory's assumptions actually hold for the step sizes being used in practice.

## Approach

- **Graph model:** `N=10` drones as nodes of a random geometric graph (connected by construction — radius increased until connectivity holds).
- **Dynamics:** discrete-time consensus update `x_{k+1} = (I - εL) x_k + w_k`, with `w_k` additive Gaussian noise (σ per dimension) and `L` the graph Laplacian.
- **Stability condition:** `ε < 2/λ_max` (from the graph's largest Laplacian eigenvalue) — verified directly rather than just asserted.
- **Validation:** 80 Monte Carlo trials per noise level (σ ∈ {0.05, 0.1, 0.2, 0.3, 0.4}), steady-state MSE averaged over the last 100 of 500 timesteps, compared against the (corrected) theoretical prediction.
- **Supporting notebook** ([`laplacian_eigenvalues_and_connectivity.ipynb`](laplacian_eigenvalues_and_connectivity.ipynb)): four smaller demonstrations — connected vs. disconnected graph eigenvalue spectra (disconnected graphs have a zero eigenvalue with multiplicity > 1, which is exactly the graph-theoretic signature of "the swarm can't reach consensus"), consensus convergence speed under weak (path graph) vs. strong (complete graph) connectivity, consensus error under noise, and steady-state MSE vs. noise strength for weak vs. strong connectivity.

## Results

**Corrected theory vs. Monte Carlo** (independent verification run — see note below on why these numbers are a fresh run, not the original buggy-formula printout):

| Noise σ | MC Mean MSE | MC Std | Theory MSE (corrected) | Agreement |
|---|---|---|---|---|
| 0.05 | 0.013574 | 0.002772 | 0.013666 | 0.7% |
| 0.10 | 0.054295 | 0.011090 | 0.054663 | 0.7% |
| 0.20 | 0.217182 | 0.044358 | 0.218654 | 0.7% |
| 0.30 | 0.488659 | 0.099806 | 0.491971 | 0.7% |
| 0.40 | 0.868727 | 0.177432 | 0.874616 | 0.7% |

![Monte Carlo vs. corrected theory](figures/fig3_mc_vs_theory.png)
![AWGN noise verification](figures/fig1_awgn_verification.png)
![Mean-square stability over time](figures/fig2_mean_square_stability.png)

**Takeaway:** steady-state formation error scales with noise variance and inversely with connectivity (Laplacian eigenvalue magnitude), exactly as the corrected theory predicts — and now the theory is actually quantitatively predictive (~1% agreement), not just qualitatively right.

## Tech stack

Python, NumPy, NetworkX, Matplotlib, pandas, seaborn, SciPy.

## How to run

```bash
pip install numpy networkx matplotlib pandas seaborn scipy
```
Open either notebook and run top to bottom. Both are self-contained (no external data or API keys needed).

## Limitations / what's next

- The results table above is from an independent verification run of the corrected code (different random graph instance than whatever originally produced the buggy printout that surfaced this bug) — the specific λ₂/λ_max values will differ run to run since the graph is randomly generated, but the corrected formula's ~1% agreement with simulation held consistently across multiple independent runs while testing this fix, not just the one shown.
- N=10 is small; whether the small residual (~0.7%) gap holds at larger swarm sizes, or whether finite-time/finite-trial-count effects grow, isn't tested here.
- The graph topology is fixed for the duration of each run — no time-varying connectivity (drones moving in/out of communication range mid-flight), which is a more realistic swarm scenario.

## Credits

Built independently.
