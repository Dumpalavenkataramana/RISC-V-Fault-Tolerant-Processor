# RISC-V-Fault-Tolerant-Processor
Verilog-based 32-bit RISC-V processor with triple ALU redundancy, fault detection, result voting and automatic fault isolation.
# 32-bit RISC-V Processor with Triple ALU Fault Detection and Isolation

## Project Overview

This project focuses on the design and implementation of a 32-bit RISC-V subset processor with triple ALU redundancy for fault detection and fault tolerance.

The system uses three parallel Arithmetic Logic Units (ALUs) to execute the same instruction simultaneously. Their outputs are compared to identify mismatches and select a reliable result. The design also includes error counters, automatic logical isolation of faulty ALUs and controlled recovery mechanisms.

The main objective is to improve processor reliability by detecting and managing ALU faults.

## Objectives

- Design a 32-bit RISC-V subset processor using Verilog HDL.
- Implement three parallel ALU units.
- Detect ALU faults through output comparison.
- Select matching results using voting logic.
- Maintain individual ALU error counters.
- Automatically isolate repeatedly faulty ALUs.
- Implement retry and recovery mechanisms.
- Verify the design through simulation and physical implementation.

## Supported Instructions

The processor supports the following instructions:

| Instruction | Operation |
|---|---|
| ADDI | Addition with immediate |
| ADD | Addition |
| SUB | Subtraction |
| AND | Bitwise AND |
| OR | Bitwise OR |
| XOR | Bitwise XOR |

## System Architecture

The major functional blocks include:

- Instruction source and frontend
- Instruction decoder
- Register file
- Three parallel ALUs
- Result comparison unit
- Voting and result selection logic
- Fault detection unit
- Error counters
- ALU isolation and recovery control

## Working Principle

1. The processor receives an instruction from the instruction source.
2. The instruction decoder identifies the required operation.
3. The operands are supplied to three parallel ALUs.
4. All three ALUs execute the same operation simultaneously.
5. Their 32-bit outputs are compared.
6. If two ALUs produce matching results, the matching result is accepted.
7. The disagreeing ALU is identified and its error counter is updated.
8. An ALU is logically isolated from voting after three cumulative disagreements.
9. The system supports up to two retries when a valid result is unavailable.
10. If no acceptable result is obtained, the processor enters a fault condition.

## Design and Implementation

The project involves:

- Verilog RTL design
- 32-bit processor architecture
- Triple ALU redundancy
- Fault detection and comparison logic
- Voting-based result selection
- Error counting and fault tracking
- Automatic logical ALU isolation
- Retry and recovery control
- Simulation and waveform verification
- VLSI physical design implementation

## Software and Tools Used

- Verilog HDL
- Icarus Verilog
- VVP
- GTKWave
- OpenROAD Flow Scripts
- Nangate45 technology platform

## Physical Design Results

| Parameter | Reported Result |
|---|---:|
| Standard-cell area | 11,307.7 µm² |
| Estimated power | Approximately 0.667 mW |
| Physical timing target | 20 ns |
| Detailed-router DRC violations | 0 |
|
