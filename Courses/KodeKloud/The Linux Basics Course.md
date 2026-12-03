---
tags: [course, kodekloud, linux]
course: The Linux Basics Course
status: in progress
started: 2026-11-11
---
# The Linux Basics Course

**Course link:** [KodeKloud — The Linux Basics Course](https://learn.kodekloud.com/learn/courses/the-linux-basics-course)
**Official course notes:** [KodeKloud Notes](https://notes.kodekloud.com/docs/Learning-Linux-Basics-Course-Labs.md)
**Related topics:** [[Linux]] · [[Networking Basics]]
**Cheat sheet:** [[Linux Commands]]

> Full Linux course (10 modules, ~5 h video + labs), told through the story of **Bob**, who is new to Linux.
> Taking it before continuing [[DevOps Pre-Requisite Course]] → its Linux lab.

## Sections
### 1. Introduction
- Course Introduction · WAR story · Bob's first day at work
- 

### 2. Working with Shell – I
- Introduction to Shell · Basic Linux Commands · Command line Help · Bash Shell

#### The home directory
- Every user gets their own folder under `/home`: `/home/allen`, `/home/michael`...
- Users keep their files there; **other users can't access your files** in your home directory.
- `~` (**tilde**) = shortcut for *my* home directory. The prompt `[~]$` means "I'm in my home directory".
  - For Allen, `~` = `/home/allen`; for Michael, `~` = `/home/michael`.

```
/
└── home
    ├── allen      (~ for Allen)
    │   └── Important/  code1, Payroll.txt
    └── michael    (~ for Michael)
        └── Directory1/  file1, file2
```

#### Command, options and arguments
```
command <options> <arguments>
echo     -n        Hello
```
| Part | Example | What it is |
|---|---|---|
| **command** | `echo` | the program to run |
| **option** | `-n` | changes *how* it works (usually starts with `-`) |
| **argument** | `Hello` | *what* it works on |

- `echo` → prints an empty line
- `echo Hello` → prints `Hello`, then a new line
- `echo -n Hello` → prints `Hello` **without** a new line (the prompt appears right after it: `Hello[~]$`)
- Some commands need no options or arguments: `uptime` → how long the system has been running, number of users, load average

#### Command types
| Type | Examples | What it means |
|---|---|---|
| **Internal (built-in)** | `echo`, `cd`, `pwd`, `set` | Part of the shell itself |
| **External** | `mv`, `cp`, `date`, `uptime` | Separate programs stored as files on the system (e.g. in `/usr/bin`) |

```bash
type echo   # → echo is a shell builtin
type mv     # → mv is /usr/bin/mv
```
`type <command>` tells you which kind a command is.

> Lab notes → [[Labs]]

### 3. Linux Core Concepts
- Linux Kernel · Working with Hardware · Boot Sequence · Runlevels · File Types · Filesystem Hierarchy
- 

### 4. Package Management
- RPM and YUM · DPKG and APT · APT vs APT-GET
- 

### 5. Working with Shell – II
- File Compression and Archival · Searching for Files and Patterns · IO Redirection · VI Editor
- 

### 6. Networking → [[Networking Basics]]
- DNS · Networking Basics · Troubleshooting
- 

### 7. Security and File Permissions
- Linux Accounts · Access Control Files · User Management · File Permissions and Ownership · SSH and SCP · IPTABLES · Cronjobs
- 

### 8. Service Management with SYSTEMD
- Creating a SYSTEMD Service · SYSTEMD Tools
- 

### 9. Storage in Linux
- Disk Partitions · File Systems · DAS, NAS and SAN · NFS · LVM
- 

### 10. The Client Demonstration
- Finale
- 

## Questions / things I didn't get
- [ ] 

Back: [[KodeKloud Courses]]
