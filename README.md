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

# Level 12 → Level 13

The password for the next level is stored in the file **data.txt**, which is a hexdump of a file that has been repeatedly compressed.

For this level, it may be useful to create a directory under `/tmp` in which you can work. Use `mkdir` with a hard-to-guess directory name, or better, use `mktemp -d`. Then copy the data file using `cp`, and rename it using `mv`.

## 2. Commands and Explanations

### Command 1: Create a temporary directory

```
mktemp -d
```

**Explanation:**

- `mktemp` – Creates a temporary file or directory with a unique name.
- `-d` – Creates a directory instead of a file.

```
cd /tmp/tmp.xxxxxx
```

- `cd` – Changes the current working directory.
- `/tmp/tmp.xxxxxx` – The temporary directory created by `mktemp -d` (use your actual directory name).

### Command 2: Copy and rename the file

```
cp ~/data.txt .
mv data.txt data
```

**Explanation:**

- `cp` – Copies a file or directory.
- `~/data.txt` – Source file located in the home directory.
- `.` – Represents the current directory, which is the destination.
- `mv` – Moves or renames a file.
- `mv data.txt data` – Renames `data.txt` to `data`.

### Command 3: Reverse a hexdump

```
xxd -r data > data
```

**Explanation:**

- `xxd` – Creates a hexadecimal representation of a file.
- `-r` – Reverses a hexdump, converting hexadecimal data back into binary.
- `>` – Redirects command output into a file.

**General syntax:**

```
xxd -r hexdump_file > output_file
```

### Command 4: Identify the file format

```
file data
```

**Explanation:**

- `file` – Identifies the type and format of a file by examining its contents.
- It helps determine which decompression or extraction command to use.

### Command 5: Decompress a GZIP file

```
mv data data.gz
gzip -d data.gz
```

**Explanation:**

- `mv data data.gz` – Renames the file with a `.gz` extension.
- `gzip` – Compresses or decompresses files using the GZIP format.
- `-d` – Decompresses the file.
- The decompressed output is normally saved without the `.gz` extension.

**General syntax:**

```
gzip -d filename.gz
```

### Command 6: Decompress a BZIP2 file

```
bzip2 -d data6.bin
```

**Explanation:**

- `bzip2` – Compresses or decompresses files using the BZIP2 format.
- `-d` – Decompresses the file.
- If the filename does not have the `.bz2` extension, the decompressed output is normally saved with `.out` appended.

Example:

```
bzip2 -d data6.bin
```

Output:

```
data6.bin.out
```

**General syntax:**

```
bzip2 -d filename.bz2
```

### Command 7: Extract a TAR archive

```
tar -xf data5.bin
```

**Explanation:**

- `tar` – Used to create and extract archive files.
- `-x` – Extract files from an archive.
- `-f` – Specifies the archive filename.

**General syntax:**

```
tar -xf filename
```

### Command 8: Repeat identification and decompression

First, identify the file:

```
file data
```

Depending on the identified format, use the appropriate command:

| File format | Command                 |
| ----------- | ----------------------- |
| GZIP        | `gzip -d filename.gz`   |
| BZIP2       | `bzip2 -d filename.bz2` |
| TAR         | `tar -xf filename`      |

Repeat this process until the file format is identified as ASCII text.

### Command 9: Display the final password

```
cat data8
```

**Explanation:**

- `cat` – Displays the contents of a file in the terminal.
- `data8` – The final decompressed file containing the password.

## 3. Important Commands to Remember

| Command     | Purpose                                     |
| ----------- | ------------------------------------------- |
| `mktemp -d` | Create a uniquely named temporary directory |
| `cd`        | Change the current directory                |
| `cp`        | Copy files                                  |
| `mv`        | Rename or move files                        |
| `xxd -r`    | Reverse a hexdump into binary data          |
| `file`      | Identify the file format                    |
| `gzip -d`   | Decompress GZIP files                       |
| `bzip2 -d`  | Decompress BZIP2 files                      |
| `tar -xf`   | Extract TAR archives                        |
| `cat`       | Display file contents                       |

## 4. Main Technique

The main technique in this level is to repeatedly:

1. Identify the file format using `file`.
2. Select the appropriate decompression or extraction command.
3. Repeat until the final file is readable ASCII text.

**Important:** The filename extension does not necessarily indicate the actual file format. Always use `file` to identify the format before choosing the appropriate command.

Correct the in-place hexdump commandClarify the changing filenames between steps

---

# Bandit Level 13 → Level 14

