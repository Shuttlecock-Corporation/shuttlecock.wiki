# Architecture Overview

Shuttlecock sits between applications and hardware.

## High-Level Flow

Application
↓
Shuttlecock Kernel Interface
↓
Shuttlecock IR
↓
Runtime + Scheduler
↓
Backend (CPU / CUDA / ROCm)
↓
Hardware

## Core Responsibilities
- Kernel execution
- Memory planning
- Scheduling decisions
- Backend dispatch
