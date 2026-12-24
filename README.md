# SNS TF-QKD: environmental phase disruption and error detection

A density-matrix simulation of the **Sending-or-Not-Sending Twin-Field Quantum Key Distribution (SNS TF-QKD)** protocol. It studies how a phase error in Bob's pulse, caused by environmental disruption such as thermal drift or fibre vibration, lowers the fidelity of his state, and how that loss of fidelity appears at the central station (Charlie) as **double clicks** and **wrong-detector clicks**.

This code accompanies the poster *Simulation-Based Study on Environmental Disruption and Error Detection in TF-QKD Protocol* (Department of Physics, Fergusson College (Autonomous), Pune).

## What the simulation models

| Part | Model |
|---|---|
| Laser pulses | Weak coherent states \|α⟩ with mean photon number μ, written in a Fock basis truncated at n photons |
| States | Density matrices ρ = \|α⟩⟨α\| |
| Phase error | Bob's pulse has phase Δθ relative to Alice's (Alice is the phase reference) |
| Noisy source | Bob's pulse is ideal with probability 1 − p and faulty with probability p: σ = (1 − p) ρ_ideal + p ρ_Δθ |
| Comparison | Uhlmann fidelity F(ρ, σ) = (Tr √(√ρ σ √ρ))² |
| Charlie | 50:50 beam splitter: D0 receives (α + β)/√2, D1 receives (α − β)/√2 |
| Detectors | Threshold detectors: a click means at least one photon |

## Results

All results use μ = 0.25 and cutoff n = 5.

| Graph | Closed form | Main observation |
|---|---|---|
| 1. Fidelity vs probability of error | F = 1 − p(1 − e^(−4μ sin²(Δθ/2))) | F falls linearly with p; larger Δθ gives a steeper line |
| 2. Double click vs probability of error | P_dc = p · P_dc(Δθ) | Linear in p; zero at every p for Δθ = 180° |
| 3. Double click vs phase error | P_dc = (1 − e^(−2μ cos²(Δθ/2)))(1 − e^(−2μ sin²(Δθ/2))) | Symmetric about 90°, where it peaks at 0.0489 |
| 4. Double click vs fidelity | P_dc(F) = (1 − √F)(1 − e^(−2μ)/√F) | Peaks at F ≈ 0.61: lower fidelity does not always mean more double clicks |
| 5. Fidelity vs double click | F = 1 − (P_dc / P_dc(Δθ)) (1 − e^(−4μ sin²(Δθ/2))) | One straight line per Δθ; the same fidelity can come with different double-click rates |
| 6. Wrong single click vs fidelity | P_wsc(F) = e^(−2μ)(1/√F − 1) | Wrong-detector clicks rise steadily as F falls |

The last cell of the notebook checks the simulated values against these formulas; they agree to five decimal places.

Selected values (every pulse faulty, p = 1):

| Δθ | F | P(double click) | P(wrong single click) | Phase-error rate e_X |
|---|---|---|---|---|
| 30° | 0.935 | 0.0123 | 0.0207 | 5.4% |
| 60° | 0.779 | 0.0367 | 0.0808 | 22.6% |
| 90° | 0.607 | 0.0489 | 0.1723 | 50.0% |
| 180° | 0.368 | 0 | 0.3935 | 100% |

e_X is the fraction of single clicks that land on the wrong detector, the quantity that enters the key-rate formula through h(e_X).

![Fidelity vs probability of error](figures/1_fidelity_vs_error_probability.png)
![Double click vs phase error](figures/3_double_click_vs_phase_error.png)
![Wrong single click vs fidelity](figures/6_wrong_single_click_vs_fidelity.png)

All six figures are in [`figures/`](figures/).

## Running it

Requires Python 3.10 or newer.

```bash
pip install -r requirements.txt
jupyter notebook TF_QKD_simulation.ipynb
```

Or open the notebook in VS Code with the Jupyter extension and choose **Run All**. The figures are saved to `figures/`.

## Assumptions and limitations

- **Phases are known.** This is the X-window (phase-matched) picture after the phases are announced. In Z windows the phases are random, so phase errors do not affect key bits.
- **Equal intensities, no loss.** Alice and Bob both send μ = 0.25, and no fibre loss or detector inefficiency is included. For realistic distances, replace μ with μη.
- **Ideal components.** A perfect 50:50 beam splitter, perfect mode overlap and no dark counts.
- **Two-state error model.** Each pulse is either perfect or wrong by exactly Δθ. Real phase noise is continuous; a Gaussian spread of phases is the natural next step.
- **Error bars are predictions.** They show the binomial scatter √(P(1 − P)/N) expected from N = 1000 pulses, an assumed value, not measured data.
- **Bright-pulse effects.** At μ = 0.25 some wrong clicks become double clicks and are discarded, so e_X lies slightly below the weak-pulse limit sin²(Δθ/2) (for example 5.4% instead of 6.7% at 30°).

## Authors

H. Singh, N. Javiya, A. Shaikh, H. Gholap (Department of Physics, Fergusson College (Autonomous), Pune).

## References

- M. Lucamarini et al., *Nature* **557**, 400 (2018).
- X.-B. Wang, Z.-W. Yu and X.-L. Hu, *Phys. Rev. A* **98**, 062323 (2018).
- X. Ma et al., *Phys. Rev. X* **8**, 031043 (2018).
- Y. Liu et al., *Phys. Rev. Lett.* **123**, 100505 (2019).
- Z.-W. Yu et al., *Sci. Rep.* **9**, 3080 (2019).
- H. Xu et al., *Phys. Rev. A* **101**, 042330 (2020).

## License

[MIT](LICENSE)
