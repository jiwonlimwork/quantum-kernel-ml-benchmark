# Quantum Kernel Learning: Performance Benchmarking and Encoding Optimization

**Research question:** To what extent can quantum feature-map input scaling and SVM regularization narrow the performance gap relative to classical kernels, under training-only hyperparameter selection?

**Key result:** The exact simulated quantum fidelity kernel's mean outer-test ROC-AUC changed from **0.8690 to 0.9817** after joint tuning across 27 matched conditions. Tuned RBF and linear models achieved 0.9882 and 0.9885, respectively. Angle scaling alone produced a larger average AUC gain than C tuning alone in the tested grids. These are exploratory CPU-simulation results, not evidence of hardware quantum advantage.

![Fixed versus tuned mean ROC-AUC](quantum_kernel_outputs/auc_fixed_vs_tuned.png)

| Model | Fixed mean ROC-AUC | Tuned mean ROC-AUC | Change |
|---|---:|---:|---:|
| Linear SVM | 0.9889 | 0.9885 | -0.0005 |
| RBF SVM | 0.9899 | 0.9882 | -0.0017 |
| Quantum fidelity + SVM | 0.8690 | 0.9817 | +0.1126 |

## Quantum ablation: input scaling vs. C

| Configuration | Mean ROC-AUC | Mean accuracy |
|---|---:|---:|
| Q1 Fixed | 0.8690 | 0.7932 |
| Q2 Scale only | 0.9763 | 0.9311 |
| Q3 C only | 0.8687 | 0.7473 |
| Q4 Joint | 0.9817 | 0.9451 |

![Quantum ablation ROC-AUC](quantum_kernel_outputs/quantum_ablation_auc.png)

## Study design

- Data: 357 images of digits 3 and 8 from scikit-learn.
- Main benchmark: 3 seeds × 3 training sizes (60, 120, 240) × 3 feature dimensions/qubits (2, 4, 6) × 3 classifiers = 81 evaluations.
- Leakage prevention: stratified outer train/test splits; training-only preprocessing; three-fold stratified inner CV for all hyperparameter selection; preprocessing refitted independently in each fold.
- Quantum model: Qiskit ZZ feature map, exact fidelity Gram matrix and classical precomputed-kernel SVM.
- Tuning: four quantum ablation arms (fixed, scale only, C only, joint); classical linear and RBF kernels tuned using the same inner splits. Outer-test scores use direct Qiskit statevectors.
- Diagnostics: train-kernel geometry, selected scales, circuit repetitions and logical resources. The vectorized single-repetition inner-search implementation is checked against Qiskit.

![Selected angle scales](quantum_kernel_outputs/selected_angle_scales.png)

## Runtime and resource considerations

![Main benchmark runtime](quantum_kernel_outputs/runtime_by_size.png)

Model runtime is measured in the particular CPU environment; it excludes shared preprocessing and circuit construction and is not a quantum-device benchmark. Combined inner-CV search cost is recorded separately. The notebook generates its result tables and numerical findings directly from the current run; README values describe this captured reference execution.

## Reproduce the experiment

1. Open [quantum_kernel_benchmark.ipynb](quantum_kernel_benchmark.ipynb) in Colab or Jupyter.
2. Use a CPU runtime, run the installation cell, then run all subsequent cells.
3. The notebook generates CSV tables, figures, configuration details, and a results ZIP.

To install locally, run `pip install -r requirements.txt`. The dependency versions are pinned to the captured reference execution; Colab runtime versions may differ. No external dataset, API key, or quantum computer is required.

## Repository contents

- **quantum_kernel_benchmark.ipynb** — executable English notebook with complete captured outputs and research interpretation.
- **requirements.txt** — Python dependencies.
- **quantum_kernel_outputs/** — main results, repeated-feature-map sensitivity, ablation and tuning results, matched comparisons, CV costs, figures and environment configuration.

## Limitations

One small dataset, reused outer splits, limited parameter grids, and exact statevector simulation restrict generalizability. The follow-up was motivated by the earlier exploratory findings, so the repeated outer splits are not independent confirmatory evidence. Real quantum hardware, finite-shot errors, device noise, and hardware-specific execution costs were not tested. No claim of quantum advantage, publication, or quantum device performance is made.

## References

- Shaydulin & Wild (2022), [Importance of kernel bandwidth in quantum machine learning](https://doi.org/10.1103/PhysRevA.106.042407).
- [Qiskit quantum kernel tutorial](https://qiskit-community.github.io/qiskit-machine-learning/tutorials/03_quantum_kernel.html).
- [scikit-learn nested CV](https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html).
