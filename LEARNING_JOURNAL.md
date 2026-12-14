# Learning Journal — Full-Stack Web Development

**Goal:** Become a job-ready full-stack web developer through project-based learning.
**Main project:** An artisan services marketplace (name to be decided in Lesson 2).
**Stack:** HTML, CSS, JavaScript, Node.js, Express, PostgreSQL, React. Deployed to Microsoft Azure.

## Progress

| Lesson | Topic | Status | Date |
|---|---|---|---|
| 1.1 | Terminal, Homebrew, Git | ✅ Done | 14 Dec 2026 |
| 1.2 | Node.js, VS Code, first commit | ✅ Done | 14 Dec 2026 |
| 1.3 | GitHub and SSH keys | ✅ Done | <today's date> |
| 2 | Project kickoff | ⬜ Not started | |

---

## Lesson 1.1 — Terminal, Homebrew and Git

### Summary
I set up my Mac with the core tools every developer uses: the Terminal,
Apple's Command Line Tools, Homebrew and Git. I also hit my first real
network problem and solved it.

### What I installed and why
- **Terminal (zsh shell):** A text-based way to control my computer.
  Almost every developer tool is run by typing commands, so this is my
  main workspace.
- **Command Line Tools (`xcode-select --install`):** Apple's basic
  developer utilities that other tools depend on. Much smaller than the
  full Xcode app.
- **Homebrew:** A package manager, like an app store for developer tools
  that I control from the Terminal. It keeps tools in one place and makes
  updating easy (`brew upgrade`).
- **Git (version 2.56.1):** Version control. It saves snapshots (commits)
  of my project so I can see what changed and undo mistakes.

### Key concepts
- **Prompt (`%`):** The Terminal is waiting for my command.
- **Home folder (`~`):** My personal folder, `/Users/<my-account>`.
- **PATH:** The list of folders the shell searches when I type a command.
  If a tool's folder isn't on the PATH, I get `command not found`.
- **Apple Silicon:** My Mac is `arm64`, so Homebrew lives in `/opt/homebrew`.
- **`.zprofile`:** A startup file zsh reads when I log in. I added a line
  to it so Homebrew is always on my PATH.
- **Exit code:** A number every program returns when it finishes.
  `0` = success, anything else = a specific error.
- **Port:** A "door number" on a server. Port 443 = HTTPS (secure web traffic).
- **Password typing in Terminal:** Nothing shows on screen. That is a
  security feature, not a frozen keyboard.

### Commands I learned
| Command | What it does |
|---|---|
| `pwd` | Shows which folder I'm in |
| `ls` | Lists files in the current folder |
| `cd <folder>` | Moves into a folder (`cd ~` goes home) |
| `mkdir <name>` | Creates a folder |
| `cat <file>` | Prints a file's contents |
| `uname -m` | Shows the chip type (`arm64` or `x86_64`) |
| `which <tool>` | Shows where a command lives on disk |
| `brew install <tool>` | Installs a tool with Homebrew |
| `brew update` | Refreshes Homebrew's package catalogue |
| `brew doctor` | Checks Homebrew for problems |
| `git --version` | Shows the Git version |
| `git config --global --list` | Shows my Git settings |

### My Git setup
- Name and email set with `git config --global`, so every commit is
  stamped with my identity.
- Default branch set to `main`, which is the modern industry standard.

### Problem log: Homebrew couldn't download its catalogue
- **What happened:** Homebrew installed, but `brew update` failed with
  `curl: (28) Failed to connect to formulae.brew.sh port 443 after 300013 ms`.
- **How I read the error:**
  - Exit code 28 = timeout.
  - HTTP code `000` = the server never answered.
  - It tried for 300 seconds (5 minutes) and never connected.
  - Downloads from github.com worked on the same network.
- **Diagnosis:** The office network's firewall was blocking that one
  website. It wasn't slow internet, because a slow connection would
  connect and then crawl.
- **Fix:** I switched to a different network (hotspot). `brew update`
  then worked and `brew doctor` said "Your system is ready to brew."
- **Lesson learned:** Read the whole error, not just the word "Error".
  Compare what failed with what worked. Test one theory at a time.
  For the future: the office network may also block `nodejs.org` and
  `registry.npmjs.org`. Use another network, or ask IT to allow them.

### Questions I still have
- (Write any here, then ask in the next session.)

---

