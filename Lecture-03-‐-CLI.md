# Lecture 3: Command Line Interface

## Lecture Notes
- The CLI or Command Line Interface lecture focuses on the origins of the system, how it has stayed relevant despite remaining similar to its predecessors of over 50 years ago.
- A system consisting of clever combinations of tools (programs, commands) to solve a variety of problems.
- The importance of understanding how the shell interprets user input and how poor usage and/or syntax can expose the system to attackers.
- Excessive permissions and the principle of least privilege.

## Why use the command line?

- Individual commands piped | together solve problems no single program was designed for, with more combinations solving increasingly complex problems. "Programming but fast".
- A GUI will not show you every single option, it's dependent on the developer to hand them to you, the CLI however leaves everything accessible with scripting included.
- Servers are headless: remote logins with terminals for commands, nothing major has changed compared to GUIs.
- If the GUI doesn't work the CLI is the remaining option.

### Brief history

- 50's: interface non existent, cardboard with holes inserted into the computer returned calculations hours later, no typing.
- 60's to 80's: Terminal, Unix(1969) added the shell and pipe.
- 80's to 90's: GUI origins and the desktop, Windows 95 the first to hide the command prompt.
- 2000's: big comeback for the CLI with internet servers being mainly accessible via a shell and not a GUI.

## CLI Ecosystems

### Unix: one shell language, several shells.

- Bash: the default on most Linux systems.
- Zsh: The same language with more to configure; macOS default.

### Windows

- PowerShell (PS): Administration shell; its pipe carries .NET objects not text.
- CMD: legacy and unmaintained, not deprecated.
- WSL: Bash/Zsh run in a Linux system inside Windows.

## Components of commands

### The program
- An example: `ls` (list files), however it is actually a program that takes in arguments (options, operands) that allows it to perform its function.

#### Option

- `ls -a /home`
- -a = option, /home = operand. These are arguments passed to the ls program.
- the dash (-) signifies the option (flag), it modifies the default behaviour of a program. `ls` lists files, `ls -a` lists hidden files.
- the double dash (--) signifies LONG options `-a` = `--all`
- The program interprets the dash, not the shell! Bash passes the option to the program, and the program determines the meaning. This means similar options can return different behaviours for different programs.

#### Operand

- Arguments are pieces of information supplied to a command.
- Example: `cp file.txt backup.txt`
- 

#### Pipe

- command1 | command2 -> stdout of cmd1 becomes stdin of cmd2!
- example: `ls -l | sort -nk5 | tail -n3`
1. `ls` generates the raw list
2. pipe1 passes list to `sort`
3. `sort` reorders the data
4. pipe2 passes sorted list to `tail`
5. tail discards everything but the 3 final lines.



## Definitions
<!-- one or two liner definitions, if needed provide context!
example:
### Pipes: 
- A mechanism that connects the output of
one program to the input of another.
- Context: CLI functionality
use dash (-) (bullet point) for multiple lines of plain text-->

## Tools & Commands
<!-- provide the tool if needed for context -> command -> purpose
example: 
### QEMU:
`qemu-img convert -O vdi input.qcow2 output.vdi`
- Context (if needed): like which operating system
- Purpose: Converting a qcow2 file ext. (VM image) to .vdi ext.
use dash (-) (bullet point) for multiple lines of plain text-->

## Additional research
<!-- questions posed by the teacher, include the question itself and source where applicable -->

## Online Resources
