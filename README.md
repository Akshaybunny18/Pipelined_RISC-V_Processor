# Pipelined RISC-V Processor

A 5-stage pipelined RISC-V processor implemented in Verilog, developed as part of the Introduction to Processor Architecture (IPA) course — Spring 2026.

## Overview

This project extends a sequential RISC-V processor into a fully pipelined design to improve instruction throughput. The processor implements:

- **5-Stage Pipeline**: IF → ID → EX → MEM → WB
- **Pipeline Registers**: IF/ID, ID/EX, EX/MEM, MEM/WB
- **Data Forwarding Unit**: Resolves EX and MEM hazards by bypassing results to ALU inputs
- **Hazard Detection Unit**: Detects load-use hazards and stalls the pipeline
- **Control Hazard Handling**: Static branch prediction (always NOT TAKEN); flushes pipeline if branch is taken (resolved in ID stage)

## Supported Instructions

`add`, `sub`, `and`, `or`, `addi`, `ld`, `sd`, `beq` (and the full subset from Phase I)

## Project Structure

```
processor_pipelined.v       # Top-level pipelined processor
control.v                   # Control unit
immediate_gen.v             # Immediate value generator
forwarding_unit.v           # Data forwarding unit
hazard_detection_unit.v     # Load-use hazard detection & stall logic
if_id_stage_register_we.v   # IF/ID pipeline register (with write-enable)
id_ex_stage_register.v      # ID/EX pipeline register
ex_mem_stage_register.v     # EX/MEM pipeline register
mem_wb_stage_register.v     # MEM/WB pipeline register
pc.v                        # Program Counter
register.v                  # Register file
instruction_mem.v           # Instruction memory
data_memory.v               # Data memory
mux.v                       # Multiplexers
alu/                        # ALU components (alu.v, alu_control.v, adder.v, ...)
pipe_tb.v                   # Testbench (waveform / GTKWave)
pipe_tb_prints.v            # Testbench (print results to results.txt)
assembler.py                # Assembler: assembly → hex
instructions_exp.txt        # Write your assembly program here
instructions.txt            # Compiled hex (output of assembler)
results.txt                 # Simulation output (generated on run)
wave.vcd                    # VCD waveform dump
wave.gtkw                   # Pre-configured GTKWave save file
```

## How to Run

### Step 1 — Write your assembly program

Edit `instructions_exp.txt` with your RISC-V assembly instructions (see the existing file for examples).

### Step 2 — Assemble to hex

```bash
python assembler.py
```

This compiles `instructions_exp.txt` and writes the machine code into `instructions.txt`, which the instruction memory loads at simulation time.

### Step 3 — Simulate

**Option A: Normal run (no prints)**
```bash
iverilog pipe_tb.v -o a.out
vvp a.out
```
Use this when you want to observe waveforms in GTKWave. A `wave.vcd` file will be generated.

**Option B: Print results**
```bash
iverilog pipe_tb_prints.v -o a.out
vvp a.out > results.txt
```
This writes register and memory values to `results.txt` for easy analysis.

### Step 4 — View waveforms (GTKWave)

After running `pipe_tb.v` and executing `vvp a.out`:

```bash
gtkwave wave.vcd wave.gtkw
```

Key control signals are pre-loaded via `wave.gtkw`. Additional signals can be added through the GTKWave GUI.

## Team

| Roll No | Name |
|------------|------|
| 2024102014 | Chanda Akshay Kumar |
| 2024102012 | Gunda Yaswanth Vardhan |
| 2024102005 | Rithik Reddy Palla |
