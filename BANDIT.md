# OverTheWire: Bandit Wargame — Solutions & Notes

> A personal reference for solving the Bandit wargame by [OverTheWire](https://overthewire.org/wargames/bandit/).  
> Each level documents the goal, key concepts, commands used, and the reasoning behind them.

---

## Table of Contents

- [How to Play](#how-to-play)
- [Level 0 — SSH Login](#level-0--ssh-login)
- [Level 0 → 1 — cat a file](#level-0--1--cat-a-file)
- [Level 1 → 2 — Dashed filename](#level-1--2--dashed-filename)
- [Level 2 → 3 — Spaces in filename](#level-2--3--spaces-in-filename)
- [Level 3 → 4 — Hidden files](#level-3--4--hidden-files)
- [Level 4 → 5 — Human-readable file](#level-4--5--human-readable-file)
- [Level 5 → 6 — find by properties](#level-5--6--find-by-properties)
- [Level 6 → 7 — find across entire server](#level-6--7--find-across-entire-server)
- [Level 7 → 8 — grep](#level-7--8--grep)
- [Level 8 → 9 — sort + uniq](#level-8--9--sort--uniq)
- [Level 9 → 10 — strings + grep](#level-9--10--strings--grep)
- [Level 10 → 11 — base64 decode](#level-10--11--base64-decode)
- [Level 11 → 12 — ROT13 / tr](#level-11--12--rot13--tr)
- [Key Commands Reference](#key-commands-reference)
- [Tips](#tips)

---

## How to Play

- Connect to each level via SSH on **port 2220**
- The username for each level is `banditN` (e.g. `bandit0`, `bandit1`, ...)
- Find the password for the next level hidden somewhere on the server
- Use that password to SSH into the next level

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

> ⚠️ **Save your passwords locally!** They are NOT stored automatically and occasionally change.

---

## Level 0 — SSH Login

**Goal:** Log into the game server using SSH.

| Field | Value |
|-------|-------|
| Host | `bandit.labs.overthewire.org` |
| Port | `2220` |
| Username | `bandit0` |
| Password | `bandit0` |

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

**Concepts learned:**
- SSH (Secure Shell) — encrypted remote login protocol
- Default SSH port is 22; `-p` flag overrides it
- Format: `ssh -p <port> <user>@<host>`

---

## Level 0 → 1 — cat a file

**Goal:** Read a file called `readme` in the home directory.

```bash
ls          # shows 'readme'
cat readme  # print contents
```

**Concepts learned:**

| Command | Purpose |
|---------|---------|
| `ls` | list files in current directory |
| `cat <file>` | print file contents to terminal |
| `~` | shorthand for your home directory |

---

## Level 1 → 2 — Dashed filename

**Goal:** Read a file named `-` (a single dash).

**The problem:** The shell interprets `-` as stdin, not a filename.

```bash
cat -       # WRONG — hangs waiting for keyboard input
cat ./-     # CORRECT — ./ forces it to be a path
```

**Concepts learned:**
- `-` is a special shell symbol meaning stdin
- Prefixing with `./` forces it to be treated as a filename
- Shell argument parsing happens before the command runs

---

## Level 2 → 3 — Spaces in filename

**Goal:** Read a file named `--spaces in this filename--`.

**Two problems:** spaces split the name into multiple args; leading `--` looks like a flag.

```bash
cat -- "--spaces in this filename--"
```

- `--` signals end of flags to the shell
- Quotes handle the spaces

**Concepts learned:**
- Spaces in filenames need quoting (`"..."`) or escaping (`\ `)
- `--` is the universal "end of options" separator in Unix
- Tab completion auto-escapes tricky filenames for you

---

## Level 3 → 4 — Hidden files

**Goal:** Find a hidden file inside the `inhere` directory.

```bash
cd inhere
ls -a                        # reveals '...Hiding-From-You'
cat -- "...Hiding-From-You"  # read it
```

**Why it was hidden:** Any filename starting with `.` is hidden from regular `ls`.

**Concepts learned:**

| Command | Purpose |
|---------|---------|
| `ls -a` | show ALL files including hidden dotfiles |
| `ls -la` | hidden files + permissions, size, timestamps |

---

## Level 4 → 5 — Human-readable file

**Goal:** Find the one human-readable file among 10 in `inhere/`.

```bash
cd inhere
file ./*        # check type of every file at once
cat ./-file07   # the one that showed 'ASCII text'
```

**Concepts learned:**

| Command | Purpose |
|---------|---------|
| `file <path>` | detect file type via magic bytes, not extension |
| `./*` | glob — matches all files in current directory |

---

## Level 5 → 6 — find by properties

**Goal:** Find a file that is human-readable, **1033 bytes**, and not executable — somewhere inside `inhere/` which contains 20 subdirectories.

```bash
cd inhere
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2
```

| Flag | Meaning |
|------|---------|
| `-type f` | files only (not directories) |
| `-size 1033c` | exactly 1033 bytes (`c` = bytes) |
| `! -executable` | NOT executable |

**Concepts learned:**
- `find` recursively searches directories with filters
- Combine multiple flags to narrow down exactly what you want
- `$()` command substitution: `cat $(find ...)` feeds find's output into cat

---

## Level 6 → 7 — find across entire server

**Goal:** Find a file owned by user `bandit7`, group `bandit6`, size 33 bytes — anywhere on the server.

```bash
find / -type f -size 33c -user bandit7 -group bandit6 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

| Part | Meaning |
|------|---------|
| `/` | search from filesystem root |
| `-user bandit7` | owned by this user |
| `-group bandit6` | owned by this group |
| `2>/dev/null` | discard permission denied errors |

**Concepts learned:**
- `2>` redirects **stderr** (error stream) separately from stdout
- `/dev/null` is a black hole — anything sent there is discarded
- Without `2>/dev/null`, thousands of "Permission denied" errors drown the output

---

## Level 7 → 8 — grep

**Goal:** Find the password next to the word `millionth` in `data.txt`.

```bash
grep millionth data.txt
```

**Concepts learned:**
- `grep <pattern> <file>` searches for a pattern and prints matching lines
- Much faster than reading a file manually when you know what you're looking for
- `grep` is one of the most-used Unix tools

---

## Level 8 → 9 — sort + uniq

**Goal:** Find the one line in `data.txt` that appears only once.

```bash
sort data.txt | uniq -u
```

| Command | Purpose |
|---------|---------|
| `sort` | sorts lines so duplicates become adjacent |
| `uniq -u` | prints only lines that appear exactly once |
| `\|` | pipe — feeds stdout of left into stdin of right |

**Why sort first?** `uniq` only detects *adjacent* duplicates. Without sorting, it would miss duplicates scattered throughout the file.

**Concepts learned:**
- The pipe `|` is the core of Unix philosophy — chain small tools together
- `sort | uniq` is a classic combo you'll use constantly

---

## Level 9 → 10 — strings + grep

**Goal:** Find the password in `data.txt` (a binary file), preceded by several `=` characters.

```bash
strings data.txt | grep "==="
```

| Command | Purpose |
|---------|---------|
| `strings` | extracts human-readable text from binary files |
| `grep "==="` | filters for lines containing `=` signs |

**Concepts learned:**
- Binary files contain garbage bytes — `cat` on them gives unreadable output
- `strings` pulls out any sequence of printable characters (≥4 chars by default)
- Piping `strings` into `grep` is a common forensics/CTF technique

---

## Level 10 → 11 — base64 decode

**Goal:** Decode base64-encoded `data.txt`.

```bash
base64 -d data.txt
```

**What is Base64?**  
Binary data encoded into 64 safe printable characters (A-Z, a-z, 0-9, +, /) for text-safe transmission. Used everywhere — email attachments, JWTs, HTML data URLs.

> Base64 is **not encryption** — it's just encoding. Anyone can decode it instantly.

**Concepts learned:**
- `base64 -d` decodes, `base64` (no flag) encodes
- Recognise base64 by its character set and `=` padding at the end

---

## Level 11 → 12 — ROT13 / tr

**Goal:** Decode `data.txt` where all letters have been rotated by 13 positions (ROT13).

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**How `tr` works:** translates characters — maps each char in set 1 to the corresponding char in set 2.

```
A→N, B→O ... M→Z, N→A ... Z→M   (uppercase)
a→n, b→o ... m→z, n→a ... z→m   (lowercase)
```

**Why ROT13 is self-inverse:** The alphabet has 26 letters. Shifting by 13 twice returns to the start — so the same command both encodes and decodes.

```
Hello  →  ROT13  →  Uryyb  →  ROT13  →  Hello
```

**Concepts learned:**
- `tr` is a character-level substitution tool
- ROT13 is obfuscation, not encryption — historically used to hide forum spoilers
- Caesar ciphers shift by a fixed amount; ROT13 shifts by 13

---

## Key Commands Reference

| Command | What it does |
|---------|-------------|
| `ssh -p <port> <user>@<host>` | connect to remote server |
| `exit` / `Ctrl+D` | disconnect from SSH |
| `ls` | list files |
| `ls -a` | list all files including hidden |
| `ls -la` | detailed listing with hidden files |
| `cd <dir>` | change directory |
| `cat <file>` | print file contents |
| `cat ./<file>` | cat a file starting with `-` |
| `cat -- "<file>"` | cat a file starting with `--` |
| `file ./*` | detect type of all files |
| `find . -type f -size Nc` | find files by size (N bytes) |
| `find / -user X -group Y` | find by ownership |
| `2>/dev/null` | discard error messages |
| `grep <pattern> <file>` | search for pattern in file |
| `sort <file>` | sort lines |
| `uniq -u` | print only unique lines |
| `strings <file>` | extract readable text from binary |
| `base64 -d <file>` | decode base64 |
| `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | ROT13 decode |
| `command1 \| command2` | pipe output of one into another |
| `$(command)` | use output of command as argument |

---

## Notes

- **Tab completion** auto-escapes tricky filenames — use it always
- **`ls -a`** whenever a directory looks empty
- **`./`** prefix whenever a filename starts with `-`
- **`--`** before a filename that starts with `--`
- **`file ./*`** to identify file types at a glance
- **`2>/dev/null`** to clean up noisy permission errors
- **`man <command>`** shows the full manual for any command
- **Save your passwords** after every level — they don't persist!