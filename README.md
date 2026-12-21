<p align="center">
  <img src="docs/banner.svg" alt="Operating system simulator in C" width="100%" />
</p>

**English** | [Español](README.es.md)

# Operating System Simulator

A simulation in C of the core of an operating system: how processes are created, scheduled, run, blocked and terminated, how memory is allocated and how work is distributed across several computers. It runs in the Linux terminal and shows the state of the system live, cycle by cycle.

## What it simulates

**Processes and scheduling**
- 250 processes, each with its **process control block (PCB)** of 25 fields: arrival, waiting, response and turnaround times, bursts, context switches, page faults, and more.
- States **ready → running → I/O wait → terminated**, with a ready queue and I/O queues.
- Two algorithms that can be swapped at runtime: **FCFS** and **Round Robin**, with automatic *quantum* adjustment.
- **Preemptive** processes and **privileged** processes that move to the front of the queue.
- Detection of **aging** (the 5 most starved processes) and of those that waste the most CPU.

**Input/output and blocking**
- Four devices with different speeds (disk, screen, keyboard, printer). Processes block when they request I/O and return to the ready queue when it finishes.

**Memory**
- Allocation with the **Buddy system** over 8 MB, measuring internal waste.
- **Paging** with **NRU** replacement (reference and modified bits) and a **SWAP** area.

**Concurrency and distributed processing**
- Threads with `pthread` and mutual exclusion for shared state.
- **Master–slave model with PVM**: the master distributes processes among slaves on other machines of the network, which compute statistics and the Round Robin simulation in parallel.

**Logging**
- Saves the PCBs and the 20 global system variables in `bcps.log` and `variables.log`.

## Controls

| Key | Action |
|---|---|
| `X` | Switch between FCFS and Round Robin (asks for the *quantum*) |
| `A` | See the most starved processes and privilege one |
| `Q` | Quit |

## How to build and run

Requires Linux, `gcc` and [PVM 3](https://www.netlib.org/pvm3/) installed (adjust the `-I` and `-L` paths to your installation).

```bash
cd proyecto_cpu_2

# Slave (copied to ~/pvm3/bin/LINUX64 on every machine of the cluster)
gcc slave.c -o slave -lpvm3 -I$HOME/pvm3/include -L$HOME/pvm3/lib/LINUX64
cp -f slave ~/pvm3/bin/LINUX64/

# Simulator
gcc modelo.c controlador.c vista.c master.c main.c -o simulador -lpthread -lpvm3 \
    -I$HOME/pvm3/include -L$HOME/pvm3/lib/LINUX64
./simulador
```

## Structure

The code follows a model–view–controller scheme:

| File | Responsibility |
|---|---|
| `modelo.c/.h` | Processes, PCBs, queues, Buddy memory, paging and SWAP |
| `controlador.c/.h` | Scheduling (FCFS, RR), I/O, keyboard and logging |
| `vista.c/.h` | Terminal output |
| `master.c/.h`, `slave.c/.h` | Work distribution with PVM |
| `main.c` | Main simulation loop |

## Context

An academic project for the Operating Systems course, developed as a team during my Systems Engineering studies (diploma already completed).

**Team**
- [Denilson Quesada Chaves](https://github.com/DenilsonCR)
- [Andrés](https://github.com/baltodanoandres18-create)
- [Junior Rivas](https://github.com/juniorrivas08)
