# Day 000 — The Linux Command Line: Exploring the System to Redirection

**Date:** 2026-06-18
**Book:** The Linux Command Line, 7th Edition — William Shotts
**Topics:** Exploring the System · File Manipulation · Wildcards · Hard & Symbolic Links · Working with Commands · I/O Redirection
**Phase:** Phase 1 — Linux fundamentals

---

## 1. Exploring the System

### pwd — Where am I?

```bash
pwd          # Print Working Directory — shows full absolute path
             # Example output: /home/kyalo
```

An **absolute path** starts from `/` (root) — it is the same regardless of where you are.
A **relative path** is measured from your current location — it changes depending on where you are.

---

### cd — Navigate the filesystem

```bash
cd                   # go to home directory (no argument = home)
cd ~                 # go to home directory (explicit)
cd /                 # go to root directory
cd ..                # go UP one level to parent directory
cd ../..             # go up two levels
cd -                 # go to PREVIOUS working directory (toggle)
cd /etc/apache2      # absolute path — go here from anywhere
cd logs              # relative path — go to 'logs' inside current directory
```

**The most useful shortcut:** `cd -` toggles between your current and last directory.
I used it constantly when working between two locations.

---

### ls — What is in here?

```bash
ls                   # list current directory
ls /etc              # list /etc without moving there
ls dir1 dir2         # list multiple directories at once
ls -l                # long format: permissions · links · owner · group · size · date · name
ls -a                # show ALL files including hidden (files starting with .)
ls -A                # like -a but hides . (current dir) and .. (parent dir)
ls -la               # most common combo: long format + show hidden files
ls -lh               # long format with human-readable sizes (KB, MB, GB)
ls -lt               # sort by modification time, newest first
ls -lS               # sort by file size, largest first
ls -lr               # reverse the current sort order
ls -ld /etc          # show info about the DIRECTORY ITSELF, not its contents
ls -F                # classify: appends / for dirs, * for executables, @ for symlinks
ls -li               # show inode numbers (used with links)
```

**Reading ls -l output:**
```
-rw-r--r-- 1 nicholas nicholas 4096 Jan 25 14:30 notes.txt
│          │ │         │        │    │             └── filename
│          │ │         │        │    └── last modified date and time
│          │ │         │        └── size in bytes
│          │ │         └── group name
│          │ └── owner name
│          └── number of hard links
└── permissions: type + owner(rwx) + group(rwx) + others(rwx)

Permission types:
  - = regular file
  d = directory
  l = symbolic link

rwx breakdown:
  r = read    (4)
  w = write   (2)
  x = execute (1)
  - = permission not set
```

---

### file — What type of content is this?

```bash
file notes.txt           # ASCII text
file /bin/bash           # ELF 64-bit LSB pie executable
file /etc/passwd         # ASCII text
file /usr/bin/python3    # symbolic link to python3.10
file image.png           # PNG image data
```

Linux does NOT rely on file extensions. A file called `.txt` can contain binary data.
`file` reads the actual content to determine what it really is.

**Security use:** identifying suspicious files disguised as something else.

---

### less — Read files one screen at a time

```bash
less /var/log/syslog                         # read a large log file
less /etc/apache2/apache2.conf               # read a config file
```

**Keyboard controls inside less:**
| Key | Action |
|-----|--------|
| `Space` or `f` | Next page |
| `b` | Previous page |
| `g` | Go to beginning |
| `G` | Go to end |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next match |
| `N` | Previous match |
| `q` | Quit |
| `h` | Help |

**Why less matters for my  security roles:** Log files like `/var/log/auth.log` can be hundreds of MB.
`less` reads them without loading the entire file into memory.

---

## 2. File Manipulation

### mkdir — Create directories

```bash
mkdir projects                        # create one directory
mkdir dir1 dir2 dir3                  # create multiple directories at once
mkdir -p projects/python/scripts      # create full nested path in one command
                                      # -p = parents: creates all missing parent directories
```

Without `-p`: `mkdir a/b/c` fails if `a/b` does not exist.
With `-p`: creates the entire path, no errors if directories already exist.

---

### cp — Copy files and directories

```bash
cp file1 file2               # copy file1 to file2 (OVERWRITES file2 silently)
cp file1 file2 dir1          # copy file1 and file2 into dir1
cp -r dir1 dir2              # copy dir1 and ALL contents recursively into dir2
cp -a dir1 dir2              # archive: recursive + preserve ALL attributes
                             # (permissions, timestamps, ownership) — use for backups
cp -i file1 file2            # interactive: ask before overwriting
cp -u file1 dir1             # update: only copy if source is NEWER than destination
cp -v file1 dir1             # verbose: display each file as it is copied
```

`cp` without `-i` silently overwrites the destination. Use `-i` when uncertain.

---

### mv — Move or rename

```bash
mv file1 file2               # rename file1 to file2
mv file1 dir1                # move file1 into dir1
mv dir1 dir2                 # move dir1 into dir2, or rename dir1 to dir2
mv -i file1 file2            # ask before overwriting file2
mv old.txt dir1/new.txt      # rename AND move in one command
```

