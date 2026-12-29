# OverTheWire Bandit – Linux Notes

## Level 0

**Command(s):**
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

---

## Level 0 → Level 1

**Command:**
```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

---

## Level 1 → Level 2

**Commands used:**
```bash
find /home -type f -name "-"
cat /home/bandit1/-
```

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```



---

## Level 2 → Level 3

**Commands used:**
```bash
find /home -type f -name "--spaces in this filename--"
cat "/home/bandit2/--spaces in this filename--"
```

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```



---

## Level 3 → Level 4

**Commands used:**
```bash
find /home -type d -name "inhere"
```
(To Find inhere directory in home directory)

```bash
ls -la
```

```bash
cat ./
```
(Absolute Path) and `cat .` (relative path, means current directory)



**SSH:**
```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

---

## Level 4 → Level 5

**Commands used:**
```bash
file ./*
```
(checks the file type of each file)

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

---

## Level 5 → Level 6

**Commands used:**
```bash
find . -size 1033c -ls
```

(This command shows the file size 1033bytes and lists their permissions

c-bytes, k-kilobytes, M-megabytes, G-gigabytes)

```bash
cat ./maybehere07/.file2
```

(Since file2 is a hidden file we can access it with .<hidden-file-name>)

```bash
ssh bandit6@bandit.labs.overthewire.org -p 2220
```

---

## level6 → level7

**Commands used:**
```bash
find / -type f -user bandit7 -group bandit6 -readable 2>/dev/null
```

- Chaining specific username and groupname
- `-readable` to find files with readable permissions.
- `2>/dev/null` silences error messages by redirecting standard error (2) into /dev/null

```bash
cat /var/lib/dpkg/info/bandit7.password
```

```bash
ls -la /var/lib/dpkg/info/bandit7.password
```

-> Finding permissions of the file bandit.password

```bash
ssh bandit7@bandit.labs.overthewire.org -p 2220
```

---

## level7 → level8

The password for the next level is stored in the file data.txt next to the word millionth

**Command 1:**
```bash
grep "millionth" /home/bandit7/data.txt --ignore-case
```

-> Use extended regexes (supports ?, +, {}, (), and |), in case-insensitive mode

**Command 2:**
```bash
grep "millionth" /home/bandit7/data.txt  --fixed-strings
```

-> Search for an exact string (disables regexes)

**SSH:**
```bash
ssh bandit8@bandit.labs.overthewire.org -p 2220
```

---

# Linux – Piping and Redirection

## 1. Standard Streams

Every Linux command has three standard streams:

- **STDIN (0):** Input received by a command.
- **STDOUT (1):** Normal output/results.
- **STDERR (2):** Error messages.

## 2. Redirection

Redirection sends command input/output to or from files.

| Operator | Purpose | Example |
|---|---|---|
| `>` | Redirect output (overwrite file) | `ls > files.txt` |
| `>>` | Append output to file | `date >> files.txt` |
| `<` | Take input from file | `wc -l < files.txt` |
| `2>` | Redirect errors to file | `ls xyz 2> errors.txt` |
| `2>&1` | Redirect errors to STDOUT's destination | `command > output.txt 2>&1` |

**Remember:**

- `>` = Overwrite
- `>>` = Append
- `<` = Input from file
- `2>` = Redirect errors
- `2>&1` = Redirect STDERR to STDOUT's current destination

## 3. Piping (|)

Connects two or more commands.

Sends the STDOUT of one command directly into the STDIN of another.

No intermediate file is required.

**Example:**
```bash
ls | grep ".txt"
```

**Meaning:** List files → Filter files containing .txt.

**Multiple commands:**
```bash
ls | head -3 | tail -1
```

**Meaning:** List files → Get first 3 lines → Display the last of those 3 lines.

## 4. Combining Piping and Redirection

```bash
ls | grep ".txt" > textfiles.txt
```

**Meaning:**

1. List files.
2. Filter .txt files.
3. Save results in textfiles.txt.

## 5. Useful Linux Administration Examples

**Find Nginx processes:**
```bash
ps aux | grep nginx
```

**Save disk usage information:**
```bash
df -h > disk_usage.txt
```

**Append SSH service logs to a file:**
```bash
journalctl -u ssh >> ssh_logs.txt
```

**Find configuration files and save error messages:**
```bash
find /etc -name "*.conf" 2> errors.txt
```

## 6. Key Difference

- **Redirection:** Command ↔ File
- **Piping:** Command ↔ Command

