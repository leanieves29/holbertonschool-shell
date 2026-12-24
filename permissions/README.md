# Shell, Permissions

Short Bash scripts that practice Linux users, groups, ownership, and file permissions. Each file solves one task.

## What I Learned

Through this project, I learned how Linux file permissions work and how to manage users, groups, and file ownership using Bash commands. I also gained hands-on experience changing permissions, understanding access levels, and managing files securely while strengthening my command-line skills.

---

## Project

- **Program:** Holberton School, Full-Stack Software Engineering
- **Topic:** Users, groups, ownership, and permissions
- **Tools used:** Bash, `su`, `whoami`, `groups`, `chown`, `chgrp`, `chmod`, `touch`, `mkdir`

---

## Files

| File | Description |
|------|-------------|
| [`README.md`](./README.md) | Overview of this project |
| [`0-iam_betty`](./0-iam_betty) | Switches to the user `betty` |
| [`1-who_am_i`](./1-who_am_i) | Prints the effective username |
| [`2-groups`](./2-groups) | Prints the groups of the current user |
| [`3-new_owner`](./3-new_owner) | Changes the owner of `hello` to `betty` |
| [`4-empty`](./4-empty) | Creates an empty file named `hello` |
| [`5-execute`](./5-execute) | Adds execute permission for the owner of `hello` |
| [`6-multiple_permissions`](./6-multiple_permissions) | Adds execute permission for owner and group, and read permission for others, on `hello` |
| [`7-everybody`](./7-everybody) | Adds execute permission for everyone on `hello` |
| [`8-James_Bond`](./8-James_Bond) | Sets the permissions of `hello` to `007` |
| [`9-John_Doe`](./9-John_Doe) | Sets the permissions of `hello` to `753` |
| [`10-mirror_permissions`](./10-mirror_permissions) | Gives `hello` the same permissions as `olleh` |
| [`11-directories_permissions`](./11-directories_permissions) | Adds execute permission for everyone on subdirectories |
| [`12-directory_permissions`](./12-directory_permissions) | Creates `my_dir` with permissions `751` |
| [`13-change_group`](./13-change_group) | Changes the group of `hello` to `school` |
| [`14-change_owner_and_group`](./14-change_owner_and_group) | Changes the owner to `vincent` and group to `staff` for files in the current directory |
| [`15-symbolic_link_permissions`](./15-symbolic_link_permissions) | Changes the owner and group of the symbolic link `_hello` itself |
| [`16-if_only`](./16-if_only) | Changes the owner of `hello` to `vincent` only if `guillaume` owns it |

---

## Usage

Run a script from inside the directory containing the file it works on:

```bash
./5-execute
```

For example:

```bash
sudo ./3-new_owner
```

**Note:** Changing a file's owner or group may require `sudo`, and the users and groups must exist.

Always review a script before executing it, especially when it modifies permissions or ownership.

---

## Skills Practiced

- Understanding Linux users and groups
- Managing file ownership
- Changing file and directory permissions
- Using symbolic and numeric permission modes
- Understanding read, write, and execute permissions
- Working with the `chmod` command
- Managing ownership with `chown` and `chgrp`
- Understanding symbolic link ownership
- Creating files and directories
- Using administrator privileges responsibly
- Writing and executing Bash scripts
- Strengthening Linux command-line skills

---

## Key Commands

| Command | Description |
|---------|-------------|
| `su` | Switches to another user |
| `whoami` | Displays the effective username |
| `groups` | Displays group memberships |
| `chmod` | Changes file or directory permissions |
| `chown` | Changes file ownership |
| `chgrp` | Changes group ownership |
| `touch` | Creates an empty file or updates timestamps |
| `mkdir` | Creates a directory |
| `ls -l` | Displays detailed file permissions and ownership |
| `sudo` | Runs commands with elevated privileges when authorized |

---

## Understanding Linux Permissions

Linux permissions control who can read, write, or execute files and directories.

The three permission categories are:

| Category | Description |
|----------|-------------|
| Owner (`u`) | The user who owns the file |
| Group (`g`) | Users belonging to the file's group |
| Others (`o`) | All other users |

### Permission Types

| Permission | Symbol | Numeric Value |
|------------|--------|---------------|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |

### Example

```bash
chmod 755 hello
```

This command sets the permissions of `hello` to:

- **Owner:** Read, write, and execute (`7`)
- **Group:** Read and execute (`5`)
- **Others:** Read and execute (`5`)

Understanding these permissions is important for managing access and maintaining security in Linux environments.

---

## Author

**Lea**

Holberton School | Full-Stack Software Engineering

**GitHub:** [leanieves29](https://github.com/leanieves29)

---

Learning one command at a time and building a stronger foundation in Linux, Bash scripting, and software engineering.
