# ARM Simulator with a Two-Level Cache Hierarchy

A Python simulator that decodes and runs ARMv7 machine code (plus a subset of 16-bit Thumb) on top of a configurable memory hierarchy. The hierarchy has split L1 instruction and data caches, a unified L2 and main memory. You choose the cache block sizes and mapping policies on the command line, and the simulator reports misses, write-backs and a cost score so different cache designs can be compared on the same program.

Built as a team project for a computer organization course at Wilfrid Laurier University (2025). Uses only the Python standard library.

## Features

- **Instruction decoder** that turns raw 32-bit ARM words into structured instructions using bit masks and shifts:
  - all 16 data-processing operations (AND, EOR, SUB, RSB, ADD, ADC, SBC, RSC, TST, TEQ, CMP, CMN, ORR, MOV, BIC, MVN)
  - LDR/STR with immediate offsets
  - B/BL with sign-extended 24-bit offsets
- **Thumb decoding** for 16-bit ADD/SUB register and MOV/CMP/ADD/SUB immediate formats, with a separate ARM/Thumb execution state.
- **CPU executor**:
  - 16 registers, with R15 as the program counter and R14 as the link register
  - N and Z condition flags (C and V are stored and read by ADC/SBC/RSC, but not yet updated)
  - one handler per opcode, dispatched by name
  - prints a trace of every register and memory change
- **Configurable cache hierarchy**:
  - 1 KB L1I and 1 KB L1D, each direct-mapped or fully associative with LRU replacement
  - 16 KB direct-mapped unified L2 and 64 KB main memory
  - write-back policy with dirty bits
  - address decomposition into tag, index and offset
- **Cost model** for comparing designs: `0.5 × (L1 misses) + L2 misses + write-backs`.
- **12 unit tests** covering instruction execution, branch offsets (including negative), load/store round trips, cache hits and misses, write-back and LRU replacement.

## Architecture

```
 testprog.bin ──► main.py (fetch loop)
                     │  fetch               decode              execute
                     ├──────► L1I ──┐   decoder.py ──► cpu_simulator.CPU
                     │              ├──► L2 (unified) ──► Main memory (64 KB)
                     └──────► L1D ──┘
                         (LDR/STR)
```

| File | Purpose |
|---|---|
| `decoder.py` | Decodes ARM and Thumb machine code into `DecodedInstruction` objects |
| `cpu_simulator.py` | CPU state, instruction handlers, `MemoryHierarchy`, and CPU unit tests |
| `cache.py` | `Cache` and `CacheLine`: direct-mapped and fully associative, LRU, write-back |
| `main.py` | Command-line entry point: builds the hierarchy, loads a binary, runs it and reports stats |
| `gen_test_bin.py` | Writes `testprog.bin` from a list of hand-assembled instructions |
| `test_cache.py` | Unit tests for cache hits, misses, write-back and LRU |
| `cost_analysis.py` | Compares cost across six L1 configurations on a sequential access pattern |

## Getting started

Requires Python 3.9+ and no other dependencies.

```bash
git clone https://github.com/AhmedANafees/ARM_Simulator_Project.git
cd ARM_Simulator_Project

python gen_test_bin.py        # builds testprog.bin
python main.py --l1i-mapping direct --l1i-block 16 \
               --l1d-mapping fully-assoc --l1d-block 16 \
               --l2-block 32 testprog.bin

python -m unittest cpu_simulator test_cache   # 12 tests
python cost_analysis.py                        # cache configuration comparison
```

**Options**

| Flag | Values |
|---|---|
| `--l1i-mapping`, `--l1d-mapping` | `direct`, `fully-assoc` |
| `--l1i-block`, `--l1d-block` | 4, 8, 16, 32 (bytes) |
| `--l2-block` | 16, 32, 64 (bytes) |

**Sample run.** The test program is MOV, ADD, SUB, AND, ORR, STR, LDR, BL, B:

```
R0 changed: 0 -> 123
R1 changed: 0 -> 128
R2 changed: 0 -> 126
R3 changed: 0 -> 122
R4 changed: 0 -> 250
R6 changed: 0 -> 250        # STR then LDR round trip through the cache
R14 changed: 0 -> 32        # BL saves the return address in the link register

--- Cache Performance ---
L1I Misses:   2
L1D Misses:   1
L2  Misses:   1
Write-Backs:  0
Cost:         2.50
```

**Block size matters.** On the same program, 4-byte L1 blocks with a 16-byte L2 block cost **6.50** (8 L1I misses). 16-byte L1 blocks with a 32-byte L2 block cost **2.50** (2 L1I misses). Larger blocks exploit the spatial locality of sequential instruction fetches.

## My role

I wrote the instruction decoder (`decoder.py`). It defines the `DecodedInstruction` interface between the decoder and the executor, and it decodes ARM data-processing, load/store and branch formats along with Thumb formats 3 and 4.

## Limitations and next steps

- Condition codes are decoded but not yet used to decide whether an instruction executes, and the C/V flags are never updated.
- No barrel shifter (shifted register operands) and no multiply or block-transfer instructions.
- The included test program is short. A longer workload with loops would make the cache comparison more meaningful.
