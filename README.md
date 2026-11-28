# Single-cycle 32-bit MIPS processor

A single-cycle 32-bit MIPS processor in Verilog: every instruction completes in one clock cycle. Separate instruction and data memories, a 32 × 32-bit register file, and jump support.

## Design overview

- Control unit decodes opcode and function fields into `alu_con`, `pc_src`, `mem_to_reg`, `alu_src`, `reg_dst`, `reg_wr` and `jump`.
- Datapath: PC, instruction memory (256 × 32), register file (32 × 32), ALU, sign extension, data memory (256 × 32) and the result mux.
- `test_value` exposes a memory word at the top level for checking results.
- Parameters: 32-bit datapath, 6-bit opcode/function fields, 256-word memory depth.

## Repository map

| File | Purpose |
| --- | --- |
| `MIPS_TOP.v` | Processor top-level |
| `Control_Unit_MIPS.v` | Control unit |
| `Data_Path_MIPS.v` | Datapath (PC, registers, ALU, muxes) |
| `Instr_Memory_MIPS.v` | Instruction memory (256 × 32) |
| `Data_Memory_MIPS.v` | Data memory (256 × 32) |
| `Register_File_MIPS.v` | Register file (32 × 32) |
| `PC_MIPS.v` | Program counter |
| `Decoder_Unit.v` | Instruction field decoder |
| `Adder_MIPS.v`, `Shift_Left2_MIPS.v`, `Sign_extend.v` | PC adder, shift-left-2, sign extension |
| `MUX_MIPS.v`, `MUX4_1.v` | Datapath muxes |
| `D_FF.v` | D flip-flop |
| `Hazard_Unit.v` | Placeholder file (empty) |
| `Mul_MIPS_TOP.v` | Multicycle top-level (also present in this repository) |
| `MIPS_TOP_tb.v` | Testbench |

## Verification status

RTL and a testbench are included. No fresh simulation results or coverage measurements are supplied by this documentation; processor behaviour should be checked in simulation before reuse.
