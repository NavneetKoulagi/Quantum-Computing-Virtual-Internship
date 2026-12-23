# First Quantum Circuit: 3-Qubit GHZ State

A beginner project in Qiskit that prepares, measures and checks the GHZ state

$$|\text{GHZ}\rangle = \frac{|000\rangle + |111\rangle}{\sqrt{2}}$$

## What you will learn

- Creating a circuit with qubits and classical bits
- Putting a qubit into superposition with a Hadamard (H) gate
- Entangling qubits with CNOT (CX) gates
- Drawing a circuit, measuring it and reading the counts
- Why a 50/50 histogram alone does not show entanglement

## Circuit

```
     ┌───┐          ░ ┌─┐
q_0: ┤ H ├──■────■──░─┤M├──────
     └───┘┌─┴─┐  │  ░ └╥┘┌─┐
q_1: ─────┤ X ├──┼──░──╫─┤M├───
          └───┘┌─┴─┐░  ║ └╥┘┌─┐
q_2: ──────────┤ X ├░──╫──╫─┤M├
               └───┘░  ║  ║ └╥┘
c: 3/══════════════════╩══╩══╩═
                       0  1  2
```

## Getting started

Requires Python 3.10 or newer.

```bash
pip install qiskit matplotlib pylatexenc jupyter
jupyter notebook ghz_first_circuit.ipynb
```

Qiskit Aer is not needed. The notebook uses the built-in `StatevectorSampler`.

## Results

With 1,024 shots and `seed=42`:

| Outcome | Counts |
|---------|--------|
| `000`   | 515    |
| `111`   | 509    |

Exact counts may differ between Qiskit versions.

Qiskit writes bit strings as `q2 q1 q0`, so qubit 0 is the rightmost character.

## Entanglement check

Randomly preparing `000` or `111` gives the same histogram as above. To tell the two apart, apply H to all three qubits before measuring:

| Source | Outcomes seen |
|--------|---------------|
| GHZ state | Only even numbers of 1s: `000`, `011`, `101`, `110` |
| Random `000` / `111` mixture | All eight bit strings |

This compares the GHZ state with that one classical alternative. It is not a full entanglement test.

## Reference

Based on [01_circuit_basics.ipynb](https://github.com/Qiskit/qiskit-tutorials/blob/master/tutorials/circuits/01_circuit_basics.ipynb) from Qiskit Tutorials. That repository is archived, so this project uses the current API.
