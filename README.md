
# Computational Physics Lab: Numerical Methods for ODEs and the Schrödinger Equation

This repository contains two Jupyter notebooks introducing numerical methods in computational physics, progressing from ordinary differential equations (ODEs) to the time-dependent Schrödinger equation.

---

## 📘 Notebooks Overview

### 1. `Lab_Part1.ipynb`

**Topic:** Numerical solution of ordinary differential equations

This notebook introduces the fundamental techniques for solving initial-value problems:

#### Contents
- First-order (Euler) method
- Runge–Kutta methods:
  - RK2 (midpoint)
  - RK4 (classical)
- SciPy solver: `scipy.integrate.solve_ivp`

#### Examples
1. Exponential growth/decay: \( y' = ky \)
2. Classical harmonic oscillator
3. Physical oscillator vs harmonic oscillator:

---

### 2. `Lab_Part2.ipynb`

**Topic:** Numerical solution of the 1D time-dependent Schrödinger equation

This notebook extends ODE methods to partial differential equations using the **method of lines**.

#### Contents
- Spatial discretisation using finite differences
- Conversion of Schrödinger PDE → system of coupled ODEs
- Construction of Hamiltonian matrix
- Time evolution using `solve_ivp`

#### Examples

##### 1. Quantum Tunnelling
##### 2. Harmonic Potential

---

## ⚙️ Requirements

Install the following Python packages:

```bash
pip install numpy scipy matplotlib
