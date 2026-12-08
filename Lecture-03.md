# Lecture 3: Command Line Interface

## Lecture Notes
- The CLI or Command Line Interface lecture focuses on the origins of the system, how it has stayed relevant despite remaining similar to its predecessors of over 50 years ago.
- A system consisting of clever combinations of tools (programs, commands) to solve a variety of problems.
- The importance of understanding how the shell interprets user input and how poor usage and/or syntax can expose the system to attackers.
- Excessive permissions and the principle of least privilege.

### Why use the command line?

- Individual commands piped | together solve problems no single program was designed for, with more combinations solving increasingly complex problems. "Programming but fast".
- A GUI will not show you every single option, it's dependent on the developer to hand them to you, the CLI however leaves everything accessible with scripting included.
- Servers are headless: remote logins with terminals for commands, nothing major has changed compared to GUIs.
- If the GUI doesn't work the CLI is the remaining option.

### Brief history

- 50's: interface non existent, cardboard with holes inserted into the computer returned calculations hours later, no typing.
- 60's to 80's: Terminal, Unix(1969) added the shell and pipe.
- 80's to 90's: GUI origins and the desktop, Windows 95 the first to hide the command prompt.
- 2000's: big comeback for the CLI with internet servers being mainly accessible via a shell and not a GUI.

### CLI Ecosystems

**Unix** one shell language, several shells.

- Bash: the default on most Linux systems.
- Zsh: The same language with more to configure; macOS default.

**Windows**

- PowerShell (PS): Administration shell; its pipe carries .NET objects not text.
- CMD: legacy and unmaintained, not deprecated.
- WSL: Bash/Zsh run in a Linux system inside Windows.

## Vulnerabilities in CLI

**Unquoted variable expansion**

Unquoted expansions undergo word splitting and pathname expansion; their contents are not reparsed as shell syntax. Example: `rm $filename`.

The shell expands the variable, that isn't necessarily a single argument but spaces, you could supply a malicious input: `filename ='file.txt; rm -rf /'`

This results in spaces splitting the expansion into multiple args, rm interprets -rf as options and / as an operand.

The fix: rm - "$filename" quoting keeps the value as one arg, prevents a leading dash from being treated as an option.

**Operational security**

**History file leaks**

Shells save command history to disk, example: .bash_history

Danger: typing secrets in flags mysql -pSecret123.

Result: password is stored in plain text.

Fix: use interactive prompts or environment vars.

**Path hijacking**

The `$PATH` variable controls where the shell looks for programs.

Danger: Adding __.__ (current dir) to start of PATH 

Example: Attacker puts a virus named ls in a shared folder. You type ls and the virus runs instead of the real command.

**Permission laziness**:

chmod777 trap: granting rwx permissions to everyone to fix a permission denied problem.

__Principle of least privilege__ -> Always log in as a standard user. Use sudo only when necessary.

## CLI Text Editors

**Nano** Modeless like notepad. With instructions at the bottom, beginner friendly.

**Vim** Standard, modal, extremely fast and installed on 99% of servers.

## Components of commands

**Shebang**

#!/bin/bash __shebang__ (on .sh extension files)
Must be executable (permission: chmod +x file.sh)
To run: `./file.sh`

**The program**

- An example: `ls` (list files), however it is actually a program that takes in arguments (options, operands) that allows it to perform its function.

**Option**

- `ls -a /home`
- -a = option, /home = operand. These are arguments passed to the ls program.
- the dash (-) signifies the option (flag), it modifies the default behaviour of a program. `ls` lists files, `ls -a` lists hidden files.
- Options can take arguments! Example: `head -n 10 file.txt` here -n is taken in by the head program to specify a number of lines, the value 10 is the number of lines and finally the file operated on.

**Operand**

- Arguments are pieces of information supplied to a command.
- Example: `cp file.txt backup.txt`
- Program: cp, arg1: file.txt, arg2: backup.txt
- The program knows: the 1st operand is the source, the 2nd is the destination.

**Pipe**

- command1 | command2 -> stdout of cmd1 becomes stdin of cmd2!
- example: `ls -l | sort -nk5 | tail -n3`
1. `ls` generates the raw list
2. pipe1 passes list to `sort`
3. `sort` reorders the data
4. pipe2 passes sorted list to `tail`
5. tail discards everything but the 3 final lines.

