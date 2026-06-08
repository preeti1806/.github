# Contributing

## Golden rules

- **Never commit directly to `main` or `dev`** — always work on a branch
- **Every change goes through a Pull Request** — no exceptions, even solo work
- **One PR per feature or fix** — keep diffs small and reviewable

---

## Branch strategy

```
main          ← production (live)
  └── dev     ← staging / integration
        └── feature/your-feature
        └── fix/bug-description
        └── hotfix/critical-fix   ← branches from main, merges to main + dev
```

| Branch | Maps to | Who merges |
|---|---|---|
| `main` | Production / live | PR from `dev`, approved by lead |
| `dev` | Staging | PR from feature branch, 1 review required |
| `feature/*` | Local dev | Opened by developer |
| `fix/*` | Local dev | Opened by developer |
| `hotfix/*` | Emergency prod fix | Lead only, merges to `main` AND `dev` |

---

## Day-to-day workflow

```bash
# 1. Always start from the latest dev
git checkout dev
git pull origin dev

# 2. Create your branch
git checkout -b feature/payment-export

# 3. Make changes, commit often
git add .
git commit -m "feat: add CSV export to payment history"

# 4. Push and open a PR into dev
git push origin feature/payment-export
```

Then open a PR on GitHub: `feature/payment-export → dev`

---

## Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add user invite flow
fix: correct tax rounding on invoices
chore: update dependencies
docs: add API auth guide
refactor: extract payment service
```

- Use present tense ("add" not "added")
- Keep the first line under 72 characters
- Reference issue numbers where relevant: `fix: correct rounding (#42)`

---

## Pull requests

- Fill in the PR template fully
- Link the related issue if one exists
- Request at least **1 reviewer** before merging
- Do not merge your own PR without a review (unless team agrees for trivial fixes)
- Delete the branch after merge

## Code review expectations

- Review within **1 working day** of being requested
- Comments should be constructive — suggest, don't just criticise
- Approve only when you are confident the code is correct
- Prefix comments: `nit:` for minor style, `blocker:` for must-fix, `q:` for questions
