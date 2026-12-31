# Publish from the PyCharm terminal on macOS

Start in the complete tested project containing app.py, web and data. The update archive alone is incomplete. Skip installation or authentication steps already completed. Use a private repository while reviewing feed redistribution terms in coverage.csv and SOURCES.md. Verify that the folder has no private employee data or secrets.

```bash
git --version
gh --version
```

If GitHub CLI is missing and Homebrew is available, use `brew install gh`. Alternatively install from https://cli.github.com/. Sign in through the browser.

```bash
gh auth login --hostname github.com --web --git-protocol https
gh auth setup-git
gh auth status
python3 -m unittest discover -s tests -v
```

Choose one path below. If Git asks for an author, set the local name with `git config user.name "Sachet Sandeep Utekar"` and set `git config user.email "YOUR_VERIFIED_OR_NOREPLY_EMAIL"` using your GitHub settings. Retry the commit.

## A. New local project and new GitHub repository

```bash
git init -b main
git add .
git status --short
git diff --cached --stat
git commit -m "Build ShiftReach AI v1.4 with commute, workforce and site analysis"
gh repo create ShiftReachAI --private --source=. --remote=origin --push
gh repo view --web
```

## B. New local project and an existing empty GitHub repository

Use the repository URL shown by GitHub. Substitute the owner and repository name before running the commands.

```bash
git init -b main
git add .
git status --short
git commit -m "Add ShiftReach AI v1.4"
git remote add origin https://github.com/YOUR_USERNAME/ShiftReachAI.git
git remote -v
git push -u origin main
```

## C. Your PyCharm project is already a clone

```bash
git remote -v
git branch --show-current
git status --short
git add .
git diff --cached --stat
git commit -m "Update ShiftReach AI to v1.4"
git pull --rebase
git push
```

Check the remote and branch before committing. If the branch has no upstream, use `git push -u origin HEAD` after confirming there is no conflicting remote history. If rebase reports conflicts, resolve them in PyCharm, stage only the resolved files and run `git rebase --continue`. Use `git rebase --abort` to cancel the rebase.

## D. GitHub already has a README, license or other commits and your local folder has no Git history

From the complete app folder, clone into a separate sibling folder. Review the dry run, including any README or license changes. Preserve customized files by merging them in PyCharm.

```bash
gh repo clone YOUR_USERNAME/ShiftReachAI ../ShiftReachAI-github
rsync -avn --exclude='.git' --exclude='.idea' --exclude='.venv' --exclude='venv' --exclude='__pycache__' --exclude='.env*' --exclude='*.zip' --exclude='*.log' ./ ../ShiftReachAI-github/
```

After reviewing it, rerun the rsync command with `-av` instead of `-avn`. Then use the following.

```bash
cd ../ShiftReachAI-github
python3 -m unittest discover -s tests -v
git add .
git status --short
git diff --cached --stat
git commit -m "Add ShiftReach AI v1.4"
git push
```

## Verify

```bash
git status
git log -1 --oneline
git ls-files data | wc -l
gh repo view --web
```

The data directory is required. The bundled files fit GitHub's individual file size limit. The full ZIP is larger, so leave ZIP archives outside the commit. Never force-push over existing work. GitHub stores this project. Running the Python server remains a separate step.
