# Lecture 10 - Binary Exploitation

## Lecture notes

### Important concepts

__RIP__ (Return Instruction pointer)
- Points to the next instructions the CPU will execute.

__RBP__ (Base Pointer)
- Marks the base of the current stack frame (used for accessing function variables)

__RSP__ (Stack Pointer)
- Points to the top of the stack (where the data is pushed/popped).

__please not that on linux stack grows down-wards__


### Different register categories

__Special-purpose registers__
- RIP (Control flow), RSP (Stack management), RBP (stack frame reference).
__General-purpose registers__ 
- Used for arithmetic, data movement,...
__Calling conventions__
- Some registers are used for passing function arguments (RDI, RSI,...)

### OS and Architecture differences
- Same architecture (for example x86_64) will use same registers regardless of OS.
- Different Operating Systems might follow different calling conventions.
- Linux/macOS uses RDI, RSI, RDX, RCX, R8, R9 for arguments.
- Windows uses RCX, RDX, R8, R9 for arguments.
- System call mechanisms might differ for example Linux uses specific registers while Windows has internal APIs.
most of the times the bugs that happen on x86_64 doesnt mean its the same on another operating system but it can happen(low chance).

### IMPORTANT
- Instruction pointer (RIP/EIP) determines where program goes next.
- When writing function address, we change order of the
numbers and split them into parts with \x.
- Example: address 0x0000123456 becomes \x56\x34\x12\x00\x00

### Buffer overflow basics
- As we saw in previous image we apply special compiler flags.
- Important take a way is that we did this to make this attack showcase possible without making it extremely complicated.
- Technique we are about to demonstrate is called ret2win (return to win) which is really common in CTFs

### Ret2Win

- Ret2Win is one of the most well known and simple techniques.
- It overwrites the address that program is supposed to go to next and changes it to another function’s address.
- In CTFs and our example we will do it just to print the flag.
- In real-world attackers can combine this technique with ROP (Return-oriented programming) to gain code execution

## Tools & Commands

| Tool | Command | Purpose |
|---|---|---|
| Objdump | `objdump -d ./program` | Examine the assembly code of a given binary. |
| ROPGadget | `ROPGadget --binary ./program` | Extract all `ret` gadgets from the program (useful for the lab). |
| Pwntools | `from pwn import *` | Python library for writing exploits; handles address conversion, sending payloads, reading output. |
| Checksec | `checksec --file=./program` | Check what protections the binary uses (NX, PIE, canary, RELRO). |
| GDB | `gdb ./program` | GNU Debugger — step through the program and inspect the stack/crashes. |

## Additional research

## Online Resources
