# Logical GPU Model

A Logical GPU is an abstraction representing one or more physical GPUs.

## Key Properties
- Unified execution model
- Automatic workload partitioning
- Dynamic load balancing
- Hidden hardware topology

## Why This Matters
Developers focus on computation intent, not device orchestration.

The runtime handles:
- How many GPUs are used
- How work is distributed
- How memory is managed
