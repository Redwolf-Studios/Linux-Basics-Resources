# chmod — Change File Permissions

**Command:** `chmod`  
**Category:** File Permissions  
**Difficulty:** Beginner  
**Project:** RedWolf Studios — Linux Basics

---

## Overview

The `chmod` command stands for **Change Mode**.

It is used to modify the permissions assigned to files and directories in Linux.

Linux uses a permission system to determine which users can read, write, or execute files and access directories.

The chmod command allows users to control these permissions.

## Basic Syntax

```bash
chmod [options] permissions file
```

| Component | Description |
|---|---|
| chmod | Command used to modify permissions |
| options | Optional command flags |
| permissions | Permissions to assign |
| file | Target file or directory |

## 1. Understanding Linux Permissions

Linux permissions are divided into three categories.

| Category | Symbol | Description |
|---|---|---|
| User | u | Owner of the file |
| Group | g | Users belonging to the file's group |
| Others | o | Everyone else |
| All | a | User, group, and others |

Each category can have three basic permissions.

| Permission | Symbol | Description |
|---|---|---|
| Read | r | Allows reading file contents |
| Write | w | Allows modifying file contents |
| Execute | x | Allows executing a file or traversing a directory |

### Viewing Permissions

Use `ls -l` to display file permissions.

```bash
ls -l
```

Example output:

```text
-rwxr-xr-- 1 user user 120 Dec 04 12:00 script.sh
```

Breaking down the permission string:

```text
- rwx r-x r--
  |   |   |
  |   |   +--- Others
  |   +------- Group
  +----------- User
```

The first character identifies the file type.

| Character | File Type |
|---|---|
| - | Regular file |
| d | Directory |
| l | Symbolic link |

## 2. Symbolic Permissions

Symbolic permissions use letters and operators to change individual permissions.

### Operators

| Symbol | Description |
|---|---|
| + | Add permission |
| - | Remove permission |
| = | Set exact permission |

### Examples

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Remove write permission from the group:

```bash
chmod g-w document.txt
```

Add read permission for others:

```bash
chmod o+r document.txt
```

Give everyone read permission:

```bash
chmod a+r document.txt
```

Set exact permissions:

```bash
chmod u=rwx,g=rx,o=r script.sh
```

Symbolic permissions are useful when you only want to modify specific permissions without replacing the entire permission set.

## 3. Numeric Permissions

Linux also supports numerical permissions.

Each permission has a numerical value.

| Permission | Value |
|---|---:|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

These values are added together to produce a permission number.

| Number | Permissions |
|---|---|
| 0 | No permissions |
| 1 | Execute |
| 2 | Write |
| 3 | Write + Execute |
| 4 | Read |
| 5 | Read + Execute |
| 6 | Read + Write |
| 7 | Read + Write + Execute |

### Understanding Three-Digit Permissions

A numeric permission normally contains three digits.

```bash
chmod 755 script.sh
```

The digits represent:

- First digit: User / Owner
- Second digit: Group
- Third digit: Others

For 755:

| Category | Number | Permissions |
|---|---:|---|
| Owner | 7 | Read, Write, Execute |
| Group | 5 | Read, Execute |
| Others | 5 | Read, Execute |

### Common Permission Combinations

| Number | Description | Typical Use |
|---|---|---|
| 644 | Owner reads/writes; others read | Documents |
| 755 | Owner has full permissions; others read/execute | Scripts |
| 700 | Owner has full permissions only | Private directories |
| 600 | Owner reads/writes only | Private files |
| 777 | Everyone has full permissions | Generally avoid |

### Examples

Set a document to 644:

```bash
chmod 644 document.txt
```

Make a script executable:

```bash
chmod 755 script.sh
```

Restrict access to a private file:

```bash
chmod 600 private.txt
```

Restrict a directory to its owner:

```bash
chmod 700 private-folder
```

## 4. Directory Permissions

Permissions behave slightly differently when applied to directories.

| Permission | Directory Behavior |
|---|---|
| Read (r) | Allows listing directory contents |
| Write (w) | Allows creating, deleting, and renaming entries |
| Execute (x) | Allows entering and traversing the directory |

Directory write permission normally works together with execute permission.

For example:

```bash
chmod 700 private-folder
```

This gives the owner full access while removing permissions for the group and others.

## 5. Recursive Permissions

The `-R` option applies permission changes recursively.

Example:

```bash
chmod -R 755 my-directory
```

This applies the permission change to the directory and its contents.

**WARNING:** Recursive permission changes should be used carefully. Files and directories do not necessarily require the same permissions.

For example, applying execute permission to every document inside a directory is usually unnecessary.

## 6. Useful Options

| Option | Description |
|---|---|
| -R | Apply changes recursively |
| -c | Report when a permission change is made |
| -v | Display information about processed files |

Examples:

```bash
chmod -v 644 document.txt
```

Display information about the permission change.

```bash
chmod -c 755 script.sh
```

Report when a permission change occurs.

## 7. Verifying Permissions

After changing permissions, you can verify the results using several commands.

Display permissions:

```bash
ls -l
```

Display permissions for a directory itself:

```bash
ls -ld private-folder
```

Display detailed file information:

```bash
stat script.sh
```

The `stat` command provides additional information about a file, including its permissions.

## 8. Important Notes

- chmod changes permissions, not file ownership.
- You normally do not need sudo to change permissions on files you own.
- sudo may be required to change permissions on files owned by another user or a privileged account.
- Symbolic and numeric permissions accomplish the same basic task.
- Avoid using 777 unless there is a specific, justified reason.
- Always verify permissions after making changes.
- Be especially careful when using recursive permission changes.

## 9. LinuxPlayground Practical Exercise

The LinuxPlayground chmod exercise provides a safe environment for practicing file permissions.

The demonstration creates a test directory containing example files and a private subdirectory.

It then demonstrates:

1. Viewing initial permissions.
2. Adding execute permissions using symbolic notation.
3. Removing permissions using symbolic notation.
4. Setting permissions using numeric notation.
5. Executing a script.
6. Restricting access to a directory.
7. Restricting access to a private file.
8. Viewing the final permissions.

### Running the Exercise

Navigate to the permissions directory:

```bash
cd ~/LinuxPlayground/02-permissions
```

Run the demonstration:

```bash
bash chmod-lab.sh
```

The script creates a `chmod-test` directory in the current working directory.

It will refuse to overwrite an existing test directory.

### Cleanup

After completing the exercise, remove the test directory:

```bash
rm -r chmod-test
```

Only run this cleanup command from the expected LinuxPlayground location.

## Summary

The `chmod` command is an essential Linux command for managing file and directory permissions.

Understanding symbolic and numeric permissions helps users control access to their files, protect important data, and manage executable scripts.

Learning how permissions work is an important step toward understanding Linux administration and system security.

---

**RedWolf Studios — Linux Basics**  
Learn Linux. Experiment. Build. Repeat.
