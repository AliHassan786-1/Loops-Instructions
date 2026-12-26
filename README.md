# C Conditional Statements & Ternary Operator (`index_4.c`)

A beginner C program that takes a student's marks (`0` to `100`) and uses the ternary operator (`? :`) to print `Fail` or `Pass`. The file also includes commented-out examples of `if/else` and `switch` statements.

## Project Structure

- `index_4.c` — Source code for the marks pass/fail checker and commented conditional examples.

## Concepts Covered

- **Active code:** Ternary operator (`marks <= 30 ? printf("Fail\n") : printf("Pass\n")`)
- **Commented examples:**
  - `if / else` and `else if` conditional statements
  - `switch` statement with numeric cases (`1` to `7`)
  - `switch` statement with character cases (`m`, `t`, `w`, `T`, `f`, `s`, `S`)

## Prerequisites

- A C compiler (such as `gcc` / MinGW-w64)

## Build & Run

### Linux / macOS

```bash
gcc -Wall -Wextra -o index_4 index_4.c
./index_4
```

### Windows (MinGW / GCC)

```powershell
gcc -Wall -Wextra -o index_4.exe index_4.c
.\index_4.exe
```

## Example Usage

```text
Enter Marks (0 To 100):
45
Pass
```

```text
Enter Marks (0 To 100):
25
Fail
```

## GitHub Note

Keep compiled `.exe` binaries out of the repository by adding a `.gitignore` file:

```gitignore
*.exe
*.o
*.out
```
