# Quantum Circuits Laboratory — M.Sc. in Quantum Computing (UAM)

Jupyter notebooks developed for the **Laboratorio de Circuitos Cuánticos (LCC)** course in the **M.Sc. in Quantum Computing** at **Universidad Autónoma de Madrid (UAM)**.

**Authors:** David González Molero & Javier Campos

---

## Repository Structure

### 1. [`lab1-gates-and-circuits/`](./lab1-gates-and-circuits)
Foundational quantum circuit construction and gate-level verification in Qiskit:
- `Lab1_Quantum_Circuits.ipynb` — Single- and multi-qubit gates (`X`, `Y`, `Z`, controlled operations), statevector & unitary operator analysis, gate conjugation identities, and transpilation.

### 2. [`lab2-oracle-algorithms-and-qpe/`](./lab2-oracle-algorithms-and-qpe)
Core query algorithms and phase estimation implemented and simulated in Qiskit & Qiskit Aer:
- `Lab2_Bloque1.ipynb` & `Lab2_Bloque2_Statevectors_Bloch.ipynb` — Circuit synthesis, statevectors, and Bloch multivector visualizations
- `Lab2_Bloque3_Deutsch_DJ_BV.ipynb` — **Deutsch**, **Deutsch–Jozsa**, and **Bernstein–Vazirani** algorithms with phase kickback
- `Lab2_Bloque4.ipynb` & `Lab2_Bloque5_QPE.ipynb` — **Quantum Phase Estimation (QPE)** for exact and non-exact eigenphases using QFT

### 3. [`lab3-qft-shor-and-ibm-hardware/`](./lab3-qft-shor-and-ibm-hardware)
Quantum Fourier Transform applications, Shor's algorithm building blocks, PennyLane, and real IBM Quantum hardware execution:
- `Lab3_Bloque1_QFT.ipynb` — Definition and state/Bloch analysis of the **Quantum Fourier Transform (QFT)**
- `Lab3_Bloque2_QFT_Multiplication.ipynb` — QFT-based quantum multiplier circuit
- `Lab3_Bloque3_QFT_Arithmetic.ipynb` — Arithmetic function evaluation (addition and subtraction) in the Fourier basis
- `Lab3_Bloque4_Shor_QPE_QFT.ipynb` — Role of QPE and inverse QFT in **Shor's algorithm**
- `Lab3_Bloque5_PennyLane.ipynb` — Quantum circuit implementations using **PennyLane**
- `Lab3_Bloque6_IBM_Hardware_GHZ.ipynb` — Execution of **GHZ states on real IBM Quantum processors** (`QiskitRuntimeService`, `SamplerV2`) and noisy backend simulations (`FakeProviderForBackendV2`)

---

## Tech Stack

- **Frameworks:** Qiskit, Qiskit Aer, Qiskit IBM Runtime, PennyLane
- **Scientific Python:** NumPy, Matplotlib, Jupyter Notebook
