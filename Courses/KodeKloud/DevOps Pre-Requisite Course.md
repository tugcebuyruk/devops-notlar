---
tags: [course, kodekloud]
course: DevOps Pre-Requisite Course
status: in progress
started: 2026-11-01
---
# DevOps Pre-Requisite Course

**Course link:** [KodeKloud — DevOps Pre-Requisite Course](https://learn.kodekloud.com/learn/courses/devops-pre-requisite-course)
**Related topics:** [[Linux]] · [[Networking Basics]] · [[Git]] · [[YAML]]

> Intro course covering the basics you need before DevOps tools (Docker, Kubernetes, Ansible...).
> Fix the section names to match the course order — add your notes under each section as you watch.

## Sections
### Introduction — the DevOps tools story
The big picture: how code travels from a developer's laptop to users, and which tool solves which problem.

```
development → Git repo → CI/CD pipeline → build → test → production
 (laptops)    (GitHub)   (Jenkins etc.)   (Docker image)   (Kubernetes)
```

| Problem | Solution | Tool |
|---|---|---|
| Many developers changing the same code | Store code in one shared place with history | [[Git]] / GitHub |
| Building, testing, deploying by hand is slow and error-prone | Automate every step in a pipeline | [[CI-CD]] (Jenkins, GitHub Actions) |
| "It works on my machine" — different setups on each server | Package the app with everything it needs | [[Docker]] (container image) |
| Too many containers to manage by hand; containers crash | Something decides where containers run and keeps them running | [[Kubernetes]] (container orchestration) |
| Human errors when setting up servers by hand → servers end up different | Define servers in code and create them automatically | [[Terraform]] / [[Ansible]] (Infrastructure as Code) |

**Container orchestration (Kubernetes):**
- It decides **which server** each container runs on.
- If a container fails (red one), it notices and **starts a new one** automatically → *self-healing*.
- If traffic grows, it adds more containers → *scaling*.

> 🇹🇷 Kubernetes bir orkestra şefi gibi: hangi container'ın hangi sunucuda çalışacağına karar verir, biri çökerse yerine yenisini başlatır.

**Infrastructure as Code (IaC):**
- **Terraform** → *creates* the servers (provisioning).
- **Ansible** → *configures* the servers: installs software, sets them up. Instructions are written in a `playbook.yaml`.

Example from the video — an Ansible playbook that sets up a Kubernetes cluster:
```yaml
- name: apply common configuration to all nodes
  hosts: all              # which servers → all of them
  remote_user: root       # log in as root
  roles:
    - common              # what to do → the "common" setup

- name: configure and deploy the controlplane
  hosts: controlplane     # only the Kubernetes "manager" servers
  roles:
    - kubernetes controlplane

- name: configure and deploy workers
  hosts: workers          # only the servers that run containers
  roles:
    - kubernetes workers
```
Each block = **which servers** (`hosts`) + **what to do** (`roles`). Same file → every server set up the same way, no human errors.

**Monitoring:**
- **Prometheus** → collects metrics (CPU, memory, errors...) from all servers and stores them centrally.
- **Grafana** → turns those metrics into dashboards and graphs.
- → [[Monitoring]]

**The DevOps loop (∞):**
```
idea → Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
                 ↑                                                │
                 └──────────────── Feedback ──────────────────────┘
```
It never ends: what we learn from monitoring and user feedback becomes the next idea.
All these tools together take us **from an idea to the user, fast and reliably**. → [[What is DevOps]]

### Linux basics → [[Linux]]
> 📌 **Deeper course:** the course links to [[The Linux Basics Course]] before the lab — a full Linux course (10 modules, ~5 h video, with labs). ⏸️ Paused here to finish it first.

#### Why Linux?
- Most DevOps tools **require Linux** — so learning Linux basics comes first.
- Stack Overflow Developer Survey 2019:
  - Linux was the **most used** platform (53.3%), ahead of Windows (50.7%).
  - Linux was the **most loved** platform (83.1%), followed by Docker and Kubernetes.
- DevOps tools were born on Linux; Windows support came later or is limited:

| Tool | Linux vs Windows |
|---|---|
| [[Docker]] | Born on Linux in 2013; Docker for Windows came only in 2016 |
| [[Ansible]] | Can *manage* Windows servers, but cannot *run* on Windows (only inside WSL) |
| [[Kubernetes]] | The control plane (the "master" / manager part) runs only on Linux |

> **WSL** (Windows Subsystem for Linux) = a way to run Linux inside Windows.

**✍️ My notes (from my notebook):**
- For example, containerization tools like Docker were only available on Linux-based systems for many years.
- Even though Ansible can manage Windows systems as target machines, a Linux system is required to be the **Ansible controller**.
  - *controller* (control node) = the machine where Ansible is installed and run from · *target* (managed node) = the machines it configures

#### What this section covers
1. **Linux CLI** — working in the terminal (Command Line Interface)
2. **VI Editor** — editing files inside the terminal
3. **Package Management** — installing / removing software
4. **Service Management** — starting / stopping programs that run in the background

#### Linux distributions — which one does the course use?
- A **distribution (distro)** = Linux + a set of tools packaged together. They share the same core but differ in tools, e.g. the package manager.
- Poll "Preferred Linux OS for Demos" (2,818 answers, multiple choice allowed): **CentOS 70%**, Ubuntu 54%, RHEL 38%, others very low.
- → The course demos use **CentOS**. It's close to RHEL, so it also helps with Linux certifications (e.g. RHCSA → [[Certifications]]).

| Family | Distros | Package manager |
|---|---|---|
| Red Hat family | RHEL, CentOS, Rocky Linux, AlmaLinux, Fedora | `yum` / `dnf` |
| Debian family | Debian, Ubuntu | `apt` |

> ⚠️ **Update:** CentOS Linux has reached end of life (CentOS 7 ended in June 2024). Today its free replacements are **Rocky Linux** and **AlmaLinux** — commands are the same, so everything in the course still applies.

#### Linux CLI — basic commands
**Shell** = the program that reads the commands I type and runs them.

| Shell | Notes |
|---|---|
| Bourne Shell (`sh`) | The original |
| C Shell (`csh` / `tcsh`) | |
| Z Shell (`zsh`) | Default on macOS |
| **Bourne Again Shell (`bash`)** | Most common on Linux — used in the course |

```bash
echo $SHELL        # → /bin/bash
```
`echo` prints to the screen; `$SHELL` is a **variable** (the `$` means "the value of") that holds the name of my shell.

**Basic, file and directory commands** → all in the cheat sheet: [[Linux Commands]]

Example — multiple commands in one line with `;`:
```bash
cd new_directory; mkdir www; pwd
# → /home/my_dir1/new_directory
```

Example — create a folder hierarchy:
```bash
# the long way: 3 commands
mkdir /tmp/asia
mkdir /tmp/asia/india
mkdir /tmp/asia/india/bangalore
# the short way: -p creates the parents too
mkdir -p /tmp/asia/india/bangalore
```

> ⚠️ Slide typos: `touch` prints nothing (the "Hi" under it is a mistake), and "CTLR + D" = **Ctrl + D**.

### Vi editor
- **vi** = a text editor that works inside the terminal (servers have no Notepad/Word). Open a file: `vi index.html`
- vi has **two modes**:

| Mode | What you do there | How to get there |
|---|---|---|
| **Command mode** (default when vi opens) | move around, delete, copy/paste, save, quit — keys are *commands*, they don't type text | press **Esc** |
| **Insert mode** | type text like a normal editor | press **i** |

```
vi index.html → Command mode ──(i)──▶ Insert mode
                     ▲                    │
                     └────────(Esc)───────┘
```

**Command mode keys**
- Move: arrow keys or **h** (left) · **j** (down) · **k** (up) · **l** (right)
- Delete: **x** = one character · **dd** = whole line
- Copy & paste: **yy** = copy (yank) the line · **p** = paste
- Commands start with **:** (colon) — they appear at the bottom of the screen:
  - `:w` save · `:w filename` save as another file
  - `:q` quit · `:q!` quit and **discard** changes
  - `:wq` save + quit

> ⚠️ The slide says `:q` = "Quit (Discard)", but vi refuses `:q` if there are unsaved changes — use `:q!` to really discard.
> 🇹🇷 Takılırsan: önce **Esc**, sonra `:q!` → kaydetmeden çık.

Full list: [[Vi Editor]]

### User accounts, downloads, OS version
#### User accounts
```bash
whoami                  # → matthew          (who am I?)
id                      # → uid=1001(matthew) gid=1001(matthew) groups=1001(matthew)
su aparna               # switch to user aparna → asks for aparna's password
ssh aparna@192.168.1.2  # log in to another machine as aparna (user@host)
```
- **uid** = user ID · **gid** = group ID · **groups** = groups the user belongs to
- **root** = the super-user (admin) — can do everything.
- A normal user gets **Permission denied** for admin-only places:
  ```bash
  ls /root          # → ls: cannot open directory /root: Permission denied
  sudo ls /root     # → anaconda-ks.cfg  initial-setup-ks.cfg
  ```
- **sudo** = run *one* command with root rights. Who may use sudo is set in **`/etc/sudoers`**.
- In this course commands are shown *without* `sudo` to keep them short — add it when you get *Permission denied*.

#### Download files
```bash
curl http://www.some-site.com/some-file.txt -O                # keeps the original name
wget http://www.some-site.com/some-file.txt -O some-file.txt  # saves with the name I give
```
- `-O` (capital O) means different things: in **curl** "save with the remote file's name", in **wget** "save as this name".

#### Check OS version
```bash
ls /etc/*release*    # list the release files
cat /etc/*release*   # print them → CentOS Linux release 7.7 ... PRETTY_NAME="CentOS Linux 7 (Core)"
```
- `*` is a **wildcard** = "anything" → matches every file in `/etc` with *release* in its name.
- `ID_LIKE="rhel fedora"` → CentOS belongs to the **Red Hat family** (see Linux distributions above).
- `/etc/os-release` exists on almost every Linux (Ubuntu too) → `cat /etc/os-release` is the safest choice.

Commands: [[Linux Commands]]

### Package management (yum / apt)
- 

### Services (systemctl)
- 

### Networking basics (switching, routing, DNS) → [[Networking Basics]]
- 

### Application basics (Java, Node.js, Python, IPs and ports)
- 

### Git → [[Git]]
- 

### YAML / JSON → [[YAML]]
- 

## Questions / things I didn't get
- [ ] 

## Commands I learned
```bash

```
All commands: [[Linux Commands]] · [[Git Commands]]

Back: [[KodeKloud Courses]]
