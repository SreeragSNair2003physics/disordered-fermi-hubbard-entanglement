# Entanglement growth in the disordered Fermi–Hubbard model

**Sreerag Sajeesh Nair**

A partial numerical reproduction of Figure 3(a,b) in Nokhostin Helm, Leipner-Johns and Wortis (2026), [Connecting entanglement growth with local integrals of motion in the disordered Fermi-Hubbard model](https://arxiv.org/abs/2606.15481).

## Method

- Four-site open chain, half filling, with two fermions of each spin (36 Fock states).
- Nearest-neighbour hopping, onsite interaction and independent charge/spin disorder uniformly sampled from [-16, 16], using hopping units.
- Exact diagonalization, unitary time evolution in the energy basis and half-chain von Neumann entropy in bits via singular value decomposition.
- 1,800 paired disorder and initial Fock-state draws for U = 0 and U = 1, with 61 logarithmically spaced times from 0.01 to 1,000 (seed 20261128).

## Results

| Time (hbar/t_h) | U = 0 (bits) | U = 1 (bits) |
| --------------: | -----------: | -----------: |
|           0.825 |        0.348 |        0.349 |
|           1.468 |        0.304 |        0.309 |
|           1,000 |        0.317 |        0.349 |

<img width="777" height="549" alt="Wortis_Figure3_Reproduction" src="https://github.com/user-attachments/assets/8c3ec64d-e9d3-44b4-8922-72f716460c5b" />


The curves show the early rise, peak and dip of the published L = 4 traces, with modestly greater interacting entropy at late sampled times. The notebook includes a comparison with approximate readings from the published figure and pointwise standard errors of the means.

## Scope and limitations

The calculation uses the full Hamiltonian for L = 4 and a finite time window. The ensemble means depend on the random sample and time grid. The published larger sizes, longer times, unequal disorder and optimized local integrals of motion (LIOMs) are outside this reproduction. The results do not establish logarithmic growth or asymptotic saturation.

## Run

Open the accompanying IPython notebook in Google Colab or Jupyter and run all cells in order. Dependencies: Python 3.10+ (for integer bit counting), NumPy and Matplotlib.

## Fair use of AI

ChatGPT assisted with documentation suggestions and drafting this README. This repository contains my completed notebook with the original paper cited above. 


