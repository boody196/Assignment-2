# Operating Systems: Assignment 2

**Process Management, Linking, and Loading in C**

- **Student:** Abdelrahman Ahmed
- **Student ID:** 24100417
- **Course:** CSE233 - Operating Systems

## Description

This repository contains the C programs, Makefile, and written answers for Assignment 2. The assignment demonstrates three core OS concepts on Linux:

1. **Process creation** using the `fork()` system call.
2. **Linking** multiple C source files into one executable.
3. **Loading**: inspecting the shared libraries of an executable with `ldd`.

## Project Structure

```
Assignment-2/
├── process_creation.c        # fork() example (parent and child PIDs)
├── file1.c                   # Linker example, source file 1
├── file2.c                   # Linker example, source file 2
├── simple_program.c          # Loader example (used with ldd)
├── Makefile                  # Builds all executables
├── answers.txt               # Written answers to the assignment questions
├── LICENSE                   # MIT License
├── README.md
└── *.png                     # Screenshots (see "Screenshots" below)
```

## Prerequisites

Developed and tested on **Ubuntu Linux running in VMware**. Required tools:

- `gcc` (GNU Compiler Collection)
- `make`
- `ldd` (pre-installed on most Linux distributions)

Install on Ubuntu:

```bash
sudo apt update
sudo apt install gcc make
```

## Installation

```bash
git clone https://github.com/boody196/Assignment-2.git
cd Assignment-2
```

## Usage

Build everything:

```bash
make
```

> The executable names below follow the Makefile targets. If yours differ, adjust them to match the `Makefile`.

### 1. Process creation

```bash
./process_creation
```

Prints the parent and child process IDs after `fork()`. The output order and PID values change between runs.

### 2. Linking multiple files

```bash
gcc file1.c file2.c -o linked_program
./linked_program
```

`file1.c` and `file2.c` are compiled separately and linked into a single executable.

### 3. Loading and shared libraries

```bash
./simple_program
ldd ./simple_program
```

`ldd` lists the shared libraries the executable loads at runtime (for example `libc.so.6`). Paths and addresses differ between systems.

### Clean up

```bash
make clean
```

## Screenshots

| Screenshot | Shows |
| --- | --- |
| `compile.png` | Compiling the programs with `make` |
| `run.png` | Running the programs and their output |
| `process_control.png` | Process creation / control output |
| `process_creation_code.png` | Source of `process_creation.c` |
| `file1_code.png`, `file2_code.png` | Source of the linker example files |
| `simple_program_code.png` | Source of `simple_program.c` |
| `makefile_code.png` | The Makefile |

### Compilation

![Compilation](compile.png)

### Execution

![Execution](run.png)

### Process control

![Process control](process_control.png)

## Answers

Written explanations for the assignment questions are in [`answers.txt`](answers.txt).

## References

- [`fork(2)` man page](https://man7.org/linux/man-pages/man2/fork.2.html)
- [`ldd(1)` man page](https://man7.org/linux/man-pages/man1/ldd.1.html)
- [GNU Make Manual](https://www.gnu.org/software/make/manual/)

## Author

Abdelrahman Ahmed (24100417), CSE233 - Operating Systems.

## License

This project is licensed under the [MIT License](LICENSE).