The password for the next level is not stored in a regular text file. Instead, the home directory contains a private SSH key that can be used to log into the next level.

## 2. Copy the private SSH key to the local machine

**Run this command on your local machine:**

```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private /home/neet
```

**Explanation:**

- `scp` – Securely copies files between remote and local machines using SSH.
- `-P 2220` – Specifies the SSH port of the remote server.
- `bandit13@bandit.labs.overthewire.org` – Remote username and hostname.
- `/home/bandit13/sshkey.private` – Location of the private SSH key on the remote machine.
- `/home/neet` – Destination directory on the local machine.

Enter the password obtained from Level 12 → Level 13 when prompted.

## 3. Check the private key permissions

```bash
ls -l sshkey.private
```

Example output:

```text
-rw-r----- 1 neet neet 2602 Dec 31 14:45 sshkey.private
```

**Explanation:**

The permission `640` means:

- Owner (`rw-`) – Read and write permissions.
- Group (`r--`) – Read permission.
- Others (`---`) – No permissions.

**SSH requires private keys to have restricted permissions. Allowing group members to read the private key is considered insecure.**

This can produce the following warning:

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
```

## 4. Change the private key permissions

```bash
chmod 600 sshkey.private
```

**Explanation:**

- `chmod` – Changes file permissions.
- `600` – Gives read and write permissions only to the owner.

Permission breakdown:

| Owner | Group | Others |
|---|---|---|
| Read + Write | No permissions | No permissions |
| `rw-` | `---` | `---` |

This ensures that only the owner can access the private key.

## 5. SSH into Level 14 using the private key

```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

**Explanation:**

- `ssh` – Establishes a secure connection to a remote machine.
- `-i sshkey.private` – Specifies the private SSH key used for authentication.
- `bandit14` – Username of the next level.
- `-p 2220` – Specifies the SSH port.

Unlike password authentication, SSH uses the private key to authenticate the connection.

## 6. Retrieve the password for Level 14

Once logged into Level 14, execute:

```bash
cat /etc/bandit_pass/bandit14
```

**Explanation:**

- `cat` – Displays the contents of a file.
- `/etc/bandit_pass/bandit14` – Contains the password for Bandit Level 14.

The displayed output is the password for the next level.

## 7. Important Commands to Remember

| Command | Purpose |
|---|---|
| `scp -P` | Copy files securely between local and remote machines using a specified port |
| `ls -l` | Display file permissions and ownership |
| `chmod 600` | Give read/write permissions only to the owner |
| `ssh -i` | Authenticate using a specified private SSH key |
| `cat` | Display file contents |

## 8. References

- https://wiki.ubuntu.com/SSH/Transfer_files
- https://wiki.ubuntu.com/SSH/OpenSSH/Keys

---

# Bandit Level 14 → Level 15

The password for the next level can be retrieved by submitting the password of the current level to port **30000** on **localhost**.

## 2. Retrieve the password using Netcat

**Command:**

```
nc localhost 30000
```

Enter the current level's password:

```
xxxxxxxxxxxxxxxxx
```

**Output:**

```
Correct!
xxxxxxxxxxxxxxxxx
```

The second password is the password for Level 15.

## 3. Netcat (`nc`) – Quick Explanation

`nc` stands for **Netcat**. It is a networking utility that can establish connections and send or receive data over TCP or UDP.

It can operate in two main modes:

| Mode              | Purpose                                               |
| ----------------- | ----------------------------------------------------- |
| Listener (server) | Waits for incoming connections on a local port.       |
| Client            | Connects to a remote IP address or hostname and port. |

### Listener example

```
nc -l 5000
```

- `nc` – Start Netcat.
- `-l` – Listen for incoming connections.
- `5000` – Local port to listen on.

Netcat waits for an incoming connection.

### Client example

```
nc 127.0.0.1 5000
```

- `127.0.0.1` – Destination IP address (localhost).
- `5000` – Destination port.

Netcat connects to the listening process.

Both sides can now send and receive data.

## 4. TCP vs UDP in Netcat

Netcat supports both TCP and UDP communication.

| TCP                                                       | UDP                                            |
| --------------------------------------------------------- | ---------------------------------------------- |
| Connection-oriented                                       | Connectionless                                 |
| Establishes a connection before application data transfer | Sends datagrams without a TCP-style connection |
| Reliable and ordered delivery                             | No built-in guarantee of delivery or ordering  |
| Default protocol in typical Netcat usage                  | Requires `-u`                                  |

