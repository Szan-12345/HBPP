# HBPP

An experimental implementation of **HBPP**, a transformer-inspired, physics-informed architecture with learnable basis functions.

This repository explores whether HBPP can reproduce established benchmark results and generalise to nonlinear shallow-water problems.

## Overview

The implementation is based on the work of Safari et al. (*Neurocomputing*, 702, 2026). It uses a PyTorch neural solver with learnable basis functions and a scheduled basis orthogonality regulariser.

## Experiments

### 1D viscous Burgers' equation

Reproduced the 1D viscous Burgers' equation experiment and compared the result with the exact Cole-Hopf solution.

- **Relative L2 error:** `4.8 × 10^-3`

A matching-size comparison was also performed against a Fourier-feature PINN:

| Model | Parameters | Relative L2 error | Training time |
|---|---:|---:|---:|
| HBPP | ~1M | `4.8 × 10^-3` | Baseline |
| Fourier-feature PINN | ~1M | `4.8 × 10^-3` | ~9× faster |
| Fourier-feature PINN | ~66k | `3.8 × 10^-3` | — |

All models were evaluated on the same GPU. This comparison represents a single run and a single benchmark instance, so it does not test HBPP's parametric generalisation. Parametric studies are the next stage of this project.

### 1D dry-bed dam-break

Applied the HBPP neural solver to the non-dimensional 1D shallow-water equations for a dry-bed dam-break problem.

**Solver configuration**

- Parameters: `1.13M`
- Learnable basis functions: `50`
- Training iterations: `15,000`
- Domain: `x ∈ [-10, 20] m`, `t ∈ [0, 1.5] s`
- Initial left-state depth: `hL = 4.0 m`
- Gravitational acceleration: `g = 9.81 m/s^2`
- Evaluation grid: `301 × 76`
- Reference: Ritter's exact solution

**Relative L2 errors**

| Quantity | Space-time, t > 0 | At t = 1.50 s |
|---|---:|---:|
| Depth | `5.27 × 10^-3` | `5.48 × 10^-3` |
| Flux | `2.05 × 10^-2` | `1.19 × 10^-2` |
| Wet-region velocity | `1.27 × 10^-1` | `1.95 × 10^-1` |