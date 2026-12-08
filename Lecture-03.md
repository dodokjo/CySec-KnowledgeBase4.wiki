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

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Lecture 3 – Commands Cheat Sheet</title>
<style>
  @page { size: A4; margin: 8mm; }
  * { box-sizing: border-box; }
  body {
    font-family: system-ui, -apple-system, "Segoe UI", Arial, sans-serif;
    font-size: 8pt;
    line-height: 1.25;
    color: #111;
    margin: 0 auto;
    max-width: 1200px;
    padding: 8px;
  }
  h1 { font-size: 11pt; margin: 0 0 4px; }
  .os { columns: 3; column-gap: 10px; column-rule: 1px solid #ddd; margin-bottom: 8px; }
  .os > h2 {
    column-span: all;
    font-size: 9.5pt;
    margin: 6px 0 4px;
    padding: 2px 4px;
    background: #222;
    color: #fff;
  }
  section { break-inside: avoid; margin: 0 0 6px; }
  h3 { font-size: 8.5pt; margin: 0 0 2px; border-bottom: 1px solid #999; }
  h3 span { font-weight: normal; color: #555; font-size: 7.5pt; }
  table { width: 100%; border-collapse: collapse; table-layout: fixed; }
  td { padding: 1px 3px; vertical-align: top; border-bottom: 1px solid #eee; }
  td:first-child { width: 60%; }
  code {
    font-family: ui-monospace, Consolas, "DejaVu Sans Mono", monospace;
    font-size: 7.5pt;
    background: #f3f3f3;
    padding: 0 2px;
    border-radius: 2px;
    overflow-wrap: anywhere;
  }
  tr:nth-child(even) td { background: #fafafa; }
  @media print {
    body { padding: 0; max-width: none; }
    .os > h2 { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
  }
</style>
</head>
<body>

<h1>Lecture 3 – Commands</h1>

<div class="os">
<h2>Linux <span style="font-weight:normal;font-size:7.5pt">(Bash/Zsh)</span></h2>

<section>
<h3>Files &amp; navigation</h3>
<table>
<tr><td><code>pwd</code></td><td>Current directory</td></tr>
<tr><td><code>ls -la</code></td><td>List all, detailed</td></tr>
<tr><td><code>cd dir</code></td><td>Change directory</td></tr>
<tr><td><code>touch file.txt</code></td><td>Create file</td></tr>
<tr><td><code>cp src dest</code></td><td>Copy file</td></tr>
<tr><td><code>mv src dest</code></td><td>Move / rename</td></tr>
<tr><td><code>rm file.txt</code></td><td>Delete file</td></tr>
<tr><td><code>rm -rf dir</code></td><td>Force delete dir</td></tr>
<tr><td><code>man cmd</code></td><td>Command manual</td></tr>
<tr><td><code>Ctrl+R</code></td><td>Search history</td></tr>
</table>
</section>

<section>
<h3>Reading</h3>
<table>
<tr><td><code>cat file.txt</code></td><td>Print file</td></tr>
<tr><td><code>less file.txt</code></td><td>Scroll file</td></tr>
<tr><td><code>head -n 10 file.txt</code></td><td>First 10 lines</td></tr>
<tr><td><code>tail -f log.txt</code></td><td>Follow file live</td></tr>
<tr><td><code>cmd | tee log.txt</code></td><td>Output to file + screen</td></tr>
</table>
</section>

<section>
<h3>Scripting</h3>
<table>
<tr><td><code>chmod +x file.sh</code></td><td>Make executable</td></tr>
<tr><td><code>./file.sh</code></td><td>Run script</td></tr>
<tr><td><code>sudo cmd</code></td><td>Run as root</td></tr>
<tr><td><code>echo -n "text"</code></td><td>Print, no newline</td></tr>
<tr><td><code>echo $?</code></td><td>Last exit status</td></tr>
<tr><td><code>nano</code> / <code>vim file.txt</code></td><td>Edit file</td></tr>
</table>
</section>

<section>
<h3>find <span>– search file tree</span></h3>
<table>
<tr><td><code>find . -name '*.log'</code></td><td>Find by name</td></tr>
<tr><td><code>find . -name '*.tmp' -type f</code></td><td>Files only (<code>d</code> = dirs)</td></tr>
<tr><td><code>find . -name '*.tmp' -exec rm {} \;</code></td><td>Run cmd per match</td></tr>
</table>
</section>

<section>
<h3>grep <span>– search lines by pattern</span></h3>
<table>
<tr><td><code>grep 'pattern' file.txt</code></td><td>Matching lines</td></tr>
<tr><td><code>grep -R 'pattern' .</code></td><td>Search recursively</td></tr>
<tr><td><code>grep -E 'a|b' file.txt</code></td><td>Extended regex</td></tr>
</table>
</section>

<section>
<h3>sed <span>– find &amp; replace text</span></h3>
<table>
<tr><td><code>sed 's/find/replace/g' file.txt</code></td><td>Replace all</td></tr>
<tr><td><code>sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3.\2.\1/' dates.txt</code></td><td>Capture groups: YYYY-MM-DD → DD.MM.YYYY</td></tr>
</table>
</section>

<section>
<h3>tr <span>– swap characters</span></h3>
<table>
<tr><td><code>tr 'a-z' 'A-Z'</code></td><td>To uppercase</td></tr>
</table>
</section>

<section>
<h3>cut / awk <span>– extract fields</span></h3>
<table>
<tr><td><code>cut -d ',' -f1 data.csv</code></td><td>1st "," field</td></tr>
<tr><td><code>awk '{print $2}' file.txt</code></td><td>2nd whitespace field</td></tr>
</table>
</section>

<section>
<h3>sort / uniq <span>– order &amp; dedupe</span></h3>
<table>
<tr><td><code>sort file.txt</code></td><td>Sort alphabetically</td></tr>
<tr><td><code>sort -n file.txt</code></td><td>Sort numerically</td></tr>
<tr><td><code>sort -t, -k2 -n data.csv</code></td><td>Numeric by 2nd "," field</td></tr>
<tr><td><code>sort file.txt | uniq</code></td><td>Remove duplicates</td></tr>
<tr><td><code>sort file.txt | uniq -d</code></td><td>Show duplicates only</td></tr>
</table>
</section>

<section>
<h3>comm <span>– compare sorted files</span></h3>
<table>
<tr><td><code>comm a.txt b.txt</code></td><td>Cols: only a | only b | both</td></tr>
<tr><td><code>comm -23 a.txt b.txt</code></td><td>Only in a</td></tr>
</table>
</section>

<section>
<h3>jq <span>– query JSON</span></h3>
<table>
<tr><td><code>jq . file.json</code></td><td>Pretty-print / validate</td></tr>
<tr><td><code>jq -r '.items[].name' file.json</code></td><td>Field as raw text</td></tr>
<tr><td><code>jq '.items[] | select(.status == "failed")' file.json</code></td><td>Filter by condition</td></tr>
</table>
</section>

<section>
<h3>sha256sum <span>– hash data</span></h3>
<table>
<tr><td><code>sha256sum file.txt</code></td><td>Hash file</td></tr>
<tr><td><code>echo -n "hello" | sha256sum</code></td><td>Hash string (no newline)</td></tr>
</table>
</section>
</div>

<div class="os">
<h2>PowerShell</h2>

<section>
<h3>Navigation</h3>
<table>
<tr><td><code>ls -Force</code></td><td>List incl. hidden</td></tr>
<tr><td><code>Get-Alias ls</code></td><td>Cmdlet behind alias</td></tr>
<tr><td><code>.\file.ps1</code></td><td>Run script</td></tr>
</table>
</section>

<section>
<h3>Pipeline &amp; objects</h3>
<table>
<tr><td><code>ls | Where-Object Extension -eq ".txt"</code></td><td>Filter objects</td></tr>
<tr><td><code>Select-Object Name, Id</code></td><td>Pick properties</td></tr>
<tr><td><code>ForEach-Object { ... }</code></td><td>Run per object</td></tr>
<tr><td><code>"cat" -replace 'c','b'</code></td><td>Replace text</td></tr>
</table>
</section>

<section>
<h3>Structured data</h3>
<table>
<tr><td><code>(Import-Csv f.csv).Email</code></td><td>CSV column</td></tr>
<tr><td><code>ConvertFrom-Json</code></td><td>JSON → objects</td></tr>
<tr><td><code>ConvertTo-Json</code></td><td>Objects → JSON</td></tr>
</table>
</section>
</div>

</body>
</html>

## Additional research
<!-- questions posed by the teacher, include the question itself and source where applicable -->

**How can you prevent wildcard injection attacks?**
Wildcard injection can happen when filenames are interpreted as command options. Using `--` tells the program to stop interpreting arguments as options and treat the remaining arguments as filenames.

## Online Resources
