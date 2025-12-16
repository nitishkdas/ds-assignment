# Matrix Multiplication - Distributed Systems Demo

Demonstrates distributed systems concepts using parallel matrix multiplication with Python's multiprocessing module. Shows how work is distributed across multiple processes using the master-worker pattern.

## What is this?

A distributed systems demonstration that:
- Decomposes matrix multiplication into independent tasks
- Distributes work across multiple processes (master-worker pattern)
- Compares sequential vs distributed execution

## Functions

- `generate_matrices(n, seed=42)` - Creates two random n×n matrices
- `multiply_sequential(A, B)` - Sequential matrix multiplication
- `multiply_parallel(A, B, num_processes)` - Distributed matrix multiplication
- `run_benchmark(n, num_processes)` - Runs performance comparison

## Distributed Processing Logic

Uses **row-wise decomposition** with master-worker pattern:

1. **Master splits** matrix A by rows into chunks
2. **Master distributes** A chunks + full B to workers
3. **Workers compute** independently: `A_chunk × B`
4. **Master collects** and combines results


## Usage

```bash
python3 matrix.py
```

Runs benchmarks for matrix sizes: 500×500, 1000×1000

## Example Output

![Output](output.png)

## Requirements

- Python 3.x (standard library only)
