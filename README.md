# shell-java

A POSIX-style command shell written in Java. It runs builtins and external programs, chains them into pipelines, redirects output, keeps persistent history, and tab-completes commands.

Built through the CodeCrafters ["Build Your Own Shell"](https://app.codecrafters.io/courses/shell/overview) challenge.

## Features

- **REPL** with line editing and history navigation (up/down arrows) via [JLine](https://github.com/jline/jline3)
- **Builtins:** `exit`, `echo`, `type`, `pwd`, `cd` (including `~`), and `history`
- **External programs** resolved from `PATH`
- **Quoting and escaping:** single quotes, double quotes, and backslash escapes, following POSIX rules
- **Pipelines** of any length (`cmd1 | cmd2 | cmd3`). Each stage runs concurrently, connected by piped streams, and builtins and external programs can be mixed.
- **Redirection** of stdout (`>`, `1>`, `>>`, `1>>`) and stderr (`2>`, `2>>`), with append support
- **Tab completion** for builtins and executables on `PATH`. It completes the common prefix of multiple matches, rings the bell when nothing matches, and lists the options on a second tab.
- **History:**
  - `history [n]` shows the last *n* commands
  - `history -r <file>` reads history from a file
  - `history -w <file>` writes history to a file
  - `history -a <file>` appends only the commands added since the last write
  - If `HISTFILE` is set, history is loaded from it on startup and appended to it on exit

## Requirements

- Java 23+
- Maven

## Running

```sh
./your_program.sh
```

This builds the project with Maven and launches the shell.

## Project structure

| File | Purpose |
| --- | --- |
| `Main.java` | Terminal setup, key bindings, and the REPL loop |
| `Shell.java` | Shell state (working directory, history) and pipeline e
| `CommandParser.java` | Tokenizing, quoting, pipeline splitting, and re
| `CommandRunner.java` | Runs a single builtin or external process and wires up its streams |
| `CompleteWordWidget.java` | Custom tab-completion behavior |
| `PathScanner.java` | Indexes executables found on `PATH` |
| `BuiltIn.java` / `Command.java` | Builtin enum and parsed-command reco

## Not yet supported

- Input redirection (`<`)
- Variables, globbing, and job control