**Quotes**

- Bash for example, uses unquoted spaces to separate words in a cmd.
- Quotes control how the shell interprets input
- Example: `cat my notes.txt` should be `cat "my notes.txt`
- Bash reads this as two separate filenames, the addition of quotes preserves the operand as a single argument.
- The quotes "" are instructions to the *shell* that infers the interpretation of your input.
- __No quotes__ = allow shell expansion and potential word splitting.
- __Double quotes__ = allow variable expansion but preserve resulting value as one arg.
- __Single quotes__ = treat the contents literally `echo '$name' -> prints literally $name.

**Wildcard**

- Asterisk * Wildcard 
- Example: `find . -name *.txt`
- Suppose a directory contains a.txt, b.txt, a subdirectory contains c.txt
- Unquoted: `find . -name *.txt` -> Bash expands wildcard, may return an error.
- Quoted: `find . -name '*.txt'` -> Bash preserves pattern, find interprets the pattern and searches *recursively*.

**Dash in a command**

- the dash (-) signifies the option (flag), it modifies the default behaviour of a program. `ls` lists files, `ls -a` lists hidden files.
- the double dash (--) signifies LONG options `-a` = `--all`
- The program interprets the dash, not the shell! Bash passes the option to the program, and the program determines the meaning. This means similar options can return different behaviours for different programs.
- __This is an important note about CLI vulnerabilities__.
- Many Unix programs interpret a double dash as the end of their options. `ls -l --myfile.txt`.
- Everything after -- is treated as an operand, rather than an option, for programs that support the convention.
- `ls -a` -> interpreted as an option, `ls -- -a` -> interpreted as a filename, quotes would not solve this issue, Bash removes the quotes before it's passed as an argument to ls. In other words, double dash tells the receiving program to stop interpreting options.

**Redirection**

- <, >, >>, 2>, tee

- `cmd > out.txt` writes stdout to the file and truncates it first.
__Careful__: `cmd < out.txt > out.txt` always reads an empty file.
- `cmd >> out.txt` appends instead of overwriting.
- `cmd 2> err.txt` sends stderr to the file
- `find . -name '*.conf' 2>/dev/null` keeps the matches and drops the permission errors.
- `cmd | tee log.txt` writes the file and passes the stream on, so a long run can be watched and saved at the same time.

## Definitions

- CLI (Command Line Interface): A text-based interface for interacting with a computer through commands.
- GUI (Graphical User Interface): An interface for interacting with a computer.
- Terminal: An interface through which a user interacts with a shell or other text-based programs.
- Shell: A command interpreter that processes user input and executes commands.
- Headless server: A server operating without a local graphical interface, typically administered remotely.
- Bash: A Unix shell and scripting language commonly used on Linux.
- Zsh: A Unix shell similar to Bash, offering additional customization and interactive features.
- PowerShell: An administration shell and scripting language whose pipelines carry .NET objects rather than text.
- WSL (Windows Subsystem for Linux): A Windows feature enabling Linux environments to run within Windows.
- REPL (Read-Eval-Print Loop): An interactive environment that evaluates individual expressions and displays their results.
- Command: An instruction to perform an operation, typically consisting of a command name and optional arguments.
- Argument: A piece of information supplied to a command.
- Option (Flag): An argument that modifies the default behaviour of a command.
- Operand: An argument specifying the data or object a command operates on.
- Option terminator (--): A standalone argument indicating the end of options for programs supporting this convention.
- stdin (Standard input): The standard stream through which a program receives input.
- stdout (Standard output): The standard stream through which a program outputs results.
- stderr (Standard error): A separate output stream used primarily for errors and diagnostics.
- Pipe: A mechanism connecting the stdout of one command to the stdin of another.
- Pipeline: A sequence of commands connected through pipes.
- Redirection: Changing the source or destination of a program's input or output streams.
- /dev/null: A special Unix device that discards all data written to it.
- Shell expansion: Transformation of shell expressions into their resulting values before command execution.
- Word splitting: Division of unquoted expansion results into separate words.
- Quoting: Controlling how the shell interprets characters, spaces and expansions.
- Single quotes: Preserve the literal contents of a string, preventing shell expansion.
- Double quotes: Allow certain expansions while preventing word splitting and pathname expansion of their results.
- Wildcard: A special character used to match variable portions of a pattern.
- Globbing (Pathname expansion): Expansion of wildcard patterns into matching file or directory paths.
- Regular expression (Regex): A pattern describing a set of strings for text matching and manipulation.
- Capture group: A portion of a regular expression whose matched text can be referenced separately.
- Delimiter: A character or sequence of characters separating fields or values.
- JSON (JavaScript Object Notation): A text-based format for storing and exchanging structured data.
- Cryptographic hash: A fixed-length digest computed from input data, useful for verifying integrity.

- Script: A file containing instructions intended to be executed by an interpreter.
- Shebang: A sequence beginning with `#!` specifying a script's interpreter.
- Exit status: A numeric value indicating the outcome of a command, conventionally 0 for success.
- Command substitution: Executing a command and substituting its output into another expression.
- Environment variable: A named value available to a process through its execution environment.
- PATH: An environment variable specifying directories searched when locating executable commands.
- Modal editor: A text editor whose input behaviour depends on its current operating mode.
- Modeless editor: A text editor that does not require switching between distinct editing and command modes.