**Quick revision:**

- `>` saves output.
- `<` supplies input.
- `|` connects commands.
- `2>` captures errors.
- `>>` appends instead of overwriting.

---

## level8 → level9

The password for the next level is stored in the file data.txt and is the only line of text that occurs only once

**Command 1:**
```bash
find / -type f -name "data.txt" 2>/dev/null
```

**Command 2:**
```bash
sort /home/bandit8/data.txt | uniq
```

Display each line once

**Command 3:**
```bash
sort /home/bandit8/data.txt | uniq --unique --ignore-case
```
OR
```bash
sort /home/bandit8/data.txt | uniq -u -i
```

- Display only unique lines with case insensitivity

**Command 4:**
```bash
sort "$(find / -type f -name 'data.txt' -readable 2>/dev/null | sort -r | head -n 1)" | uniq -u -i
```

**Explanation:**

1. Find readable files named data.txt:
   ```bash
   find / -type f -name 'data.txt' -readable
   ```

2. Suppress error messages:
   ```bash
   2>/dev/null
   ```

3. Sort file paths in descending order:
   ```bash
   sort -r
   ```

4. Select the first result:
   ```bash
   head -n 1
   ```

5. Pass the selected file path to sort:
   ```bash
   $(...)
   ```

6. Sort the file contents:
   ```bash
   sort
   ```

7. Display lines occurring exactly once:
   ```bash
   uniq -u
   ```

**SSH:**
```bash
ssh bandit9@bandit.labs.overthewire.org -p 2220
```
---

## Level 9 → Level 10

The password for the next level is stored in the file data.txt in one of the few human-readable strings, preceded by several ‘=’ characters.

**Command:**

```bash
strings "$(find / -type f -name "data.txt" 2>/dev/null | grep '9')" | grep "===" -i
```

**Explanation:**

1. `find /` – Search the entire filesystem.
2. `-type f` – Search only for files.
3. `-name "data.txt"` – Find files named `data.txt`.
4. `2>/dev/null` – Suppress error messages.
5. `grep '9'` – Filter file paths containing `9`.
6. `$(...)` – Pass the resulting file path as an argument.
7. **`strings` – Extract human-readable strings from the file.**
8. `grep "===" -i` – Display lines containing `===`, ignoring case.

### **2. SSH into the next level**

```bash
ssh bandit10@bandit.labs.overthewire.org -p 2220
```

---

## Level 10 → Level 11

The password for the next level is stored in the file data.txt, which contains base64 encoded data

**Command:**

```bash
base64 --decode "$(find / -type f -name "data.txt" -readable 2>/dev/null | grep '10')"
```

**Explanation:**

1. `find /` – Search the entire filesystem.
2. `-type f` – Search only for files.
3. `-name "data.txt"` – Find files named `data.txt`.
4. `-readable` – Find only files that are readable.
5. `2>/dev/null` – Suppress error messages.
6. `grep '10'` – Filter file paths containing `10`.
7. `$(...)` – Pass the resulting file path as an argument.
8. `base64 --decode` – Decode the Base64-encoded contents of the file into readable text.

**General syntax – Decode a file:**

```bash
base64 --decode path/to/file
```

### 2. SSH into the next level

```bash
ssh bandit11@bandit.labs.overthewire.org -p 2220
```

---

# Level 11 → Level 12

The password for the next level is stored in the file **data.txt**, where all lowercase (a-z) and uppercase (A-Z) letters have been rotated by 13 positions.

**Command:**

```bash
cat "$(find / -type f -name "data.txt" -readable 2>/dev/null | grep '11')" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

### 3. Explanation – ROT13

- `tr` – Translates (replaces) characters from one set to another.
- `'A-Za-z'` – The original character set (uppercase A–Z followed by lowercase a–z).
- `'N-ZA-Mn-za-m'` – The replacement character set:
  - `N-ZA-M` – Maps uppercase A–Z to N–Z, A–M.
  - `n-za-m` – Maps lowercase a–z to n–z, a–m.

**What is ROT13?**

ROT13 rotates each letter by 13 positions in the alphabet.

Example:

| Original | Encoded |
|---|---|
| A | N |
| B | O |
| C | P |
| N | A |
| O | B |
| Z | M |
| a | n |
| b | o |

ROT13 is reversible: applying the same transformation again restores the original text.

### SSH into the next level

```bash
ssh bandit12@bandit.labs.overthewire.org -p 2220
```

---
