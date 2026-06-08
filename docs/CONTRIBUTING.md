# How we work

## Branches

```
main   ← production (live)
dev    ← what's being worked on / tested
```

Work on a branch off `dev`, open a PR when ready, merge into `dev`. When `dev` is stable, PR it into `main` to deploy.

```bash
git checkout dev
git pull origin dev
git checkout -b feature/your-work

# ... make changes ...

git add .
git commit -m "feat: describe what you did"
git push origin feature/your-work
```

Branch names: `feature/`, `fix/`, `hotfix/`

## Commits

```
feat: add something new
fix: correct a bug
chore: update deps or config
```

Keep it short and descriptive — future you will thank present you.

## PRs

Even working solo, a PR into `dev` (and eventually `main`) is worth it — it creates a record of what changed and why, and makes it easy to roll back.

## Hotfix

If something breaks in production:

```bash
git checkout main
git pull origin main
git checkout -b hotfix/description
# fix it
git push origin hotfix/description
```

Open PRs into both `main` and `dev`.