- Root: The privileged superuser account on Unix-like systems.
- Principle of least privilege: Granting users and processes only the permissions necessary for their intended tasks.
- Unquoted variable expansion: Expansion of a variable without quotes, potentially causing unintended word splitting and pathname expansion in Bash.
- Option injection: Exploiting supplied input that a program interprets as unintended command options.
- Wildcard injection: Exploiting wildcard expansion through filenames that are interpreted as command options.
- Path hijacking: Exploiting executable search paths to cause an unintended program to execute instead of the intended one.
- History file leak: Exposure of sensitive information through commands recorded in shell history.
- Unsafe remote script execution: Executing remotely obtained code without first verifying its contents or integrity.
- Excessive permissions: Granting permissions beyond what is necessary, increasing the potential for unauthorized actions.
- Obfuscation: Altering the representation of code or data to make its contents or purpose harder to recognize.
- Base64: A reversible encoding scheme representing binary data as text; it is not encryption.

## Tools & Commands

### Linux

Context: Bash/Zsh (Linux, macOS, WSL) unless otherwise specified.

**Navigation and file manipulation**

| Command | Description |
|---------|-------------|
| `pwd` | Print current working directory. |
| `ls` | List directory contents. |
| `ls -a` | Include hidden files. |
| `ls -l` | Detailed directory listing. |
| `cd directory` | Change directory. |
| `touch file.txt` | Create a file or update its timestamps. |
| `cp source destination` | Copy a file. |
| `mv source destination` | Move or rename a file. |
| `rm file.txt` | Delete a file. |
| `rm -rf directory` | Force recursive deletion. |
| `man command` | Display command manual. |
| `history` | Display command history. |
| `Ctrl+R` | Reverse search through command history. |

**Reading and searching**

| Command | Description |
|---------|-------------|
| `cat file.txt` | Output file contents. |
| `less file.txt` | View file contents interactively. |
| `head -n 10 file.txt` | Output first 10 lines. |
| `tail -n 10 file.txt` | Output last 10 lines. |
| `tail -f log.txt` | Follow a file as new lines are written. |
| `command \| tee log.txt` | Write output to a file while passing it through stdout. |

**Scripting and miscellaneous**

| Command | Description |
|---------|-------------|
| `chmod +x file.sh` | Make a script executable. |
| `./file.sh` | Execute a script in the current directory. |
| `sudo command` | Execute a command with elevated privileges (normally root). |
| `echo "text"` | Output text followed by a newline. |
| `echo -n "text"` | Output text without a trailing newline. |
| `echo $?` | Print exit status of the previous command. |
| `nano file.txt` | Open file in Nano (modeless text editor). |
| `vim file.txt` | Open file in Vim (modal text editor). |

**find**

Recursively search a directory tree.

| Command | Description |
|---------|-------------|
| `find . -name 'file.txt'` | Search by filename. |
| `find . -name '*.tmp' -type f` | Find regular files with the .tmp extension. |
| `find . -maxdepth 2 -name '*.log'` | Limit search depth. |
| `find . -name '*.tmp' -exec rm {} \;` | Execute a command on each matching file. |

