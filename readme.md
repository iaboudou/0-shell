### 0-shell
```
A minimalist Unix-like shell implemented in Rust.
```

### Description

0-shell is a minimalist Unix shell written in Rust. 
It provides a command-line interface to execute basic Unix commands and interact with the file system.
The project implements shell features such as command parsing, file operations, and Unix-style command behavior without using external shell programs.

### Features

1. The shell provides:
- `Interactive prompt`: The shell shows a `$` symbol and waits for the user to type the next command.
- `Command parsing and execution`: The shell divides the typed line into a command, its options and its arguments, then runs the command.
- `Error handling`: The shell gives clear messages when the command is unknown, when arguments are missing or when a file is invalid and the shell does not crash.
- `Graceful exit with Ctrl+D`: The shell closes cleanly when the user presses Ctrl+D.

2. Implemented commands:

- `echo`
- `cd`
- `ls` (`-l`, `-a`, `-F`)
- `pwd`
- `cat`
- `cp`
- `rm` (`-r`)
- `mv`
- `mkdir`
- `help` (displays available commands and their options)
- `exit`
