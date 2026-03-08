# Step-by-Step: Terminals & Pushing to GitHub

This guide explains how to create and use terminals in Cursor, and how to push your project to GitHub.

---

## Part 1: Creating and Using Terminals in Cursor

A **terminal** is a text-based way to run commands on your computer (e.g. run scripts, install packages, use Git).

### Step 1: Open the terminal panel

- **Keyboard:** Press **Ctrl + `** (backtick, key above Tab).
- **Menu:** **Terminal → New Terminal**.
- **Command Palette:** **Ctrl + Shift + P** → type “Terminal: Create New Terminal” → Enter.

The terminal opens at the **bottom** of the Cursor window.

### Step 2: Confirm you’re in the project folder

The terminal usually opens in your project root (e.g. `c:\Users\abhir\Desktop\New folder (4)`).

To check:

```bash
cd
```

To go to your project folder if needed:

```bash
cd "c:\Users\abhir\Desktop\New folder (4)"
```

### Step 3: Create more terminals (optional)

- **New terminal:** Click the **+** in the terminal panel, or **Ctrl + Shift + `**.
- **Split terminal:** Right-click a terminal tab → **Split Terminal**, or use the split icon.
- **Switch between terminals:** Click the terminal tabs at the top of the terminal panel.

### Step 4: Run project commands

Examples in this project:

```bash
npm install    # Install dependencies
npm start      # Run the app
```

You can run any other commands (e.g. `node index.js`, `git status`) in the same way.

---

## Part 2: Pushing Your Project to GitHub

“Dumping” your project to GitHub means creating a **repository** on GitHub and **pushing** your local folder to it.

### Step 1: Create a GitHub account (if you don’t have one)

1. Go to [https://github.com](https://github.com).
2. Sign up and verify your email.

### Step 2: Install Git (if not installed)

1. Download: [https://git-scm.com/download/win](https://git-scm.com/download/win).
2. Run the installer (defaults are fine).
3. Restart Cursor so it picks up Git.
4. In a terminal, check:

   ```bash
   git --version
   ```

   You should see a version number.

### Step 3: Create a new repository on GitHub

1. Log in to GitHub.
2. Click the **+** (top right) → **New repository**.
3. Set **Repository name** (e.g. `my-project`).
4. Choose **Public**.
5. **Do not** check “Add a README” (you already have one locally).
6. Click **Create repository**.

GitHub will show a page with a URL like:  
`https://github.com/YOUR_USERNAME/my-project.git`

### Step 4: Initialize Git in your project (first time only)

In a terminal, make sure you’re in your project folder, then run:

```bash
cd "c:\Users\abhir\Desktop\New folder (4)"
git init
```

This creates a hidden `.git` folder and makes the folder a Git repository.

### Step 5: Add and commit your files

```bash
git add .
git commit -m "Initial commit: starter project"
```

- `git add .` stages all files (respecting `.gitignore`, so `node_modules` is not added).
- `git commit` saves that snapshot with the message you gave.

### Step 6: Connect to GitHub and push

Replace `YOUR_USERNAME` and `my-project` with your GitHub username and repo name:

```bash
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/my-project.git
git push -u origin main
```

- `git branch -M main` renames the default branch to `main`.
- `git remote add origin ...` links your folder to the GitHub repo.
- `git push -u origin main` uploads your commits to GitHub and sets `main` as the default branch.

If GitHub asks for login, use **GitHub CLI** or **Personal Access Token** (see Step 7).

### Step 7: Authentication (when Git asks for login)

Git may ask for your GitHub username and password. **Password** here means a **Personal Access Token**, not your normal password.

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**.
2. **Generate new token (classic)**.
3. Give it a name, choose **repo** scope, then generate.
4. Copy the token and paste it when Git asks for a password (username = your GitHub username).

Alternatively, install [GitHub CLI](https://cli.github.com/) and run `gh auth login` for a simpler setup.

---

## Summary

| Goal                    | What to do |
|-------------------------|------------|
| Open terminal           | **Ctrl + `** or Terminal → New Terminal |
| New terminal            | **+** in terminal panel or **Ctrl + Shift + `** |
| First-time Git in project | `git init` → `git add .` → `git commit -m "message"` |
| Push to GitHub          | Create repo on GitHub → `git remote add origin <url>` → `git push -u origin main` |

After this, you can keep updating and pushing:

```bash
git add .
git commit -m "Describe your changes"
git push
```

If you tell me your preferred project type (e.g. React, Python, Next.js), I can adjust this project and the guide for it.