| Option | Meaning |
|--------|---------|
| `-type f` | Regular files. |
| `-type d` | Directories. |
| `-maxdepth N` | Maximum traversal depth. |
| `-exec` | Execute a command on matching results. |
| `{}` | Placeholder for the matching path. |
| `\;` | Terminate the command supplied to -exec. |

Run find without -exec first and inspect the results before executing destructive commands.

**grep**

Search for lines matching a pattern. Uses basic regular expressions by default.

| Command | Description |
|---------|-------------|
| `grep 'pattern' file.txt` | Find matching lines. |
| `grep -R 'pattern' .` | Search recursively through a directory. |
| `grep -E 'pattern' file.txt` | Use extended regular expressions. |
| `grep -q 'pattern' file.txt` | Suppress output, return result through exit status. |

**tr**

Translate or delete individual characters. Operates on individual characters, not words.

| Command | Description |
|---------|-------------|
| `tr 'old' 'new'` | Translate characters between sets. |
| `echo "hi" \| tr 'a-z' 'A-Z'` | Convert lowercase to uppercase. |

**sed**

Transform text using pattern matching and substitution.

| Command | Description |
|---------|-------------|
| `sed 's/find/replace/g' file.txt` | Replace all matches on each line. |
| `sed -E 's/find/replace/g' file.txt` | Use extended regular expressions. |
| `sed 's,find,replace,g' file.txt` | Alternative delimiter, useful when patterns contain slashes. |
| `sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3.\2.\1/' dates.txt` | Convert YYYY-MM-DD to DD.MM.YYYY. |

Parentheses capture groups; `\1`, `\2`, etc. reference them.

**cut and awk**

Tools for extracting fields from text. awk uses extended regular expressions.

| Command | Description |
|---------|-------------|
| `cut -d ',' -f1 data.csv` | Extract first comma-separated field. |
| `awk '{print $2}' file.txt` | Extract second whitespace-separated field. |
| `ps aux \| awk '{print $2}'` | Extract PID column from process listing. |

Use cut for consistent delimiters and awk for irregular whitespace or more advanced processing.

**sort**

Sort lines of text.

| Command | Description |
|---------|-------------|
| `sort file.txt` | Sort lines lexicographically. |
| `sort -n file.txt` | Sort numerically. |
| `sort -nk5` | Sort numerically by the fifth field. |
| `sort -t, -k2 -n data.csv` | Sort numerically by the second comma-separated field. |

| Option | Meaning |
|--------|---------|
| `-n` | Numeric sorting. |
| `-k` | Sorting field. |
| `-t` | Field separator. |

**uniq**

Identify or remove adjacent duplicate lines.

| Command | Description |
|---------|-------------|
| `uniq file.txt` | Collapse adjacent duplicates. |
| `sort list.txt \| uniq -d` | Display repeated lines. |

Only compares adjacent lines, so sort the input first when identifying duplicates throughout a file.

**comm**

Compare two sorted files. Options -1, -2 and -3 suppress their respective columns.

| Command | Description |
|---------|-------------|
| `comm a.txt b.txt` | Output three columns: lines unique to a.txt, lines unique to b.txt, lines shared by both files. |
| `comm -23 a.txt b.txt` | Output only lines unique to a.txt. |

**jq**

Query and manipulate JSON data.

| Command | Description |
|---------|-------------|
| `jq . example.json` | Validate and format JSON. |
| `jq '.items[] \| {id, name}' example.json` | Extract selected fields from each element. |
| `jq -r '.items[].name' example.json` | Output names as raw strings. |
| `jq '.items[] \| select(.status == "failed")' example.json` | Return elements matching a condition. |

| Syntax | Meaning |
|--------|---------|
| `.` | Current JSON value. |
| `.items` | Access items field. |
| `.items[]` | Iterate through array elements. |
| `{id, name}` | Construct an object containing selected fields. |
| `select(condition)` | Filter elements. |
| `-r` | Output strings without JSON quotation marks. |

**sha256sum**

Compute a SHA-256 hash of input data. Hashes depend on exact input bytes, including newlines.

