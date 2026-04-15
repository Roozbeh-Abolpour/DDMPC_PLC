# Data-Driven Model Predictive Control (DDMPC) on PLC

This repository presents a **fully data-driven Model Predictive Control (DDMPC)** framework implemented on a **PLC using Siemens Structured Control Language (SCL)**.

The project integrates **online system identification**, **predictive control**, and **real-time optimization** into a unified architecture suitable for **embedded and industrial environments**.

---

## 🔷 Key Contributions

* **Fully data-driven control** (no prior model required)
* **Online system identification** via Recursive Least Squares (RLS)
* **Vectorized regression formulation** using Kronecker lifting
* **Real-time MPC on PLC**
* **Custom Quadratic Programming solver** (ellipsoid-based)
* **Deterministic and memory-safe SCL implementation**
* **Compatible with Siemens TIA Portal & PLCSIM**

---

## 🔷 Architecture Overview

The framework combines three main components:

1. **Linear Regression Model (LinReg)**

   * Constructs regression matrix ( H ) and measurement vector ( z )
   * Eliminates explicit Kronecker products via structured indexing

2. **Recursive Least Squares (RLS)**

   * Estimates system parameters online
   * Updates model at each PLC scan cycle

3. **Model Predictive Control (DDMPC)**

   * Builds prediction model ( Y = Gx + HU )
   * Solves constrained QP in real-time

---

## 🔷 Repository Structure

```
.
├── src/
│   ├── DDMPC.scl
│   ├── LinReg.scl
│   ├── RLS.scl
│   ├── QuadProg.scl
│   ├── Predict.scl
│   ├── MatrixOps/
│   └── Plant.scl
│
├── docs/
│   ├── DDMPC_Methodology.pdf
│   ├── DDMPC_PLC_Implementation.pdf
│
├── figures/
│   ├── main.png
│   ├── blocks.png
│   ├── trace_y.png
│   ├── trace_u.png
│
└── README.md
```

---

## 🔷 Methodology

The system is represented in a **vectorized regression form**:

[
z_k = \Psi_k \theta_k
]

where:

* ( \theta_k ) contains the vectorized system matrices
* ( \Psi_k ) is constructed using **Kronecker lifting**
* ( z_k ) stacks next-state and output measurements

The parameters are updated using **Recursive Least Squares (RLS)**:

[
\hat{\theta}_{k+1} = \hat{\theta}_k + K_k (z_k - \Psi_k \hat{\theta}_k)
]

---

## 🔷 Control Formulation

The predictive model is:

[
Y = Gx + HU
]

The MPC problem is formulated as:

[
\min_U \frac{1}{2} U^T Q U + c^T U
]

subject to:

* input constraints
* output constraints

The optimization is solved using a **custom ellipsoid-based QP solver**, designed for PLC execution.

---

## 🔷 Implementation Details

* Language: **Siemens SCL (TIA Portal)**
* Execution: **PLCSIM (real-time emulation)**
* No dynamic memory allocation
* All matrix operations implemented manually
* Fully deterministic execution

---

## 🔷 Results

### Output Tracking

The system output tracks the reference despite nonlinear plant dynamics.

![Output](figures/trace_y.png)

### Control Signal

The control input remains bounded and smooth.

![Control](figures/trace_u.png)

---

## 🔷 Why This Project Matters

This project demonstrates that:

* **Model-based control is not required** for MPC
* **Online learning + control can run on PLCs**
* Advanced optimization can be deployed in **industrial environments**
* Data-driven control is feasible under **strict memory and timing constraints**

---

## 🔷 Future Extensions

* Robust / stochastic DDMPC
* Distributed DDMPC
* Hardware deployment on real PLC
* Integration with energy systems (EVCS, smart grids)

---

## 🔷 Author

**Roozbeh Abolpour**
Control Systems | Optimization | Embedded Systems

---

## 🔷 License

MIT License (or your preferred license)
