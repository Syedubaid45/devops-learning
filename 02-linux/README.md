# Linux

My Linux learning journey as part of my DevOps learning.

I am learning Linux through hands-on practice inside Vagrant virtual machines.

## Topics Learned

### Linux Basics

- `pwd` - Check the current working directory
- `ls` - List files and directories
- `cd` - Navigate between directories
- `clear` - Clear the terminal
- `cat` - Display file contents

### Users

- `sudo -i` - Switch to the root user

### Linux Filesystem

I explored the Linux filesystem and learned the basic purpose of:

- `/etc` - Configuration files
- `/home` - Users' home directories
- `/root` - Root user's home directory
- `/var` - Variable data and logs
- `/srv` - Data for services
- `/proc` - Process and system information
- `/bin` - Essential commands
- `/sbin` - System administration commands

### File and Directory Management

Practiced:

- `mkdir`
- `touch`
- `cp`
- `cp -r`
- `mv`
- `rm`
- `rm -rf`

I practiced creating, copying, moving, renaming and removing files and directories.

### Vim Editor

Practiced using Vim to:

- Create and edit files
- Copy and paste lines
- Cut/delete and move lines
- Save files
- Save and exit
- Exit without saving
- Reopen files and verify changes

### File Links

Learned about Linux file links and practiced creating a symbolic link using:

```bash
ln -s
```

Verified the link using:

```bash
ls -l
```

### File Listing

Practiced:

```bash
ls -lt
ls -ltr
```

Learned how these options display files based on modification time.

### Hostname

Practiced checking and changing the Linux system hostname.
### Linux Filters

Practiced working with Linux filters and commands for searching and processing text.

- `grep` - Search for matching text
- `grep -i` - Search without case sensitivity
- `grep -iR` - Recursively search directories without case sensitivity
- `sed` - Process and modify text streams
- `awk` - Extract and process fields from text
- `head` - Display the beginning of a file
- `tail` - Display the end of a file
- `less` - View files interactively
- `more` - View files page by page

I practiced these commands using real Linux system files and directories.

### Redirection

Practiced redirecting command output using:

- `>` - Redirect output and overwrite a file
- `>>` - Redirect output and append to a file

### Pipes

Practiced using the pipe operator:

```bash
ls /etc | grep ssh
```

A pipe sends the output of one command to another command for further processing.

### Finding Files

Practiced searching the Linux filesystem using:

- `find` - Search the filesystem directly
- `locate` - Search using the locate database
- `updatedb` - Update the database used by `locate`

Example:

```bash
find /etc -name "*.conf"
```

I also practiced combining commands with pipes to filter search results.

## Hands-on Practice

All of these topics were practiced inside Linux virtual machines created using Vagrant.

The goal is to understand the commands by actually using them, troubleshooting errors and verifying the results.

## Learning Approach

```text
Learn
  ↓
Practice
  ↓
Make mistakes
  ↓
Troubleshoot
  ↓
Understand
  ↓
Document
```

## Progress

This README will be updated as I continue learning and practicing Linux.