---

### rm — Delete files and directories

```bash
rm file1                     # delete file1 silently (no confirmation)
rm -i file1                  # ask for confirmation before deleting
rm file1 file2 file3         # delete multiple files
rm -r dir1                   # delete dir1 and ALL its contents recursively
rm -rf dir1                  # force delete: no confirmation, no errors shown
```

**WARNING — I larned that rm -rf is the most dangerous command in Linux:**
- There is NO Recycle Bin in Linux
- There is NO undo for rm
- `rm -rf /` or `rm -rf /*` can destroy the entire system
- I have normalized to double-check my path before running rm -rf
- Use `rm -i` when you are not 100% certain

---

## 3. Wildcards (Globbing)

The shell expands wildcards BEFORE passing them to the command.
`ls *.txt` — the shell finds all matching filenames, then `ls` sees a list of them.

### Wildcard types

| Pattern | What it matches |
|---------|----------------|
| `*` | Any sequence of characters including none |
| `?` | Exactly ONE character |
| `[abc]` | Any ONE character from the set: a, b, or c |
| `[a-z]` | Any ONE character in the range |
| `[!abc]` or `[^abc]` | Any ONE character NOT in the set |
| `[[:class:]]` | Any character in a named POSIX class |

### POSIX character classes

| Class | Matches |
|-------|---------|
| `[[:alpha:]]` | Any letter (a-z, A-Z) |
| `[[:digit:]]` | Any digit (0-9) |
| `[[:alnum:]]` | Any letter or digit |
| `[[:upper:]]` | Any uppercase letter |
| `[[:lower:]]` | Any lowercase letter |
| `[[:space:]]` | Any whitespace character |

### Examples

```bash
ls *                         # all files
ls k*                        # files starting with k
ls k*.txt                    # files starting with k, ending with .txt
ls data???                   # "data" followed by exactly 3 characters
ls [abc]*                    # files starting with a, b, or c
ls backup.[0-9][0-9]         # "backup." followed by exactly 2 digits
ls [[:upper:]]*              # files starting with an uppercase letter
ls [![:digit:]]*             # files NOT starting with a digit
ls *[[:lower:]123]           # files ending with a lowercase letter or 1, 2, or 3

# Wildcards work with any command, not just ls:
cp *.txt backup/             # copy all .txt files to backup/
rm temp*                     # delete all files starting with "temp"
mv [0-9]* archive/           # move all files starting with a digit
```

---

## 4. Hard Links and Symbolic Links

### Inodes — the foundation of links

Every file has an **inode**: a data structure holding metadata (permissions, owner, size,
disk location) but NOT the filename. Directory entries map filenames to inode numbers.

```bash
ls -li          # -i shows inode number as first column
```

### Hard links

```bash
ln file1 hardlink1           # create a hard link to file1
```

- Both names point to the **same inode** — same actual data on disk
- Deleting one name does NOT delete the data
- Data is only deleted when ALL hard links are removed (link count reaches 0)
- Link count shown in `ls -l` (second column)
- Cannot cross filesystems (must be on the same partition)
- Cannot link to directories
- Looks identical to a regular file in ls output

### Symbolic (soft) links

```bash
ln -s file1 symlink1                  # create symbolic link pointing to file1
ln -s /etc/apache2 apache_conf        # symlink to a directory
```

- Points to the **path** of the target, not the inode
- Shown as `l` in `ls -l`: `symlink1 -> file1`
- Can cross filesystems
- Can link to directories
- If original is deleted, symlink **breaks** (dangling symlink — points to nothing)
- Used everywhere: `/etc/apache2/sites-enabled/` contains symlinks to `sites-available/`

```bash
ls -l /etc/apache2/sites-enabled/
# 000-default.conf -> ../sites-available/000-default.conf
```

---

## 5. Working with Commands

### type — What kind of command is this?

```bash
type ls              # ls is aliased to 'ls --color=auto'
type cd              # cd is a shell builtin
type python3         # python3 is /usr/bin/python3
type type            # type is a shell builtin
```

**Four kinds of commands:**
1. **Executable file** — binary in /bin, /usr/bin, etc.
2. **Shell builtin** — built into bash itself (cd, echo, type, help)
3. **Shell function** — defined in shell config files
4. **Alias** — user-defined shortcut

---

### Getting help

```bash
help cd                  # documentation for shell builtins
ls --help                # most commands support --help flag
man ls                   # full manual page
man 5 passwd             # manual section 5 (file formats)
apropos "copy files"     # search man page descriptions for a phrase
whatis ls                # one-line description of a command
info ls                  # GNU info pages (more detailed for some commands)
info coreutils           # info for all GNU core utilities
```

**man page sections:**
| # | Content |
|---|---------|
| 1 | User commands |
| 2 | Kernel system calls |
| 3 | C library functions |
| 5 | File formats |
| 8 | System administration commands |

**Inside man pages:** Space=next page, b=previous, /=search, n=next match, q=quit

---

### alias — Create command shortcuts

