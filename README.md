# FPGA-Accelerated Quantum Circuit Simulator

A high-performance quantum circuit simulator using JAX/optimized NumPy for FPGA-like parallel processing.

## Overview

This project demonstrates FPGA-accelerated quantum computing capabilities with:
- Parallel statevector operations using JAX-powered matrix-vector multiplications
- Optimized quantum gate implementations
- High-performance circuit execution

## Features

- **Parallel Statevector Operations**: JAX-powered matrix-vector multiplications simulating FPGA parallelism
- **Quantum Gates**: Standard quantum gates (H, CNOT, X, Y, Z, etc.)
- **Performance Benchmarks**: Comprehensive comparisons vs CPU-only implementations
- **Example Algorithms**: Grover's search and VQE demos

## Installation

```bash
pip install -r requirements.txt
```

Or install as a package:

```bash
pip install -e .
```

## Quick Start

```python
from simulator.circuit import QuantumCircuit
from simulator.quantum_gates import H, CNOT, X

# Create a 3-qubit circuit
circuit = QuantumCircuit(3)
circuit.apply(H, 0)
circuit.apply(CNOT, 0, 1)
circuit.apply(X, 2)

# Execute and get statevector
state = circuit.execute()
print(state)
```

## Project Structure

```
.
├── simulator/          # Core FPGA simulator
├── benchmarks/        # Performance benchmarks
└── examples/          # Example algorithms (Grover, VQE)
```

## License

MIT License

