# Holberton School Shell Projects

A collection of Bash scripts written while learning the Linux command line at Holberton School.

---

## Table of Contents

1. [Introduction and Context](#introduction-and-context)
2. [Project Index](#project-index)
3. [Repository Structure](#repository-structure)
4. [Files](#files)
5. [How to Use This Repository](#how-to-use-this-repository)
6. [Author](#author)

---

## Introduction and Context

The shell is how developers move around a system, manage files and automate tasks. The repository covers navigating the file system, controlling who can access files, connecting commands together, and working with variables.

Through these projects, I learned how to work from the terminal, manage files and permissions, redirect and filter text, and use variables and expansions in Bash.

---

## Project Index

| Project | Summary | Skills practiced |
| --- | --- | --- |
| [`basics`](./basics/README.md) | 18 scripts for navigating and managing files and directories | Paths, listing, copying, links |
| [`permissions`](./permissions/README.md) | 17 scripts for users, groups and ownership | `chmod`, `chown`, `chgrp` |
| [`io_redirections_and_filters`](./io_redirections_and_filters/README.md) | 23 scripts for redirections, pipes and text filters | Pipes, `grep`, `sort`, `tr` |
| [`init_files_variables_and_expansions`](./init_files_variables_and_expansions/README.md) | 15 scripts for aliases, variables and expansions | `alias`, `export`, `PATH` |

Each project folder has its own README with details and a file index.

---

## Repository Structure

```text
holbertonschool-shell/
├── README.md                             # You are here
├── basics/                               # Navigation and files
├── permissions/                          # Users and permissions
├── io_redirections_and_filters/          # Pipes and filters
└── init_files_variables_and_expansions/  # Variables and expansions
```

---

## Files

| Folder | Scripts |
|--------|---------|
| `basics` | [`0-current_working_directory`](./basics/0-current_working_directory) · [`1-listit`](./basics/1-listit) · [`2-bring_me_home`](./basics/2-bring_me_home) · [`3-listfiles`](./basics/3-listfiles) · [`4-listmorefiles`](./basics/4-listmorefiles) · [`5-listfilesdigitonly`](./basics/5-listfilesdigitonly) · [`6-firstdirectory`](./basics/6-firstdirectory) · [`7-movethatfile`](./basics/7-movethatfile) · [`8-firstdelete`](./basics/8-firstdelete) · [`9-firstdirdeletion`](./basics/9-firstdirdeletion) · [`10-back`](./basics/10-back) · [`11-lists`](./basics/11-lists) · [`12-file_type`](./basics/12-file_type) · [`13-symbolic_link`](./basics/13-symbolic_link) · [`14-copy_html`](./basics/14-copy_html) · [`15-lets_move`](./basics/15-lets_move) · [`16-clean_emacs`](./basics/16-clean_emacs) · [`17-tree`](./basics/17-tree) |
| `permissions` | [`0-iam_betty`](./permissions/0-iam_betty) · [`1-who_am_i`](./permissions/1-who_am_i) · [`2-groups`](./permissions/2-groups) · [`3-new_owner`](./permissions/3-new_owner) · [`4-empty`](./permissions/4-empty) · [`5-execute`](./permissions/5-execute) · [`6-multiple_permissions`](./permissions/6-multiple_permissions) · [`7-everybody`](./permissions/7-everybody) · [`8-James_Bond`](./permissions/8-James_Bond) · [`9-John_Doe`](./permissions/9-John_Doe) · [`10-mirror_permissions`](./permissions/10-mirror_permissions) · [`11-directories_permissions`](./permissions/11-directories_permissions) · [`12-directory_permissions`](./permissions/12-directory_permissions) · [`13-change_group`](./permissions/13-change_group) · [`14-change_owner_and_group`](./permissions/14-change_owner_and_group) · [`15-symbolic_link_permissions`](./permissions/15-symbolic_link_permissions) · [`16-if_only`](./permissions/16-if_only) |
| `io_redirections_and_filters` | [`0-hello_world`](./io_redirections_and_filters/0-hello_world) · [`1-confused_smiley`](./io_redirections_and_filters/1-confused_smiley) · [`2-hellofile`](./io_redirections_and_filters/2-hellofile) · [`3-twofiles`](./io_redirections_and_filters/3-twofiles) · [`4-lastlines`](./io_redirections_and_filters/4-lastlines) · [`5-firstlines`](./io_redirections_and_filters/5-firstlines) · [`6-third_line`](./io_redirections_and_filters/6-third_line) · [`7-file`](./io_redirections_and_filters/7-file) · [`8-cwd_state`](./io_redirections_and_filters/8-cwd_state) · [`9-duplicate_last_line`](./io_redirections_and_filters/9-duplicate_last_line) · [`10-no_more_js`](./io_redirections_and_filters/10-no_more_js) · [`11-directories`](./io_redirections_and_filters/11-directories) · [`12-newest_files`](./io_redirections_and_filters/12-newest_files) · [`13-unique`](./io_redirections_and_filters/13-unique) · [`14-findthatword`](./io_redirections_and_filters/14-findthatword) · [`15-countthatword`](./io_redirections_and_filters/15-countthatword) · [`16-whatsnext`](./io_redirections_and_filters/16-whatsnext) · [`17-hidethisword`](./io_redirections_and_filters/17-hidethisword) · [`18-letteronly`](./io_redirections_and_filters/18-letteronly) · [`19-AZ`](./io_redirections_and_filters/19-AZ) · [`20-hiago`](./io_redirections_and_filters/20-hiago) · [`21-reverse`](./io_redirections_and_filters/21-reverse) · [`22-users_and_homes`](./io_redirections_and_filters/22-users_and_homes) |
| `init_files_variables_and_expansions` | [`0-alias`](./init_files_variables_and_expansions/0-alias) · [`1-hello_you`](./init_files_variables_and_expansions/1-hello_you) · [`2-path`](./init_files_variables_and_expansions/2-path) · [`3-paths`](./init_files_variables_and_expansions/3-paths) · [`4-global_variables`](./init_files_variables_and_expansions/4-global_variables) · [`5-local_variables`](./init_files_variables_and_expansions/5-local_variables) · [`6-create_local_variable`](./init_files_variables_and_expansions/6-create_local_variable) · [`7-create_global_variable`](./init_files_variables_and_expansions/7-create_global_variable) · [`8-true_knowledge`](./init_files_variables_and_expansions/8-true_knowledge) · [`9-divide_and_rule`](./init_files_variables_and_expansions/9-divide_and_rule) · [`10-love_exponent_breath`](./init_files_variables_and_expansions/10-love_exponent_breath) · [`11-binary_to_decimal`](./init_files_variables_and_expansions/11-binary_to_decimal) · [`12-combinations`](./init_files_variables_and_expansions/12-combinations) · [`13-print_float`](./init_files_variables_and_expansions/13-print_float) · [`14-decimal_to_hexadecimal`](./init_files_variables_and_expansions/14-decimal_to_hexadecimal) |

---

## How to Use This Repository

Clone it and open a project folder:

```bash
git clone https://github.com/leanieves29/holbertonschool-shell.git
cd holbertonschool-shell/basics
```

Read a script before running it, then run it from a test folder. Some scripts delete, move or change files.

---

## Author

**Lea**

Holberton School | Full-Stack Software Engineering

**GitHub:** [leanieves29](https://github.com/leanieves29)
