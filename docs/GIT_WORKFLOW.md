# Git Workflow

## The problem this solves

Without a shared workflow, code lives on individual machines, changes go live without review, and tracking who changed what becomes impossible as the team grows. This workflow ensures every change is visible, reversible, and reviewed before it reaches production.

---

## Branch → Environment mapping

```
main  ──────────────────────►  Production (live)
  │
  └── dev  ────────────────►  Staging (test before live)
        │
        ├── feature/xyz     ─►  Developer's local machine
        ├── fix/xyz         ─►  Developer's local machine
        └── hotfix/xyz      ─►  Emergency only → goes to main
```

**Rule:** Code only moves up this chain via a Pull Request. Nobody pushes to `main` or `dev` directly.

---

## Setting up a new repo

Every new repository must:

1. Have `main` and `dev` branches
2. Have branch protection rules on both (see below)
3. Have a `.env.example` committed (never `.env`)
4. Have a `.gitignore` appropriate for the language

### Branch protection settings (apply to both `main` and `dev`)

GitHub → Repo → Settings → Branches → Add rule:

- Branch name pattern: `main` (repeat for `dev`)
- ✅ Require a pull request before merging
- ✅ Require approvals: **1**
- ✅ Dismiss stale pull request approvals when new commits are pushed
- ✅ Require status checks to pass before merging (add CI checks here when set up)
- ✅ Include administrators (no one bypasses the rules)
- ✅ Do not allow force pushes

---

## Developer workflow (day to day)

### Starting a new piece of work

```bash
# Make sure you're on the latest dev
git checkout dev
git pull origin dev

# Create your branch — name it clearly
git checkout -b feature/add-export-to-csv
```

Branch naming:
- `feature/` — new functionality
- `fix/` — bug fix
- `hotfix/` — emergency production fix
- `chore/` — dependency updates, config changes

### While working

```bash
# Commit small and often — don't wait until it's all done
git add .
git commit -m "feat: scaffold export service"

git add .
git commit -m "feat: write CSV rows from payment records"
```

### Ready to merge

```bash
# Pull latest dev in case others merged while you worked
git checkout dev
git pull origin dev
git checkout feature/add-export-to-csv
git merge dev   # resolve any conflicts here

# Push and open PR
git push origin feature/add-export-to-csv
```

Open PR on GitHub: `feature/add-export-to-csv → dev`

---

## Hotfix (production emergency)

A hotfix is the only time you branch from `main` instead of `dev`.

```bash
git checkout main
git pull origin main
git checkout -b hotfix/fix-payment-crash

# make the fix, commit it
git push origin hotfix/fix-payment-crash
```

Open **two** PRs:
1. `hotfix/fix-payment-crash → main`
2. `hotfix/fix-payment-crash → dev`

Merge `main` first, then `dev`.

---

## Releasing to production

```
dev → (PR + review) → main → deploy
```

When `dev` is stable and ready to go live:
1. Open a PR: `dev → main`
2. Get it reviewed (even if it's just a sanity check)
3. Merge
4. Tag the release: `git tag v1.2.0` and push the tag
5. Deploy from `main`

---

## Common mistakes to avoid

| Mistake | Consequence | Fix |
|---|---|---|
| Committing directly to `main` | Untested code goes live | Branch protection prevents this |
| Long-lived feature branches | Merge conflicts pile up | Merge `dev` into your branch daily |
| Committing `.env` files | Secrets exposed | Add to `.gitignore` before first commit |
| Giant PRs | Impossible to review | Open a PR early as a draft, merge small |
| Not pulling before branching | Work based on stale code | Always `git pull` before creating a branch |

---

## Useful git commands

```bash
# See what branch you're on and what's changed
git status

# See recent history
git log --oneline -10

# Undo last commit but keep the changes
git reset --soft HEAD~1

# See difference before committing
git diff

# Pull latest without losing local changes
git stash
git pull
git stash pop
```