| Command | Description |
|---------|-------------|
| `sha256sum file.txt` | Hash file contents. |
| `echo "hello" \| sha256sum` | Hash string including trailing newline. |
| `echo -n "hello" \| sha256sum` | Hash string without trailing newline. |
| `cat file.txt \| sha256sum` | Hash file contents through stdin. |

### PowerShell

Context: Windows administration and scripting.

**Navigation**

| Command | Description |
|---------|-------------|
| `Get-Alias ls` | Identify the cmdlet behind an alias. |
| `Get-ChildItem` | List directory contents. |
| `ls -Force` | Include hidden items. |

**Text and object processing**

| Command | Description |
|---------|-------------|
| `"hello".ToUpper()` | Convert to uppercase. |
| `" hi ".Trim()` | Remove surrounding whitespace. |
| `"cat" -replace 'c','b'` | Replace matching text. |
| `Select-Object Name, Id` | Select object properties. |
| `ls \| Where-Object Extension -eq ".txt"` | Filter by file extension. |
| `ForEach-Object` | Process individual objects from the pipeline. |

**Structured data**

| Command | Description |
|---------|-------------|
| `(Import-Csv f.csv).Email` | Extract Email property from CSV data. |
| `ConvertFrom-Json` | Convert JSON to PowerShell objects. |
| `ConvertTo-Json` | Convert PowerShell objects to JSON. |

**Scripting**

| Command | Description |
|---------|-------------|
| `.\file.ps1` | Execute a PowerShell script. |

### Linux

Context: Bash/Zsh (Linux, macOS, WSL) unless otherwise specified.

**Navigation and file manipulation**
- `pwd` - Print current working directory.
- `ls` - List directory contents.
- `ls -a` - Include hidden files.
- `ls -l` - Detailed directory listing.
- `cd directory` - Change directory.
- `touch file.txt` - Create a file or update its timestamps.
- `cp source destination` - Copy a file.
- `mv source destination` - Move or rename a file.
- `rm file.txt` - Delete a file.
- `rm -rf directory` - Force recursive deletion.
- `man command` - Display command manual.
- `history` - Display command history.
- `Ctrl+R` - Reverse search through command history.

**Reading and searching**
- `cat file.txt` - Output file contents.
- `less file.txt` - View file contents interactively.
- `head -n 10 file.txt` - Output first 10 lines.
- `tail -n 10 file.txt` - Output last 10 lines.
- `tail -f log.txt` - Follow a file as new lines are written.
- `command | tee log.txt` - Write output to a file while passing it through stdout.

**Scripting and miscellaneous**
- `chmod +x file.sh` - Make a script executable.
- `./file.sh` - Execute a script in the current directory.
- `sudo command` - Execute a command with elevated privileges (normally root).
- `echo "text"` - Output text followed by a newline.
- `echo -n "text"` - Output text without a trailing newline.
- `echo $?`- Print exit status of the previous command.
- `nano file.txt` - Open file in Nano (modeless text editor).
- `vim file.txt` - Open file in Vim (modal text editor).

**find**
Recursively search a directory tree.

- `find . -name 'file.txt'` - Search by filename.
- `find . -name '*.tmp' -type f` - Find regular files with the .tmp extension.
- `find . -maxdepth 2 -name '*.log'` - Limit search depth.
- `find . -name '*.tmp' -exec rm {} \;` - Execute a command on each matching file.

Options and syntax:
- `-type f` — Regular files.
- `-type d` - Directories.
- `-maxdepth N` - Maximum traversal depth.
- `-exec` - Execute a command on matching results.
- `{}` - Placeholder for the matching path.
- `\;` - Terminate the command supplied to -exec.

Run find without -exec first and inspect the results
before executing destructive commands.

**grep**
Search for lines matching a pattern.

- `grep 'pattern' file.txt` — Find matching lines.
- `grep -R 'pattern' .` - Search recursively through a directory.
- `grep -E 'pattern' file.txt` - Use extended regular expressions.
- `grep -q 'pattern' file.txt` - Suppress output, return result through exit status.

Uses basic regular expressions by default.

**tr**
Translate or delete individual characters.

- `tr 'old' 'new'` - Translate characters between sets.
- `echo "hi" | tr 'a-z' 'A-Z'` - Convert lowercase to uppercase.