**TCP example:**

```
nc localhost 5000
```

**UDP example:**

```
nc -u localhost 5000
```

Here, `-u` tells Netcat to use UDP instead of TCP.

## 5. What is happening in this Bandit level?

```
nc localhost 30000
```

Conceptually:

```
Your Bandit shell
       |
       v
   Netcat client
       |
       v
 localhost:30000
       |
       v
 Remote service listening on port 30000
       |
       v
 Submit current password
       |
       v
 Server validates password
       |
       v
 Returns next level password
```

**Important distinction:**

- `localhost` means the same machine on which the command is running.
- `30000` is the destination port.
- In this exercise, Netcat acts as a **client**
- The Bandit service is already listening on port 30000.
- Using loopback interface ip 127.0.0.1 the Netcat client connects to the destination port 30000 that was already binded to the machine (as it was already listening on that port)

When Netcat initiates the connection, the operating system automatically assigns it an available ephemeral source port.

```
Client (Netcat)                 Server (Bandit service)

127.0.0.1:45000  ------------>  127.0.0.1:30000
       Source port                 Destination port
```

The port 45000 is just an illustrative example.
Notice that both endpoints have the same IP address, but different ports.

**A client does not have to run on a different physical machine from the server.**
**You can have two separate processes on the same Linux machine communicating through TCP/IP using the loopback interface.**

## 6. SSH into Level 15 using the password

```bash
ssh bandit15@bandit.labs.overthewire.org -p 2220
```

---

# Bandit Level 15 → Level 16

The password for the next level can be retrieved by submitting the password of the current level to port **30001** on **localhost**, using an SSL/TLS encrypted connection.

## 2. Retrieve the password using Ncat

**Command:**

```bash
ncat --ssl localhost 30001
```

Enter the current level's password:

```text
xxxxxxxxxxxxxxxx
```

**Output:**

```text
Correct!
xxxxxxxxxxxxxxxx
```

The second password is the password for Level 16.

## 3. Ncat (`ncat`) – Quick Explanation

`ncat` is a networking utility similar to Netcat (`nc`). It can establish network connections and send or receive data.

**Command breakdown:**

- `ncat` – Start Ncat.
- `--ssl` – Establish an SSL/TLS encrypted connection.
- `localhost` – Connect to the same machine.
- `30001` – Destination port.

### What is SSL/TLS?

SSL/TLS provides encryption for communication between a client and a server.

Unlike a normal TCP connection, TLS adds an encryption layer on top of TCP.

**Normal TCP connection:**

```text
Client  <------ TCP ------>  Server
             Plain data
```

**TCP + TLS connection:**

```text
Client  <------ TCP ------>  Server
          TLS encryption
          Encrypted data
```

TLS provides:

- **Encryption** – Protects data from being read by unauthorized parties.
- **Authentication** – Helps verify the server's identity using certificates.
- **Integrity** – Detects unauthorized modifications to transmitted data.

## 4. Important Difference: nc vs ncat --ssl

| Command | Purpose |
|---|---|
| `nc localhost 30000` | Establish a normal TCP connection |
| `ncat --ssl localhost 30001` | Establish a TLS-encrypted connection |

**Key takeaway:** Level 14 used a normal TCP connection, whereas Level 15 requires a TLS-encrypted connection. The `--ssl` option enables TLS support in Ncat.

---

# Bandit Level 16 → Level 17

## 1. Question / Task

The credentials for the next level can be retrieved by submitting the password of the current level to a port on **localhost in the range 31000 to 32000**.

First, find out which of these ports have a server listening on them. Then find out which of those speak SSL/TLS and which don't.

There is only one server that will give the next credentials. The others will simply send back to you whatever you send to them.

## 2. Find open ports using Nmap (Port discovery)

**Command:**

```bash
nmap -p 31000-32000 --open localhost
```

**Explanation:**

- `nmap` – Network scanning tool used to discover hosts, ports and services.
- `-p 31000-32000` – Scan ports between 31000 and 32000.
- `--open` – Display only ports that are open.
- `localhost` – Scan the local machine.

**Output:**

```text
PORT      STATE SERVICE
31046/tcp open  unknown
31518/tcp open  unknown
31691/tcp open  unknown
31790/tcp open  unknown
31960/tcp open  unknown
```

This identifies five open TCP ports.

**What does OPEN mean in Nmap?**

Nmap sends network probes to the target ports and analyses the responses.

