# Shell, Init Files, Variables and Expansions

Short Bash scripts that practice aliases, local and environment variables, and shell expansions. Each file solves one task.

## What I Learned

Through this project, I learned the difference between local and global variables, how the `PATH` variable works, and how the shell expands variables, arithmetic, and braces before running a command.

---

## Project

- **Program:** Holberton School, Full-Stack Software Engineering
- **Topic:** Init files, variables and expansions
- **Tools used:** Bash, `alias`, `export`, `printenv`, `set`, `echo`, `printf`, `tr`, `grep`, `wc`

---

## Files

| File | Description |
|------|-------------|
| [`README.md`](./README.md) | Overview of this project |
| [`0-alias`](./0-alias) | Creates the alias `ls` with the value `rm -f *` |
| [`1-hello_you`](./1-hello_you) | Prints `hello` followed by the current user |
| [`2-path`](./2-path) | Adds `/action` to the end of `PATH` |
| [`3-paths`](./3-paths) | Counts the directories in `PATH` |
| [`4-global_variables`](./4-global_variables) | Lists environment variables |
| [`5-local_variables`](./5-local_variables) | Lists local variables, environment variables and functions |
| [`6-create_local_variable`](./6-create_local_variable) | Creates the local variable `BEST` |
| [`7-create_global_variable`](./7-create_global_variable) | Creates the global variable `BEST` |
| [`8-true_knowledge`](./8-true_knowledge) | Adds 128 to `TRUEKNOWLEDGE` |
| [`9-divide_and_rule`](./9-divide_and_rule) | Divides `POWER` by `DIVIDE` |
| [`10-love_exponent_breath`](./10-love_exponent_breath) | Raises `BREATH` to the power of `LOVE` |
| [`11-binary_to_decimal`](./11-binary_to_decimal) | Converts `BINARY` from base 2 to base 10 |
| [`12-combinations`](./12-combinations) | Prints all two-letter combinations except `oo` |
| [`13-print_float`](./13-print_float) | Prints `NUM` with two decimal places |
| [`14-decimal_to_hexadecimal`](./14-decimal_to_hexadecimal) | Converts `DECIMAL` from base 10 to base 16 |

---

## Usage

Scripts that change your current shell must be sourced:

```bash
source ./2-path
```

Other scripts can run directly, with the variables they need:

```bash
BINARY=1010 ./11-binary_to_decimal
```

**Warning:** After sourcing `0-alias`, typing `ls` deletes files. Only try it in an empty test folder, and run `unalias ls` afterwards.

---

## Skills Practiced

- Creating and removing aliases
- Working with local and environment variables
- Modifying `PATH`
- Using variable, arithmetic and brace expansion
- Converting between number bases
- Formatting output with `printf`

---

## Key Commands

| Command | Description |
|---------|-------------|
| `alias` / `unalias` | Creates or removes a shortcut command |
| `source` | Runs a script in the current shell |
| `export` | Makes a variable available to child processes |
| `printenv` | Lists environment variables |
| `set` | Lists shell variables and functions |
| `printf` | Prints formatted output |

---

## Author

**Lea**

Holberton School | Full-Stack Software Engineering

**GitHub:** [leanieves29](https://github.com/leanieves29)
