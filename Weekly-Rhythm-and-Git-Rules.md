# Weekly Rhythm will be added here after a while

# Git Rules

Never commit directly to `main`.
Always work on a feature branch -> open a Pull Request -> merge to develop.

## Branch Naming

```
feature/ewma-volatility      - Member 1 building ewma.py
feature/data-fetcher         - Member 2 building fetcher.py
feature/returns-endpoint     - Member 3 building the /returns endpoint
feature/returns-chart        - Member 4 building the return chart
fix/garch-nan-values         - fixing a bug
```

## Daily Git Workflow

```
# 1. Always start by pulling the latest develop
git checkout develop

# 2. Switch to your branch (or create it)
git checkout feature/your-task
# or
git checkout -b feature/your-task

# 3. Do your work, then commit often
git add .
git commit -m "add compute_ewma function"

# 4. Push and open a PR
git push origin feature/your-task
# Go to Github -> New Pull Request -> base: develop
```

## Commit Message Rules
Write commits that describe what changed, not what you did with simple sentences:

```
# Good commit messages
git commit -m "add /volatility endpoint with EWMA and GARCH"
git commit -m "add compute_ewma function with annualisation"

# Bad commit messages
git commit -m "update"
git commit -m "fixed the file"
```

## Pull Request Rules
* One file or one feature per PR: small PRs are reviewed faster and break less
* Write a description: one sentence on what this PR does and why
* Tag the right person: assign the PR to the member whose files yours depends on
* Review within 24 hours: if someone opens a PR, look at it by the next day


### The Contracts Rule

Three files are shared contracts - they affect everyone:

| File | Owner | Rule |
|------|-------|------|
| `data/market.db` schema | Member 2 | Announce changes in team chat before pushing |
| `models/*.py` function signatures | Member 1 | Tell Member 3 before changing inputs/outputs |
| `backend/schemas.py` | Member 3 | Tell Member 4 before changing response shapes |

**If you need to change a contract:**  
1. Post in the team chat: "I need to change X because Y"  
2. Wait for the affected members to confirm  
3. Make the change  
4. Update this Wiki page  

---

## What to Do When There's a Merge Conflict

```bash
# Pull latest develop
git checkout develop
git pull origin develop

# Merge develop into your branch
git checkout feature/your-task
git merge develop

# Git will show conflict markers like:
# <<<<<<< HEAD
# your code
# =======
# their code
# >>>>>>> develop

# Open the file, choose what to keep, remove the markers
# Then:
git add .
git commit -m "resolve merge conflict in requirements.txt"
```

For `requirements.txt` conflicts -> **keep both sets of packages**, tell Member 2 to clean it up.  
For other conflicts -> call the other member and resolve it together.

---

## Secrets & Files Never to Commit

```
.env                  - API keys and DB paths
data/market.db        - generated locally by pipeline.py
data/raw/             - raw downloaded data
*.pkl / *.joblib      - trained model files
venv/                 - your virtual environment
__pycache__/          - Python bytecode
```

All of these are already in `.gitignore`.  
If you accidentally commit one -> post in team chat immediately, do not try to quietly fix it alone.
