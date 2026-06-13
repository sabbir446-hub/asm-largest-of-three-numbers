# 8086 Assembly Find Maximum of Three Numbers

A basic 8086 Assembly Language program written in MASM/TASM syntax that demonstrates conditional logic, unsigned data comparison using the `CMP` instruction, and conditional jumping via `JNC` (Jump if Not Carry) to determine the largest value.

## 🚀 Project Overview

This program captures three separate characters or single-digit numbers from the user. It sequentially compares them using CPU flags to track down the absolute largest (maximum) value and prints it onto the console screen.

## 🛠️ How It Works & Logic

The program uses a sequential comparison and updating strategy using three registers: `BL` (1st input), `CL` (2nd input), and `DL` (3rd input). Here is the logical breakdown:

1. **Data Collection:** It takes three sequential inputs from the user.
   * Input 1 $\rightarrow$ Stored in `BL`
   * Input 2 $\rightarrow$ Stored in `CL`
   * Input 3 $\rightarrow$ Stored in `DL` (initially read into `AL` and moved)
2. **First Comparison (`CMP BL, CL`):**
   * The program executes `CMP BL, CL` which performs an internal subtraction ($BL - CL$).
   * **`JNC SKIP` (Jump if Not Carry):** In unsigned arithmetic, a carry flag ($CF = 0$) is NOT set if the first number is greater than or equal to the second number ($BL \ge CL$). If true, it means `BL` is already larger, so it jumps to `SKIP`.
   * If a carry *does* occur ($BL < CL$), it means `CL` is larger. The jump is ignored, and `MOV BL, CL` updates `BL` with the larger value.
3. **Second Comparison (`CMP BL, DL`):**
   * At the `SKIP` label, the current maximum (`BL`) is compared with the third input (`DL`).
   * **`JNC PRINT`:** If `BL` is greater than or equal to `DL` ($BL \ge DL$), it jumps straight to the printing phase.
   * If `DL` is larger ($BL < DL$), it overrides `BL` one last time: `MOV BL, DL`.
4. **Output & Exit:** By the time the execution hits the `PRINT` block, `BL` is guaranteed to contain the absolute maximum of all three inputs. The program outputs `BL` via `AH = 2` and terminates gracefully (`AH = 4CH`).
