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

> ⚠️ **Save your passwords!** They are NOT stored automatically and occasionally change.

---

## Level 0 — SSH Login

**Goal:** Log into the game server using SSH.

| Field | Value |
|-------|-------|
| Host | `bandit.labs.overthewire.org` |
| Port | `2220` |
| Username | `bandit0` |
| Password | `bandit0` |

**Command:**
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

**Password location:** `~/readme`

**Commands:**
```bash
ls          # list files — shows 'readme'
cat readme  # print contents of the file
```

**Concepts learned:**

| Command | Purpose |
|---------|---------|
| `ls` | list files in current directory |
| `cat <file>` | print file contents to terminal |
| `~` | shorthand for your home directory |

**Password:** `6y2kwnwK6grgvwvpLaa2T1cpFEKOhNR`

---

## Level 1 → 2 — Dashed filename

**Goal:** Read a file named `-` (a single dash).

**The problem:** The shell interprets `-` as stdin (standard input), not a filename.

```bash
cat -       # WRONG — hangs waiting for keyboard input
```

**Fix — use an explicit path:**
```bash
cat ./-     # ./ tells the shell: "this is a path in current dir"
```

**Alternative:**
```bash
cat < -     # redirect the file into cat instead of passing as argument
```

**Concepts learned:**
- `-` is a special shell symbol meaning stdin
- Prefixing with `./` forces it to be treated as a filename
- Shell argument parsing happens before the command runs

**Password:** `263JcdLucbKgh82GqTmgOhHsMhWJCBwQ`

---

## Level 2 → 3 — Spaces in filename

**Goal:** Read a file named `--spaces in this filename--`.

**The problems:**
1. Spaces → shell splits the name into multiple arguments
2. Leading `--` → shell thinks it's a flag

```bash
cat --spaces in this filename--   # WRONG — treated as flags + multiple files
cat "./--spaces in this filename--"  # WRONG — -- still parsed as flag
```

**Fix — use `--` to signal end of flags, then quote:**
```bash
cat -- "--spaces in this filename--"
```

- `--` tells the shell: *no more flags after this*
- Quotes handle the spaces

**Concepts learned:**
- Spaces in filenames require quoting (`"..."` or `'...'`) or escaping (`\ `)
- `--` is the universal "end of options" separator in Unix
- Tab completion (`Tab` key) auto-escapes tricky filenames for you

**Password:** `MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx`

---

## Level 3 → 4 — Hidden files

**Goal:** Find a hidden file inside the `inhere` directory.

**Commands:**
```bash
ls              # shows 'inhere' directory
cd inhere       # navigate into it
ls              # shows nothing!
ls -a           # shows hidden files: '...Hiding-From-You'
cat ...Hiding-From-You   # BUT this fails — starts with dots
cat -- "...Hiding-From-You"   # works — or use tab completion
```

**Why it was hidden:** In Linux, **any filename starting with `.` is hidden** from regular `ls`.

**Concepts learned:**

| Command | Purpose |
|---------|---------|
| `ls -a` | show ALL files including hidden dotfiles |
| `ls -la` | hidden files + permissions, size, timestamps |
| `cd <dir>` | change into a directory |

Common dotfiles you'll see everywhere: `.bashrc`, `.ssh/`, `.gitconfig` — they're config files kept out of the way.

**Password:** `2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ`

---

## Level 4 → 5 — Human-readable file

**Goal:** Find the one human-readable file among many in the `inhere` directory.

**The problem:** 10 files (`-file00` to `-file09`), only one contains ASCII text. The rest are binary.

**Commands:**
```bash
cd inhere
file ./*        # run 'file' on every file at once
```

**Output:**
```
./-file00: data
./-file01: data
./-file02: data
...
./-file07: ASCII text    ← this one!
...
```

```bash
cat ./-file07   # read the human-readable file
```

**Concepts learned:**

| Command | Purpose |
|---------|---------|
| `file <path>` | detect file type (text, binary, image, etc.) |
| `./*` | glob — matches all files in current directory |
| `./` prefix | needed when filenames start with `-` |

The `file` command reads the file's magic bytes (first few bytes) to determine its type — it doesn't rely on extensions at all.

**Password:** `6C7h9CGM6ai5nr7mo1RowrzFjj9yIrG`

---

## Key Commands Reference

| Command | What it does |
|---------|-------------|
| `ssh -p <port> <user>@<host>` | connect to remote server |
| `exit` or `Ctrl+D` | disconnect from SSH |
| `ls` | list files |
| `ls -a` | list all files including hidden |
| `ls -la` | detailed listing with hidden files |
| `cd <dir>` | change directory |
| `cd ~` | go to home directory |
| `cat <file>` | print file contents |
| `cat ./<file>` | cat a file with a tricky name |
| `cat -- "<file>"` | cat a file whose name starts with `--` |
| `file <path>` | detect file type |
| `file ./*` | detect type of all files in directory |

---

## Tips

- **Tab completion** is your best friend — it auto-escapes spaces, dashes, and dots in filenames
- **`ls -a`** whenever a directory looks empty
- **`./`** prefix whenever a filename starts with `-`
- **`--`** before a filename that starts with `--`
- **`file ./*`** when you need to find one specific file among many
- The `man <command>` command shows the full manual for any command (e.g. `man cat`)