## 1. Install and Verify Git (One-Time Setup)

1. Download Git for Windows from the official site.
2. Install with default options.
3. Open **Command Prompt** or **PowerShell** and verify:

```bash
git --version
```

---

## 2. Configure Git (One-Time Setup)

Set your identity (use the email tied to your GitHub account):

```bash
git config --global user.name "Your Full Name"
git config --global user.email "your-email@example.com"
```

Verify:

```bash
git config --global --list
```

---

## 3. Create a Repository on GitHub

1. Log in to GitHub.
2. Click **New repository**.
3. Enter:

   * Repository name
   * Optional description
4. Choose **Public** or **Private**
5. **Do NOT** check “Initialize with README” (important if code already exists locally).
6. Click **Create repository**.
7. Copy the repository URL (HTTPS is recommended).

---

## 4. Open Your Project Folder

Navigate to your project directory:

```bash
cd path\to\your\project
```

Example:

```bash
cd C:\xampp\htdocs\myproject
```

---

## 5. Initialize Git in the Project

```bash
git init
```

This creates a hidden `.git` folder.

---

## 6. Add a `.gitignore` (Strongly Recommended)

Create a `.gitignore` file to avoid pushing sensitive or unnecessary files.

Example for PHP / Node / general projects:

```
node_modules/
vendor/
.env
.env.local
.env.production
.DS_Store
.idea/
.vscode/
```

Save the file.

---

## 7. Check Project Status

```bash
git status
```

You should see untracked files.

---

## 8. Add Files to Git

Add everything:

```bash
git add .
```

Or add specific files:

```bash
git add index.php
```

---

## 9. Commit Your Code

```bash
git commit -m "Initial commit"
```

Use clear, meaningful messages.

---

## 10. Connect Local Repo to GitHub

Paste the repository URL you copied earlier:

```bash
git remote add origin https://github.com/username/repository-name.git
```

Verify:

```bash
git remote -v
```

---

## 11. Push to GitHub

If this is your first push:

```bash
git branch -M main
git push -u origin main
```

If GitHub asks for authentication:

* Use **GitHub username**
* Use a **Personal Access Token** instead of password

---

## 12. Confirm on GitHub

Refresh your repository page on GitHub.
Your code should now be visible.

---

## 13. Future Updates (Daily Workflow)

After making changes:

```bash
git status
git add .
git commit -m "Describe the update"
git push
```

---

## Common Errors and Fixes

**Remote already exists**

```bash
git remote remove origin
git remote add origin <repo-url>
```

**Rejected push**

```bash
git pull origin main --rebase
git push
```

**Accidentally pushed secrets**

* Immediately revoke keys
* Remove from history (advanced)

---

## Best Practices (Important)

* Never push `.env` files
* Commit small, logical changes
* Write clear commit messages
* Use branches for major features

---

## Create the Makefile

Inside your project root directory, create a file named **Makefile** (no extension).

```bash
touch Makefile
```

On Windows (CMD):

```cmd
type nul > Makefile
```

---

## Paste This Makefile Content

```makefile
# ===============================
# Git Automation Makefile
# ===============================

REPO_URL = https://github.com/USERNAME/REPOSITORY.git
BRANCH = main
WHAT ?= "update"

# Initialize git repository
init:
	git init
	git branch -M $(BRANCH)
	git remote add origin $(REPO_URL)

# Check git status
status:
	git status

# Add all files
add:
	git add .

# Commit changes
commit:
	git commit -m $(WHAT)

# Push to GitHub
push:
	git push -u origin $(BRANCH)

# Pull latest changes
pull:
	git pull origin $(BRANCH)

# Full workflow (add + commit + push)
deploy:
	git add .
	git commit -m $(WHAT)
	git push origin $(BRANCH)

# Show remotes
remote:
	git remote -v
```

---

## Update Repository URL

Replace:

```makefile
REPO_URL = https://github.com/USERNAME/REPOSITORY.git
```

With your actual GitHub repository URL.

---

## How to Use the Makefile

### Initialize Git (only once)

```bash
make init
```

---

### Check Status

```bash
make status
```

---

### Add Files

```bash
make add
```

---

### Commit With Custom Message

```bash
make commit WHAT="initial commit"
```

---

### Push to GitHub

```bash
make push
```

---

### One-Command Deploy (Most Used)

```bash
make deploy WHAT="fixed auth bug"
```

This runs:

* `git add .`
* `git commit`
* `git push`

---

## 5Requirements (Important)

* Use **Git Bash** on Windows (Makefile does not work well in CMD)
* Ensure `make` is installed

  * Git Bash usually includes it
  * If not, install via **Chocolatey** or **MSYS2**

---

## 6Optional: .gitignore Reminder

Create `.gitignore`:

```
.env
node_modules/
vendor/
*.log
dist/
build/
```

---

## 7Why This Is Good for You

* Faster workflow
* Consistent commits
* Clean automation
* Scales well for team projects and CI/CD

---


This is a **standard Git non-fast-forward rejection**. It means **the GitHub repository already has commits** (for example a README or initial commit) that your local branch does not have.

Below is the **correct and safe fix**, step by step.

---

## OPTION A (RECOMMENDED): Pull → Rebase → Push

This keeps history clean and is the professional approach.

### 1. Pull remote changes with rebase

Run this inside your project directory:

```bash
git pull origin main --rebase
```

What this does:

* Downloads GitHub commits
* Replays your local commits on top of them
* Avoids merge commits

---

### 2. Resolve conflicts (if any)

If Git reports conflicts:

```bash
git status
```

Open the conflicting files, fix them, then:

```bash
git add .
git rebase --continue
```

If no conflicts, it will complete automatically.

---