- `open` – Nmap found that a service is accepting TCP connections on that port.
- `closed` – The target is reachable, but no service is accepting connections on that port.
- `filtered` – Nmap cannot determine the port state because packets are being blocked or filtered.

Important: Nmap identifies port states externally through network communication. It does not directly inspect the operating system's internal socket table.

## 3. Identify running services and SSL/TLS using Nmap

Now that we know which ports are open, we can use Nmap's service/version detection to identify what is running on them.

**Command:**

```bash
nmap -sV -p 31046,31518,31691,31790,31960 localhost
```

**Explanation:**

- `-sV` – Enables service and version detection.
- `-p` – Specifies the ports to scan.
- Port numbers – The five previously discovered open ports.
- `localhost` – Target machine.

**Output:**

```text
PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
```

**Understanding the output:**

| Port | Service | Meaning |
|---|---|---|
| 31046 | echo | Echo service without detected TLS |
| 31518 | ssl/echo | TLS-encrypted echo service |
| 31691 | echo | Echo service without detected TLS |
| 31790 | ssl/unknown | TLS detected, application service unidentified |
| 31960 | echo | Echo service without detected TLS |

**Important observations:**

1. `echo` – The service sends back the data received from the client.
2. `ssl/echo` – The echo service communicates through SSL/TLS.
3. `ssl/unknown` – Nmap detects SSL/TLS, but cannot identify the application-level service.

Port `31790` is particularly interesting because it supports SSL/TLS but does not behave like a regular echo service.

## 4. Verify socket states using Linux `ss`

Now we want to understand the internal socket state of these ports.

We can use the Linux `ss` command to inspect TCP sockets.

**Command:**

```bash
ss -tlnp '( sport = :31046 or sport = :31518 or sport = :31691 or sport = :31790 or sport = :31960 )'
```

**Explanation:**

| Option | Meaning |
|---|---|
| `ss` | Displays socket information |
| `-t` | Show TCP sockets |
| `-l` | Show listening sockets |
| `-n` | Display numerical addresses and ports |
| `-p` | Show associated processes where permitted |
| `sport` | Filter using the local/source port |

**Expected output in our Bandit environment:**

```text
State  Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
```

No matching sockets are displayed.

### Why does `ss` show no output?

Bandit runs our login session inside an isolated container (sandbox).

Think of it this way:

```text
             Main Host
    ┌───────────────────────────┐
    │                           │
    │  Bandit challenge servers │
    │  Ports: 31046, 31518...   │
    │                           │
    │  ┌─────────────────────┐  │
    │  │  Your container     │  │
    │  │                     │  │
    │  │  Your SSH session   │  │
    │  │  ss command         │  │
    │  │                     │  │
    │  └─────────────────────┘  │
    │                           │
    └───────────────────────────┘
```

- `ss` inspects sockets visible inside your container's network namespace.
- The challenge services run outside your isolated container.
- Therefore, `ss` cannot see their listening sockets.

**Remember:**

- Nmap → Tests ports externally through network probes.
- `ss` → Inspects sockets internally within the visible network namespace.

An empty `ss` result does not mean the ports are closed.

## 5. TCP Socket States – Quick Reference

A socket state describes the current stage of a TCP connection.

| State | Brief explanation |
|---|---|
| `LISTEN` | Server is waiting for incoming connections. |
| `SYN_SENT` | Client has sent a connection request. |
| `SYN_RECEIVED` | Server has received the connection request and is responding. |
| `ESTABLISHED` | Connection is established; both sides can exchange data. |
| `FIN_WAIT_1` | Connection termination has been initiated. |
| `FIN_WAIT_2` | Waiting for the other side to close its connection. |
| `CLOSE_WAIT` | Received a termination request; waiting for the local application to close. |
| `LAST_ACK` | Waiting for acknowledgement of the final FIN. |
| `TIME_WAIT` | Waiting before the connection is fully closed. |
| `CLOSED` | No active connection exists. |

### Listener vs Client states

**Server (Listener):**

- `LISTEN` → Waits for incoming connections.
- `SYN_RECEIVED` → Processes an incoming connection request.
- `ESTABLISHED` → Connection accepted; data can be exchanged.

**Client:**

- `CLOSED` → No connection yet.
- `SYN_SENT` → Attempts to connect to the server.
- `ESTABLISHED` → Connection established; data can be exchanged.

### TCP connectivity diagram

Example: Server listens on port 5000 and client connects to it.