```bash
alias                            # list all current aliases
alias ll='ls -la'                # ll now runs: ls -la
alias la='ls -A'                 # la shows almost-all files
alias ..='cd ..'                 # .. navigates up one level
alias grep='grep --color=auto'   # grep now highlights matches
type ll                          # verify: ll is aliased to 'ls -la'
unalias ll                       # remove the ll alias
```

**Aliases only last for the current session.**
To make them permanent, add to `~/.bashrc`:

```bash
echo "alias ll='ls -la'" >> ~/.bashrc
echo "alias la='ls -A'"  >> ~/.bashrc
source ~/.bashrc                 # reload to apply changes immediately
```

---

## 6. I/O Redirection

### The three standard streams

Every process has three open streams from the moment it starts:

| Stream | Number | Default |
|--------|--------|---------|
| **stdin** | 0 | Keyboard |
| **stdout** | 1 | Terminal screen (normal output) |
| **stderr** | 2 | Terminal screen (error output) |

stdout and stderr both appear on screen by default — but they are **separate streams**.
This is why you can redirect errors independently from normal output.

---

### Redirecting stdout

```bash
ls /etc > output.txt             # redirect stdout to file (OVERWRITE)
echo "hello" > notes.txt         # creates file if not exists, overwrites if it does

ls /var >> output.txt            # redirect stdout (APPEND — adds to existing file)
echo "line 2" >> notes.txt

# Multiple commands to one file:
ls /etc > output.txt; ls /var >> output.txt

# Group commands — single redirect for the whole group:
{ ls /etc; ls /var; ls /tmp; } > combined.txt
```

---

### Redirecting stderr

```bash
ls /nonexistent 2> errors.txt          # redirect stderr (stream 2) to file
find / -name "*.conf" 2> /dev/null     # discard all error messages
```

**`/dev/null` — the black hole:**
Anything written to `/dev/null` is permanently discarded. No file is created.
Use it when you want to silence output you do not care about.

```bash
command 2> /dev/null               # run command, discard all errors
command > /dev/null                # run command, discard normal output
command &> /dev/null               # run command, discard EVERYTHING
```

---

### Redirecting both stdout and stderr

```bash
ls /etc /nonexistent &> all.txt        # modern syntax: both streams to one file

ls /etc /nonexistent > all.txt 2>&1    # older syntax: same effect
                                        # 2>&1 = send stderr to wherever stdout is going
                                        # ORDER MATTERS: > file must come before 2>&1

# Save stdout and stderr to SEPARATE files:
ls /etc /nonexistent > stdout.txt 2> stderr.txt
```

**Redirection quick reference:**
| Need | Command |
|------|---------|
| Save output to file | `command > file.txt` |
| Append output to file | `command >> file.txt` |
| Discard errors | `command 2> /dev/null` |
| Save errors to file | `command 2> errors.txt` |
| Save everything to one file | `command &> all.txt` |
| Run completely silently | `command &> /dev/null` |
| Separate output and errors | `command > out.txt 2> err.txt` |

---

## Commands I ran today

```bash
pwd
cd /etc && pwd && cd -
ls -la /etc | head -20
ls -lt /var/log | head -10
file /bin/bash /etc/passwd /usr/bin/python3
less /var/log/syslog
mkdir -p ~/test/nested/dir
cp /etc/hosts ~/test/hosts_backup
cp -i /etc/hosts ~/test/hosts2
mv ~/test/hosts_backup ~/test/hosts_renamed.txt
rm -i ~/test/hosts_renamed.txt
ln /etc/hosts ~/test/hard_hosts
ln -s /etc/apache2 ~/test/apache_link
ls -li ~/test/
type ls && type cd && type python3 && type ll
man ls
alias ll='ls -la'
type ll
ls /etc /nonexistent &> ~/test/all_output.txt
ls /etc > ~/test/stdout.txt 2> ~/test/stderr.txt
cat ~/test/stderr.txt
```

---

## What confused me today
I did not understand why 2>&1 must come
AFTER the output redirect. Writing 2>&1 > file sends stderr to the terminal
instead of the file, but writing > file 2>&1 works correctly. I had to trace
the order of operations to understand it.

## What clicked today
Wildcards finally made sense when William Shotts explained
that the SHELL expands them before running the command. ls *.txt — the shell
finds the matching filenames first, then ls receives them as arguments.
ls never even sees the asterisk.

## Cloud security relevance of today's topics
| Topic | Security engineering use |
|-------|-------------------------|
| `ls -la` | Spot hidden files (start with .) planted by attackers |
| `file` | Identify malicious files disguised with wrong extension |
| `less /var/log/*` | Read logs manually during incident response |
| Wildcards | Efficient scripts — `grep "FAILED" /var/log/auth*.log` |
| Symbolic links | Understanding symlink attack vectors |
| Hard link count | Forensics — detecting hidden copies of files |
| `type` | Detecting if a command has been replaced (alias injection attack) |
| `2>` and `&>` | Capture security tool output cleanly in automated pipelines |
| `/dev/null` | Run security scanners silently in cron jobs |

## Tomorrow
I will start on this topic: [Disposing of unwanted Output]
