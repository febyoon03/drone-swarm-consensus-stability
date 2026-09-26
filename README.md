```markdown
# Drone Swarm Consensus Stability Analysis

Monte Carlo simulation of consensus stability in a drone swarm.

The swarm is a **random geometric graph**: drones are nodes, communication links are edges. Graph Laplacian eigenvalues predict how noise affects formation stability. The prediction is checked against simulation.

## Project Note: Finding and Fixing a Theory Error

The original formula was:

$$
\frac{\sigma^2}{2\epsilon}\sum_j\frac{1}{\lambda_j}
$$

This is a small-step approximation. It only works when $\epsilon\lambda_j \ll 1$ for every eigenvalue.

Here, $\epsilon = 0.15$ and $\lambda_{\max}$ was around 5–9. So $\epsilon\lambda_{\max}$ was close to 1, not small. The approximation broke down.

**How I caught it:** the gap between theory and simulation was a nearly constant factor (about 4×) across every noise level. Random error doesn't look like that. A missing scaling factor does.

**The fix:** use the exact discrete-time formula instead:

$$
\frac{\sigma^2}{1-(1-\epsilon\lambda_j)^2}
$$

I also added two things missing from the original theory: the two spatial dimensions, and the per-node mean. After that, theory matched simulation within about 1%.

Fix is in `theoretical_delta_ss()` in [`monte_carlo_consensus_stability.ipynb`](monte_carlo_consensus_stability.ipynb).

## Motivation

A drone swarm needs to hold formation despite noise and limited communication. Two questions:

1. How does connectivity affect consensus under noise?
2. Does the theory hold for the step size used in simulation?

## Approach

- **Graph:** 10 drones, random geometric graph. Connection radius increased until connected.
- **Dynamics:** $x_{k+1} = (I - \epsilon L)x_k + w_k$. $L$ is the graph Laplacian, $w_k$ is Gaussian noise (σ per dimension).
- **Stability condition:** $\epsilon < 2/\lambda_{\max}$. Checked directly for each graph.
- **Validation:** 80 trials per noise level ($\sigma \in \{0.05, 0.1, 0.2, 0.3, 0.4\}$). 500 timesteps per trial, steady-state MSE from the last 100.
- **Supporting notebook** ([`laplacian_eigenvalues_and_connectivity.ipynb`](laplacian_eigenvalues_and_connectivity.ipynb)): 4 smaller demos — connected vs. disconnected graphs, weak vs. strong connectivity convergence speed, noise effects, and steady-state MSE vs. connectivity.

## Results

Independent verification run, on a different random graph than the one that first revealed the error:

| Noise σ | MC Mean MSE | MC Std | Theory MSE | Agreement |
|---|---|---|---|---|
| 0.05 | 0.013574 | 0.002772 | 0.013666 | 0.7% |
| 0.10 | 0.054295 | 0.011090 | 0.054663 | 0.7% |
| 0.20 | 0.217182 | 0.044358 | 0.218654 | 0.7% |
| 0.30 | 0.488659 | 0.099806 | 0.491971 | 0.7% |
| 0.40 | 0.868727 | 0.177432 | 0.874616 | 0.7% |

![Monte Carlo vs. corrected theory](figures/fig3_mc_vs_theory.png)
![AWGN noise verification](figures/fig1_awgn_verification.png)
![Mean-square stability over time](figures/fig2_mean_square_stability.png)

Formation error grows with noise. It shrinks with stronger connectivity. Just as the corrected theory predicts, within about 0.7%.

## Tech Stack

Python, NumPy, NetworkX, Matplotlib, pandas, seaborn, SciPy.

## How to Run

```bash
pip install numpy networkx matplotlib pandas seaborn scipy
```

Open either notebook, run top to bottom. No external data or API keys needed.

## Limitations

- Each run uses a new random graph, so exact eigenvalues vary. The ~1% match held across multiple runs while testing, but no formal statistical study over many graphs was done.
- $N = 10$ is small. Larger swarms may behave differently.
- Graph topology is fixed per run. No drones moving in or out of range over time.

## Credits

Built independently.
```