```text
SERVER (Listener)                 CLIENT
      |                              |
      | LISTEN                       | CLOSED
      |                              |
      | <---------- SYN -------------| SYN_SENT
      |                              |
      | SYN_RECEIVED                 |
      | ---------- SYN-ACK --------->|
      |                              |
      | <----------- ACK ------------|
      |                              |
      | ESTABLISHED                  | ESTABLISHED
      |                              |
      | <========= DATA ==========>  |
      |                              |
```

**Important socket programming functions:**

| Function | Purpose |
|---|---|
| `socket()` | Creates a socket. |
| `bind()` | Associates a socket with a local IP address and port. |
| `listen()` | Puts a TCP socket into listening mode. |
| `accept()` | Accepts an incoming client connection. |
| `connect()` | Initiates a connection from the client. |
| `send()` / `recv()` | Sends and receives data. |

The server's original listening socket remains available to accept other clients. Once a client connects, the server gets a separate connected socket for communicating with that client.

## 6. Identify the correct SSL/TLS-enabled port

Now we know:

1. Five ports are open.
2. Some services use SSL/TLS.
3. Several services are echo services.
4. We need to find the one service that returns the next credentials rather than echoing our input.

### Test port 31518

**Command:**

```bash
ncat --ssl localhost 31518
```

Enter the current level's password:

```text
xxxxxxxxxxxxxxxxxxxxxxxxx
```

**Output:**

```text
xxxxxxxxxxxxxxxxxxxxxxxxx
```

The server simply returns the same password we submitted.

This is an echo service, not the correct server.

### Test port 31790

**Command:**

```bash
ncat --ssl localhost 31790
```

Enter the current level's password:

```text
xxxxxxxxxxxxxxxxxxxxxxxxxxx
```

**Output:**

```text
Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
-----END OPENSSH PRIVATE KEY-----
```

This server returns an OpenSSH private key instead of echoing our input.

**We have found the correct port: 31790.**

## 7. Understanding the Ncat command

```bash
ncat --ssl localhost 31790
```

- `ncat` – Network communication utility.
- `--ssl` – Establishes an SSL/TLS encrypted connection.
- `localhost` – Destination machine.
- `31790` – Destination port.

In this exercise, Ncat acts as a **client**, connecting to a service that is already listening on the destination port.

The connection looks like this:

```text
Your Bandit session
       |
       v
 Ncat client
       |
       | TCP + TLS
       |
       v
 localhost:31790
       |
       v
 Bandit challenge server
       |
       v
 Validates current password
       |
       v
 Returns SSH private key
```

## 8. Main Technique to Remember

The main technique in this level is to identify the correct service through multiple stages:

1. **Port discovery:** Use `nmap -p` to find open ports.
2. **Service identification:** Use `nmap -sV` to identify services and SSL/TLS support.
3. **Socket inspection:** Use `ss` to understand internal TCP socket states, remembering that container isolation can hide external sockets.
4. **Connection testing:** Use `ncat --ssl` to connect to TLS-enabled ports.
5. **Credential retrieval:** Submit the current password and identify the service that returns the SSH private key.

**Key takeaway:** An open port does not automatically tell you what application is running behind it. You need to identify the service, understand its communication protocol, and test its behaviour.

## 9. Reference
- https://www.youtube.com/watch?v=XTVTlEhGS6w
---

# **Directory Permissions vs. File Permissions**

### **1. Regular file**

Permissions control what you can do with the file itself.

- `r` → Read file contents.
- `w` → Modify file contents.
- `x` → Execute the file.

### **2. Directory**

Permissions control what you can do with the directory and its entries.

- `r` → List filenames inside the directory.
- `w` → Create, delete and rename entries.
- `x` → Traverse the directory and access entries (provided other permissions allow it).

### **3. Example**

```plaintext
d rwx r-x r-x
│  │   │   │
│  │   │   └── Others
│  │   └────── Group
│  └────────── Owner
└───────────── Directory
```

This means:

| Permission    | Owner | Group | Others |
| ------------- | ----- | ----- | ------ |
| Read (`r`)    | Yes   | Yes   | Yes    |
| Write (`w`)   | Yes   | No    | No     |
| Execute (`x`) | Yes   | Yes   | Yes    |

**Important:** For directories, `x` means permission to traverse the directory, not execute it like a regular file.

**Practical example:**

```bash
mkdir test
chmod 755 test
```

With `755` permissions:

- **Owner** can list, create, delete and access entries.
- **Group** can list and access entries, but cannot create or delete entries.
- **Others** can list and access entries, but cannot create or delete entries.
