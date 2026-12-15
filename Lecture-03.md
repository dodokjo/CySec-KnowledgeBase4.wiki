# Lecture 3: Command Line Interface

## Lecture Notes
- The CLI or Command Line Interface lecture focuses on the origins of the system, how it has stayed relevant despite remaining similar to its predecessors of over 50 years ago.
- A system consisting of clever combinations of tools (programs, commands) to solve a variety of problems.
- The importance of understanding how the shell interprets user input and how poor usage and/or syntax can expose the system to attackers.
- Excessive permissions and the principle of least privilege.

**Why use the command line?**

- Individual commands piped | together solve problems no single program was designed for, with more combinations solving increasingly complex problems. "Programming but fast".
- A GUI will not show you every single option, it's dependent on the developer to hand them to you, the CLI however leaves everything accessible with scripting included.
- Servers are headless: remote logins with terminals for commands, nothing major has changed compared to GUIs.
- If the GUI doesn't work the CLI is the remaining option.

**Brief history**

- 50's: interface non existent, cardboard with holes inserted into the computer returned calculations hours later, no typing.
- 60's to 80's: Terminal, Unix(1969) added the shell and pipe.
- 80's to 90's: GUI origins and the desktop, Windows 95 the first to hide the command prompt.
- 2000's: big comeback for the CLI with internet servers being mainly accessible via a shell and not a GUI.

**CLI Ecosystems**

**Unix** one shell language, several shells.

- Bash: the default on most Linux systems.
- Zsh: The same language with more to configure; macOS default.

**Windows**

- PowerShell (PS): Administration shell; its pipe carries .NET objects not text.
- CMD: legacy and unmaintained, not deprecated.
- WSL: Bash/Zsh run in a Linux system inside Windows.

### Vulnerabilities in CLI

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

### CLI Text Editors

**Nano** Modeless like notepad. With instructions at the bottom, beginner friendly.

**Vim** Standard, modal, extremely fast and installed on 99% of servers.

### Components of commands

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

