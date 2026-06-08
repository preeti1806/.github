# Git Workflow

## Why this exists

When it's just one person, keeping everything on a local machine or deploying directly works fine. As the team grows, it gets harder to track what changed, why it changed, and whether it's safe to go live. This workflow solves that without adding much overhead.

The core idea: **all changes go through branches and PRs**, so every change is visible and reversible before it hits production.

---

## Branch → Environment mapping

```
main  ──────────────────────►  Production (live)
  │
  └── dev  ────────────────►  Staging (test before live)
        │
        ├── feature/xyz     ─►  Your local machine
        ├── fix/xyz         ─►  Your local machine
        └── hotfix/xyz      ─►  Emergency only → goes to main
```

Code moves up this chain via a Pull Request. That's it.

---

## Setting up a new repo

Every repo should have:

1. A `main` branch (production) and a `dev` branch (staging)
2. Branch protection on both — require at least 1 PR approval before merging
3. A `.gitignore` suited to the language
4. A `.env.example` documenting required environment variables (never commit `.env`)

### Enabling branch protection

GitHub → Repo → Settings → Branches → Add rule:

- Branch name: `main` (repeat for `dev`)
- ✅ Require a pull request before merging
- ✅ Require 1 approval
- ✅ Dismiss stale approvals when new commits are pushed
- ✅ Do not allow force pushes

---

## Everyday workflow

### Starting new work

```bash
# Get the latest from dev
git checkout dev
git pull origin dev

# Create your branch
git checkout -b feature/add-export-to-csv
```

Branch names:
- `feature/` — new functionality
- `fix/` — bug fix
- `hotfix/` — urgent production fix
- `chore/` — dependency updates, config changes

### While working

Commit regularly rather than all at once at the end:

```bash
git add .
git commit -m "feat: scaffold export service"

git add .
git commit -m "feat: write CSV rows from payment records"
```

### Ready to merge

```bash
# Pull latest dev to catch any conflicts before the PR
git checkout dev && git pull origin dev
git checkout feature/add-export-to-csv
git merge dev

# Push and open your PR
git push origin feature/add-export-to-csv
```

Open PR on GitHub: `feature/add-export-to-csv → dev`

---

## Hotfix (urgent production issue)

A hotfix is the only time you branch from `main` rather than `dev`:

```bash
git checkout main
git pull origin main
git checkout -b hotfix/fix-payment-crash

# fix it, commit
git push origin hotfix/fix-payment-crash
```

Open two PRs: one into `main`, one into `dev`. Merge `main` first.

---

## Releasing to production

When `dev` is stable and ready:

1. Open a PR: `dev → main`
2. Get it reviewed
3. Merge
4. Optionally tag the release: `git tag v1.2.0 && git push --tags`
5. Deploy from `main`

---

## Handy commands

```bash
# See what's changed
git status

# Recent history
git log --oneline -10

# Undo last commit but keep your changes
git reset --soft HEAD~1

# Temporarily set aside changes to pull latest
git stash
git pull
git stash pop
```

---

## Common pitfalls

| Situation | What to do |
|---|---|
| Branch has diverged from dev | `git merge dev` in your branch before opening the PR |
| Accidentally committed `.env` | Remove it, rotate the secrets, force-push the branch (before merging) |
| PR is getting very large | Consider splitting or opening it as a draft early for feedback |
| Not sure if something is ready | Open a draft PR and ask for a look — no need to wait until it's perfect |
