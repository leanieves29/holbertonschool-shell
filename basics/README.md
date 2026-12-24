# Shell, Basics

Short Bash scripts that practice moving around the file system and working with files and directories from the command line. Each file solves one task.

## What I Learned

Through this project, I learned how to navigate the Linux file system, manage files and directories, and use basic Bash commands to complete tasks from the terminal. I also gained more confidence writing shell scripts and understanding how command-line tools work together as I continue developing my software engineering skills.

---

## Project

- **Program:** Holberton School, Full-Stack Software Engineering
- **Topic:** Navigation, listing, and managing files and directories
- **Tools used:** Bash, `pwd`, `ls`, `cd`, `mkdir`, `mv`, `rm`, `cp`, `ln`, `file`

---

## Files

| File | Description |
| --- | --- |
| [`README.md`](./README.md) | Overview of this project |
| [`0-current_working_directory`](./0-current_working_directory) | Prints the absolute path of the current directory |
| [`1-listit`](./1-listit) | Lists the contents of the current directory |
| [`2-bring_me_home`](./2-bring_me_home) | Changes to the home directory without using variables |
| [`3-listfiles`](./3-listfiles) | Lists the current directory in long format |
| [`4-listmorefiles`](./4-listmorefiles) | Long format list that includes hidden files |
| [`5-listfilesdigitonly`](./5-listfilesdigitonly) | Long format list with hidden files and numeric user and group IDs |
| [`6-firstdirectory`](./6-firstdirectory) | Creates `/tmp/my_first_directory` |
| [`7-movethatfile`](./7-movethatfile) | Moves `/tmp/betty` into `/tmp/my_first_directory` |
| [`8-firstdelete`](./8-firstdelete) | Deletes `/tmp/my_first_directory/betty` |
| [`9-firstdirdeletion`](./9-firstdirdeletion) | Deletes `/tmp/my_first_directory` |
| [`10-back`](./10-back) | Changes to the previous directory |
| [`11-lists`](./11-lists) | Lists the current directory, its parent, and `/boot` in long format |
| [`12-file_type`](./12-file_type) | Prints the type of `/tmp/iamafile` |
| [`13-symbolic_link`](./13-symbolic_link) | Creates the symbolic link `__ls__` to `/bin/ls` |
| [`14-copy_html`](./14-copy_html) | Copies new or updated HTML files to the parent directory |
| [`15-lets_move`](./15-lets_move) | Moves files starting with an uppercase letter to `/tmp/u` |
| [`16-clean_emacs`](./16-clean_emacs) | Deletes files ending with `~` |
| [`17-tree`](./17-tree) | Creates the nested directories `welcome/to/school` |

---

## Usage

Run a script from inside this folder:

```bash
./1-listit
```

Scripts that change directories must be sourced so the change stays in your current shell:

```bash
source ./2-bring_me_home
source ./10-back
```

**Note:** Some scripts move or delete files, so always read a script before running it.

---

## Skills Practiced

- Navigating the Linux file system
- Working with absolute and relative paths
- Listing files and directories
- Creating and removing directories
- Moving, copying, and deleting files
- Working with symbolic links
- Understanding file types
- Writing and executing Bash scripts
- Building confidence using the Linux terminal

---

## Author

**Lea**  
Holberton School | Full-Stack Software Engineering

**GitHub:** [leanieves29](https://github.com/leanieves29)

---

*Learning one command at a time and building a stronger foundation in software engineering.*