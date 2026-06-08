# Contributing

We're a small team finding our footing. These guidelines exist to make collaboration easier as we grow — not to add overhead. Follow the spirit more than the letter, and improve them as we go.

---

## How we work with branches

```
main          ← what's live in production
  └── dev     ← what we're testing before it goes live
        └── feature/your-feature
        └── fix/bug-description
```

The idea is simple: work on your own branch, open a PR into `dev`, and we review before it goes live. This makes it easy to see what's changing and roll back if something breaks.

| Branch | Purpose |
|---|---|
| `main` | Production — stable code only |
| `dev` | Staging — where we test before releasing |
| `feature/*` | New work |
| `fix/*` | Bug fixes |
| `hotfix/*` | Urgent production fix — goes straight to `main` |

---

## Day-to-day flow

```bash
# Start from the latest dev
git checkout dev
git pull origin dev

# Create your branch
git checkout -b feature/payment-export

# Work, commit as you go
git add .
git commit -m "feat: add CSV export to payment history"

# Push and open a PR into dev
git push origin feature/payment-export
```

Try to keep branches short-lived — smaller PRs are much easier to review than large ones.

---

## Commit messages

A simple format that makes the history readable:

```
feat: add user invite flow
fix: correct tax rounding on invoices
chore: update dependencies
docs: add API auth guide
```

Just pick the closest type and describe what you did. Don't overthink it.

---

## Pull requests

- Open a PR when your work is ready for a second pair of eyes
- Request a reviewer — even a quick look helps catch things
- The PR template has a short checklist; fill in what's relevant
- After merging, delete the branch to keep things tidy

Code review is about improving the work together, not gatekeeping. Comments should be helpful and specific. If something is minor, prefix it with `nit:` so the author knows it's not a blocker.

---

## What to avoid

- Avoid pushing directly to `main` or `dev` — branch protection is there to help, not to get in the way
- Don't commit `.env` files or credentials — use `.env.example` to document what's needed
- If something breaks, raise it quickly — we'd all rather know early