Operates on individual characters, not words.

**sed**
Transform text using pattern matching and substitution.

- `sed 's/find/replace/g' file.txt` - Replace all matches on each line.
- `sed -E 's/find/replace/g' file.txt` - Use extended regular expressions.
- `sed 's,find,replace,g' file.txt` - Alternative delimiter, useful when patterns contain slashes.

Capture group example:

`sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3.\2.\1/' dates.txt`

Converts YYYY-MM-DD to DD.MM.YYYY.

Parentheses capture groups; `\1`, `\2`, etc. reference them.

**cut and awk**
Tools for extracting fields from text.

- `cut -d ',' -f1 data.csv` - Extract first comma-separated field.
- `awk '{print $2}' file.txt` - Extract second whitespace-separated field.
- `ps aux | awk '{print $2}'` - Extract PID column from process listing.

Use cut for consistent delimiters and awk for irregular
whitespace or more advanced processing.

awk uses extended regular expressions.

**sort**
Sort lines of text.

- `sort file.txt` - Sort lines lexicographically.
- `sort -n file.txt` - Sort numerically.
- `sort -nk5` - Sort numerically by the fifth field.
- `sort -t, -k2 -n data.csv` - Sort numerically by the second comma-separated field.

Options:
- `-n` - Numeric sorting.
- `-k` - Sorting field.
- `-t` - Field separator.

**uniq**
Identify or remove adjacent duplicate lines.

- `uniq file.txt` - Collapse adjacent duplicates.
- `sort list.txt | uniq -d` - Display repeated lines.

Only compares adjacent lines, so sort the input first
when identifying duplicates throughout a file.

**comm**
Compare two sorted files.

- `comm a.txt b.txt` - Output three columns:
  - Lines unique to a.txt.
  - Lines unique to b.txt.
  - Lines shared by both files.
- `comm -23 a.txt b.txt` - Output only lines unique to a.txt.

Options -1, -2 and -3 suppress their respective columns.

**jq** Query and manipulate JSON data.

- `jq . example.json` - Validate and format JSON.
- `jq '.items[] | {id, name}' example.json` - Extract selected fields from each element.
- `jq -r '.items[].name' example.json` - Output names as raw strings.
- `jq '.items[] | select(.status == "failed")' example.json` - Return elements matching a condition.

Syntax:
- `.` — Current JSON value.
- `.items` - Access items field.
- `.items[]` - Iterate through array elements.
- `{id, name}` - Construct an object containing selected fields.
- `select(condition)` — Filter elements.
- `-r` — Output strings without JSON quotation marks.

**sha256sum** Compute a SHA-256 hash of input data.

- `sha256sum file.txt` - Hash file contents.
- `echo "hello" | sha256sum` - Hash string including trailing newline.
- `echo -n "hello" | sha256sum` - Hash string without trailing newline.
- `cat file.txt | sha256sum` - Hash file contents through stdin.

Hashes depend on exact input bytes, including newlines.

### PowerShell
Context: Windows administration and scripting.

**Navigation**
- `Get-Alias ls` - Identify the cmdlet behind an alias.
- `Get-ChildItem` - List directory contents.
- `ls -Force` - Include hidden items.

**Text and object processing**
- `"hello".ToUpper()` - Convert to uppercase.
- `" hi ".Trim()` - Remove surrounding whitespace.
- `"cat" -replace 'c','b'` - Replace matching text.
- `Select-Object Name, Id` - Select object properties.
- `ls | Where-Object Extension -eq ".txt"` - Filter by file extension.
- `ForEach-Object` - Process individual objects from the pipeline.

**Structured data**
- `(Import-Csv f.csv).Email` - Extract Email property from CSV data.
- `ConvertFrom-Json` - Convert JSON to PowerShell objects.
- `ConvertTo-Json` - Convert PowerShell objects to JSON.

**Scripting**
- `.\file.ps1` - Execute a PowerShell script.

## Additional research
<!-- questions posed by the teacher, include the question itself and source where applicable -->

**How can you prevent wildcard injection attacks?**
Wildcard injection can happen when filenames are interpreted as command options. Using `--` tells the program to stop interpreting arguments as options and treat the remaining arguments as filenames.

## Online Resources
