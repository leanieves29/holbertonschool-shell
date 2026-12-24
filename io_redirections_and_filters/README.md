# Shell, I/O Redirections and Filters

Short Bash scripts that practice redirecting input and output, chaining commands with pipes, and filtering text. Each file solves one task.

## What I Learned

Through this project, I learned how to send the output of a command to a file, connect commands with pipes, and search, sort, and transform text from the command line.

---

## Project

- **Program:** Holberton School, Full-Stack Software Engineering
- **Topic:** I/O redirections and filters
- **Tools used:** Bash, `echo`, `cat`, `head`, `tail`, `printf`, `ls`, `find`, `wc`, `sort`, `uniq`, `grep`, `tr`, `rev`, `cut`

---

## Files

| File | Description |
|------|-------------|
| [`README.md`](./README.md) | Overview of this project |
| [`0-hello_world`](./0-hello_world) | Prints `Hello, World` |
| [`1-confused_smiley`](./1-confused_smiley) | Prints a confused smiley |
| [`2-hellofile`](./2-hellofile) | Displays `/etc/passwd` |
| [`3-twofiles`](./3-twofiles) | Displays `/etc/passwd` and `/etc/hosts` |
| [`4-lastlines`](./4-lastlines) | Displays the last 10 lines of `/etc/passwd` |
| [`5-firstlines`](./5-firstlines) | Displays the first 10 lines of `/etc/passwd` |
| [`6-third_line`](./6-third_line) | Displays the third line of `iacta` |
| [`7-file`](./7-file) | Creates a file with special characters in its name |
| [`8-cwd_state`](./8-cwd_state) | Saves the output of `ls -la` into `ls_cwd_content` |
| [`9-duplicate_last_line`](./9-duplicate_last_line) | Duplicates the last line of `iacta` |
| [`10-no_more_js`](./10-no_more_js) | Deletes all regular `.js` files here and in subfolders |
| [`11-directories`](./11-directories) | Counts directories and subdirectories, including hidden ones |
| [`12-newest_files`](./12-newest_files) | Displays the 10 newest files |
| [`13-unique`](./13-unique) | Prints the words that appear exactly once |
| [`14-findthatword`](./14-findthatword) | Displays lines of `/etc/passwd` containing `root` |
| [`15-countthatword`](./15-countthatword) | Counts lines of `/etc/passwd` containing `bin` |
| [`16-whatsnext`](./16-whatsnext) | Displays lines containing `root` and the 3 lines after them |
| [`17-hidethisword`](./17-hidethisword) | Displays lines that do not contain `bin` |
| [`18-letteronly`](./18-letteronly) | Displays lines of `/etc/ssh/sshd_config` starting with a letter |
| [`19-AZ`](./19-AZ) | Replaces `A` with `Z` and `c` with `e` |
| [`20-hiago`](./20-hiago) | Removes every `c` and `C` from the input |
| [`21-reverse`](./21-reverse) | Reverses each line of the input |
| [`22-users_and_homes`](./22-users_and_homes) | Lists users and home directories, sorted by user |

---

## Usage

Run a script from inside this directory:

```bash
./0-hello_world
```

Some scripts read from standard input:

```bash
echo "Chicago" | ./20-hiago
```

**Note:** `8-cwd_state` overwrites `ls_cwd_content`, `9-duplicate_last_line` changes `iacta`, and `10-no_more_js` permanently deletes files. Review a script before running it.

---

## Skills Practiced

- Redirecting output with `>` and `>>`
- Chaining commands with pipes
- Escaping special characters
- Searching text with `grep` and regular expressions
- Sorting, counting, and removing duplicates
- Translating and deleting characters with `tr`
- Extracting fields with `cut`

---

## Key Commands

| Command | Description |
|---------|-------------|
| `cat` | Displays and joins files |
| `head` / `tail` | Shows the start or end of a file |
| `find` | Searches for files and directories |
| `wc -l` | Counts lines |
| `sort` / `uniq` | Sorts lines and filters repeats |
| `grep` | Finds lines matching a pattern |
| `tr` | Replaces or deletes characters |
| `rev` | Reverses lines |
| `cut` | Extracts fields from each line |

---

## Author

**Lea**

Holberton School | Full-Stack Software Engineering

**GitHub:** [leanieves29](https://github.com/leanieves29)