### Terminology Glossary
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-03--command-line-interface)

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| CLI (Command Line Interface) | A text-based interface for interacting with a computer through commands. | Managing files and running programs through a terminal. | GUI, Shell, Terminal | Lecture 03 slides |
| Shell | A command interpreter that processes user input and executes commands. | Using Bash to navigate directories and process files. | CLI, Bash, Zsh | [The Linux Command Line](https://linuxcommand.org/tlcl.php) |
| Terminal | An interface through which users interact with a shell or other text-based programs. | Opening a terminal to execute Linux commands. | CLI, Shell | Lecture 03 slides |
| Unix Philosophy | A design philosophy based on creating small, specialised programs that work together. | Combining several utilities to analyse text files. | Pipe, Pipeline, Automation | Lecture 03 slides; Lab 3 |
| Bash and Zsh | Unix shells used to execute commands and write scripts. | Bash is commonly used on Linux, while Zsh is the default on modern macOS. | Shell, Script, CLI | Lecture 03 slides |
| PowerShell | A command-line shell and scripting language whose native pipelines carry .NET objects rather than plain text. | Filtering files according to their properties. | Object Stream, Cmdlet, Windows | Lecture 03 slides |
| WSL (Windows Subsystem for Linux) | A Windows feature that enables Linux environments to run within Windows. | Using Linux command-line utilities on a Windows computer. | Linux, Bash, Windows | Lecture 03 slides; Lab 3 |
| Command and Arguments | A command specifies an operation, while arguments provide options, operands or other values. | In `ls -a /home`, `ls` is the command, `-a` is an option and `/home` is an operand. | Option, Operand, Shell | [explainshell](https://explainshell.com/) |
| Option Terminator (--) | A standalone argument indicating the end of options for programs supporting this convention. | Ensuring a filename beginning with a dash is treated as an operand. | Option Injection, Operand, Quoting | Lecture 03 slides |
| Standard Streams | Standard input (stdin), standard output (stdout) and standard error (stderr) are channels used by programs to receive input and produce results or errors. | Reading text, displaying results and reporting errors separately. | Pipe, Redirection | [The Linux Command Line](https://linuxcommand.org/tlcl.php) |
| Pipe and Pipeline | A pipe connects the output of one command to the input of another. A pipeline connects multiple commands. | Filtering, sorting and counting entries in a log file. | stdin, stdout, Unix Philosophy | Lecture 03 slides; Lab 3 |
| Redirection | Changing the source or destination of a program's input or output streams. | Saving command output to a text file. | stdin, stdout, stderr | [The Linux Command Line](https://linuxcommand.org/tlcl.php) |
| Shell Expansion | Transforming shell expressions into their resulting values before command execution. | Replacing a variable reference with its stored value. | Variable, Globbing, Quoting | Lecture 03 slides |
| Word Splitting | Dividing unquoted expansion results into separate words in shells such as Bash. | A filename containing spaces being interpreted as multiple arguments. | Shell Expansion, Quoting | Lecture 03 slides |
| Quoting | Controlling how the shell interprets characters, spaces and expansions. Single quotes preserve literal text, while double quotes allow certain expansions. | Preserving a filename containing spaces as one argument. | Word Splitting, Shell Expansion | [The Linux Command Line](https://linuxcommand.org/tlcl.php) |
| Wildcard and Globbing | Wildcards are pattern characters, while globbing expands filename patterns into matching paths. | Using `*.txt` to match text files. | Shell Expansion, Wildcard Injection | Lecture 03 slides |
| Regular Expression (Regex) | A pattern used to describe and match text. | Identifying lines beginning with the word Error. | BRE, ERE, grep, sed | Lecture 03 slides; Lab 3 |
| JSON (JavaScript Object Notation) | A text-based format used to represent and exchange structured data. | Reading records containing identifiers, names and status values. | Structured Data, jq | [jq Manual](https://jqlang.org/manual/); Lab 3 |
| Log Analysis | Examining logs to identify relevant events, patterns and problems. | Counting repeated error messages in a log file. | Filtering, Event Correlation, Monitoring | Lab 3 |
| SHA-256 and Cryptographic Hashing | SHA-256 is a cryptographic hash function that produces a 256-bit digest from input data. | Checking file integrity. Adding a trailing newline changes the input and normally produces a different hash. | Integrity, Hash, Trailing Newline | Lecture 03 slides; Lab 3 |
| Script and Shebang | A script contains instructions for an interpreter. A shebang specifies which interpreter executes a Unix script. | Using `#!/bin/bash` at the beginning of a Bash script. | Bash, Automation, Interpreter | Lecture 03 slides; Lab 3 |
| Exit Status | A numeric value indicating the outcome of a command, conventionally zero for success. | Using `echo $?` to check the previous command's status. | Script, Conditional Execution | Lecture 03 slides |
| Command Substitution | Executing a command and substituting its output into another shell expression. | Using `now=$(date)` to store the current date. | Variable, Shell Expansion, Script | Lecture 03 slides |
| PATH and Path Hijacking | PATH specifies executable search directories. Path hijacking occurs when an unintended program is executed because of an unsafe search path. | Preventing untrusted directories from taking priority over trusted system directories. | Environment Variable, Executable, Shell | Lecture 03 slides |
| Unquoted Variable Expansion | Expanding a variable without quotes, potentially causing unintended word splitting and pathname expansion in Bash. | A filename containing spaces being interpreted as multiple arguments. | Quoting, Word Splitting, Option Injection | Lecture 03 slides |
| Option and Wildcard Injection | Option injection occurs when supplied data is interpreted as unintended command options. Wildcard injection involves filenames produced by wildcard expansion. | Using the option terminator to prevent unintended option interpretation. | Globbing, Option Terminator, Input Validation | Lecture 03 slides |
| Operational Security and History File Leaks | Operational security protects sensitive operational information. History file leaks occur when sensitive information is exposed through recorded commands. | Avoiding passwords and other secrets in command history. | OPSEC, Confidentiality, Credentials | Lecture 03 slides |
| Unsafe Remote Script Execution | Executing remotely obtained code without first establishing its trustworthiness. | Reviewing and verifying an installation script before executing it. | Script, Supply Chain Security, Integrity | Lecture 03 slides |
| Excessive Permissions | Granting permissions beyond those required for a legitimate task. | Giving every user permission to modify an administrative script. | Least Privilege, Root, Access Control | Lecture 03 slides |
| Obfuscation and Base64 | Obfuscation makes code or data harder to understand. Base64 is a reversible encoding scheme, not encryption, that can be used to obscure readable content. | Encoded script content being harder to inspect manually. | Encoding, Malware Detection | Lecture 03 slides; Lab 3 |


### Tools & Commands

**Linux**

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

**PowerShell**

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


### Additional research

**1. How can you prevent wildcard injection attacks?**

Wildcard injection occurs when filenames are interpreted as command options instead of ordinary filenames.

**Prevention:**

- Use `--` to mark the end of command options.
- Quote variables to prevent unintended word splitting and wildcard expansion.
- Inspect files before performing destructive operations.
- Follow the principle of least privilege.

**Important:** Quoting alone does not prevent option injection because a filename beginning with a dash can still be interpreted as an option.

**Source:** Lecture 03, slides 38–46; [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html).

**2. The Curl | Bash Problem: Why is executing remote scripts dangerous?**

Downloading a script and immediately executing it prevents the user from reviewing its contents beforehand. If the source is compromised, malicious code can run with the user's permissions.

**Real-world example:** In March 2025, the tj-actions/changed-files GitHub Action was compromised (CVE-2025-30066). A malicious script caused sensitive credentials to be exposed in workflow logs. This demonstrates the danger of automatically executing trusted third-party code.

**Prevention:**

- Download the script before executing it.
- Verify that it comes from the official source.
- Review its contents.
- Compare its SHA-256 hash against a trusted published checksum.
- Verify the digital signature when available.
- Use a specific, trusted version.
- Avoid running it as root unless necessary.

HTTPS protects the connection but does not guarantee that the downloaded script is safe.

**Source:** [GitHub Security Advisory – CVE-2025-30066](https://github.com/advisories/GHSA-mrrh-fwg8-r2c3).

**3. Why is sudo safer than logging in as root directly?**

Logging in as root gives every command administrative privileges. A mistake or malicious program can therefore cause significant damage.

Sudo allows an administrator to grant specific users permission to execute specific commands with elevated privileges.

**Benefits:**

- Supports the principle of least privilege.
- Reduces accidental system damage.
- Allows administrators to restrict privileged commands.
- Improves accountability through logging.

**Audit trail:** An audit trail is a record of system activities. Sudo can record which user requested elevated privileges, which command was executed and when it happened.

However, sudo is not automatically secure. Overly permissive sudo rules can effectively provide unrestricted root access. Standard sudo logs also do not necessarily record every action performed inside a privileged program.

**Sources:**

- [Sudo Manual](https://www.sudo.ws/docs/man/sudo.man/)
- [Principle of Least Privilege](https://www.ibm.com/think/topics/principle-of-least-privilege)

**4. How does PATH hijacking work, and how do operating systems reduce the risk?**

PATH is an environment variable containing directories that the shell searches when locating executable programs.

PATH hijacking occurs when an unintended executable is selected instead of the legitimate program because of an unsafe search path.

**Prevention:**

- Use trusted executable directories.
- Avoid placing untrusted or writable directories before system directories.
- Use absolute paths for sensitive administrative operations.
- Restrict permissions on system directories.

Linux shells normally do not search the current directory unless it is included in PATH. PowerShell normally requires an explicit path to execute a program from the current directory.

These protections depend on the shell and system configuration.

**Sources:**

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [PowerShell Command Precedence](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_command_precedence)

**5. Why can filenames beginning with a dash be difficult to delete?**

Many command-line programs interpret arguments beginning with a dash as options.

For example, a file named `-i` may be interpreted as the interactive option of `rm` rather than as a filename.

**Solution:**

- `rm -- -i`: Stops option interpretation.
- `rm ./-i`: Identifies the file using a relative path.

This demonstrates the difference between shell interpretation and program argument interpretation.

**Source:** [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html).

## Online Resources
