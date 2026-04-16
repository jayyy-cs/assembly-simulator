# Assembly Simulator
## Overview
Implemented a simulator for a simplified assembly language that executes instructions using registers and control flow.

## Features
- Supports instructions:
  - MOV, ADD, SUB, IMUL, INC
  - CMP, JMP, JL, JE
  - END
- Simulates 16 CPU registers
- Tracks program state (registers + instruction pointer)
- Uses inheritance and polymorphism for instruction execution

## Example

Input:
MOV eax 5
MOV ebx 10
ADD eax ebx
END

Output:
ebx = 15
