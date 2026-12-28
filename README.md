# **OverTheWire: Bandit Linux Command Notes**
# https://overthewire.org/wargames/bandit/bandit0.html

## **Level 0 – Login to Bandit**

**Command:**

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

- `ssh`: Connects to a remote machine securely using SSH.
- `bandit0`: Username of the account.
- `bandit.labs.overthewire.org`: Remote server hostname.
- `-p 2220`: Specifies the SSH port.

## **Level 0 → Level 1**

**Command:**

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

\- Connects to the remote server using the `bandit1` account.

## **Level 1 → Level 2**

**Commands:**

```bash
find /home -type f -name "-"
```

- `find`: Searches for files and directories.
- `/home`: Starting search directory.
- `-type f`: Searches only for regular files.
- `-name "-"`: Finds files named `-`.

```bash
cat /home/bandit1/-
```

- `cat`: Displays the contents of a file.
- The full path specifies the file named `-`.

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

\- Connects using the `bandit2` account.

## **Level 2 → Level 3**

**Commands:**

```bash
find /home -type f -name "--spaces in this filename--"
```

\- Searches `/home` for a regular file with the exact specified name.

```bash
cat "/home/bandit2/--spaces in this filename--"
```

- Displays file contents.
- Double quotes allow filenames containing spaces to be treated as one argument.

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

\- Connects using the `bandit3` account.

## **Level 3 → Level 4**

**Commands:**

```bash
find /home -type d -name "inhere"
```

- Searches `/home` for a directory named `inhere`.
- `-type d`: Searches only for directories.

```bash
ls -la
```

- `ls`: Lists directory contents.
- `-l`: Displays detailed information, including permissions and ownership.
- `-a`: Includes hidden files (files beginning with `.`).

```bash
cat ./
```

\- `./` represents the current directory. However, `cat` cannot display a directory's contents.

```bash
cat .
```

\- Also refers to the current directory; `cat` cannot read a directory directly.

**SSH connection:**

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

## **Level 4 → Level 5**

**Command:**

```bash
file ./*
```

- `file`: Identifies the type of a file based on its contents.
- `./*`: Applies the command to all non-hidden entries in the current directory.

**SSH connection:**

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

## **Level 5 → Level 6**

**Commands:**

```bash
find . -size 1033c -ls
```

- Searches the current directory and its subdirectories for files of exactly 1033 bytes.
- `.`: Current directory.
- `-size 1033c`: File size of 1033 bytes (`c` = bytes).
- `-ls`: Displays detailed file information.

**Size units:**

- `c` = bytes
- `k` = kilobytes
- `M` = megabytes
- `G` = gigabytes

```bash
cat ./maybehere07/.file2
```

- Displays the contents of `.file2`.
- The `.` at the beginning of the filename indicates that it is hidden.

**SSH connection:**

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

## **Level 6 → Level 7**

**Commands:**

```bash
find / -type f -user bandit7 -group bandit6 -readable 2>/dev/null
```

- Searches the entire filesystem (`/`) for regular files.
- `-type f`: Only regular files.
- `-user bandit7`: Files owned by user `bandit7`.
- `-group bandit6`: Files belonging to group `bandit6`.
- `-readable`: Files readable by the current user.
- `2>/dev/null`: Redirects error messages (standard error, file descriptor 2) to `/dev/null`, hiding them.

```bash
cat /var/lib/dpkg/info/bandit7.password
```

\- Displays the contents of the specified password file.

```bash
ls -la /var/lib/dpkg/info/bandit7.password
```

\- Displays detailed information about the file, including its permissions, ownership and size.

**SSH connection:**

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

## **Level 7 → Level 8**

*Commands not added yet.*

## **Quick Command Revision**

| Command       | Purpose                           |
| ------------- | --------------------------------- |
| `ssh`         | Connect to a remote machine       |
| `find`        | Search for files and directories  |
| `cat`         | Display file contents             |
| `ls`          | List directory contents           |
| `file`        | Identify file types               |
| `-type f`     | Search regular files              |
| `-type d`     | Search directories                |
| `-name`       | Search by filename                |
| `-size`       | Search by file size               |
| `-user`       | Filter by file owner              |
| `-group`      | Filter by group                   |
| `-readable`   | Find readable files               |
| `-ls`         | Display detailed file information |
| `2>/dev/null` | Suppress error messages           |
| `./`          | Refer to the current directory    |
| `-a`          | Include hidden entries            |
| `-l`          | Show detailed listing             |

**Note:** I've kept the descriptions brief and corrected the explanation of `cat .` and `cat ./`: both refer to the current directory, but neither displays its contents. Use `ls -la` for that.