## Lesson 1.2 — Node.js, VS Code and my first commit

### What I installed and why
- **fnm (Fast Node Manager):** Lets me install several Node.js versions
  and switch between them. Real projects often need specific versions.
- **Node.js (LTS):** Runs JavaScript outside the browser. I'll use it to
  build the backend. LTS = Long-Term Support, which is what companies
  use in production.
- **npm:** Node's package manager, for installing JavaScript libraries.
- **VS Code extensions:**
  - Prettier formats my code automatically.
  - ESLint flags JavaScript mistakes as I type.
  - Live Server reloads my web page every time I save.

### Key concepts
- **`.zprofile` vs `.zshrc`:** `.zprofile` runs once at login (PATH setup).
  `.zshrc` runs every time I open a Terminal window (tools like fnm).
- **`source ~/.zshrc`:** Reloads the file without reopening the Terminal.
- **Global `.gitignore`:** Stops Mac junk files (`.DS_Store`) from ever
  being committed.
- **Git's three areas:**
  1. Working directory: my files as I edit them.
  2. Staging area: changes packed for the next snapshot (`git add`).
  3. Repository: sealed snapshots (`git commit`).
- **Good commit messages:** Imperative and specific. They complete the
  sentence "If applied, this commit will…", for example
  "Add learning journal with Lesson 1 notes".

### Commands I learned
| Command | What it does |
|---|---|
| `fnm install --lts` | Installs the latest LTS version of Node |
| `node --version` | Shows the Node version |
| `code <file>` | Opens a file in VS Code from the Terminal |
| `git init` | Turns a folder into a Git repository |
| `git status` | Shows what Git sees: my "where am I?" command |
| `git add <file>` | Stages a change |
| `git commit -m "<message>"` | Saves a snapshot with a message |
| `git log --oneline` | Shows the commit history, one line each |

### My versions
- Node: v26.15.0
- npm: 11.21.3

### Questions I still have

---

## Lesson 1.3 — GitHub, SSH keys and my first push

### Summary
I created my GitHub account, set up secure SSH authentication, and pushed
my learning journal online. It's now backed up and visible on my profile.

### Key concepts
- **Git vs GitHub:** Git is the version control tool on my Mac. GitHub is
  a website that hosts Git repositories online.
- **SSH key pair:** The public key (`.pub`) is a padlock I give to GitHub.
  The private key stays on my Mac and is never shared.
- **Remote:** A named link to another copy of my repository. `origin` is
  my GitHub copy.
- **Push:** Uploads my local commits to the remote.
- **Everyday workflow:** edit → `git add` → `git commit` → `git push`.

### Commands I learned
| Command | What it does |
|---|---|
| `ssh-keygen -t ed25519 -C "<email>"` | Creates an SSH key pair |
| `pbcopy < <file>` | Copies a file's contents to the clipboard |
| `ssh -T git@github.com` | Tests my SSH connection to GitHub |
| `git remote add origin <url>` | Links my repo to GitHub |
| `git remote -v` | Lists my remotes |
| `git push -u origin main` | First push; sets the default for later |
| `git push` | Uploads new commits |

### Problem log

**1. Typed a placeholder literally**
- **What happened:** I ran `git remote set-url origin git@github.com:<your-real-username>/...`
  and zsh said `no such file or directory: your-real-username`.
- **Why:** `<something>` in instructions is a placeholder to replace,
  brackets included. In the shell, `<` means "read input from a file",
  so zsh tried to open a file with that name.
- **Lesson learned:** Always replace `<placeholders>` completely before
  running a command.

**2. "Repository not found" when pushing**
- **What happened:** `git push` failed with `ERROR: Repository not found`.
- **Diagnosis:** `ssh -T git@github.com` showed my real username was
  `dauraabba1-creator`, but my remote pointed to `dauraabba1`. The
  repository name was also mistyped as `learning-journey`.
- **Fix:** Corrected the address with `git remote set-url origin <correct-url>`.
- **Lesson learned:** "Repository not found" usually means a wrong
  address or the wrong account, not a broken SSH key. A rejected key says
  `Permission denied (publickey)` instead. Check with `git remote -v`
  and `ssh -T git@github.com`.

**3. Changed my GitHub username**
- Changed it from `dauraabba1-creator` to `abbadaura`, which is more
  professional for my CV and project links. I did it early, before
  any projects existed, when it costs nothing.