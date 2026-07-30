---
name: ship-github
description: Commit and push a verified change, and open a PR if asked. Use when the user asks to commit, push, "push this up", "get this on GitHub", or open a PR — including straight after a deploy-and-test run has proven the change. Does not build, deploy or test.
---

# Get a change onto GitHub

Assumes the change is already proven. If it has not been built and tested, say so and offer to do
that first — do not push unverified work without the user saying to.

## 1. Stage only what changed

`git status` is usually noisy: regenerated test responses, run logs, downloaded config, `build/`.
**Never `git add -A`** — it sweeps unrelated churn into the commit.

```bash
git status --short
git diff --stat
git add <the specific files>
```

Regenerated artifacts (saved API responses, run logs) belong in the commit only when the user wants
them as the record of the run — ask if it is ambiguous.

## 2. Branch

```bash
git branch --show-current
```

On the default branch (`main`/`master`), branch before committing:

```bash
git switch -c <type>/<short-slug>
```

## 3. Commit

Conventional commit. The subject says what changed; the body says what was verified and how (test
counts, deploy result), so the proof lives with the change.

```bash
git commit -m "$(cat <<'EOF'
fix(rating): …

<what was verified: deploy isSuccess, driver pass count, test suite>

Co-Authored-By: Claude Opus 5 (1M context) <noreply@anthropic.com>
EOF
)"
```

## 4. Push

```bash
git push -u origin $(git branch --show-current)
```

An SSH `origin` needs no token. A pre-push hook or protected branch that rejects the push is a real
failure — report it, do not `--force`.

## 5. PR, only if asked

```bash
gh auth status        # needs a token with repo scope
gh pr create --fill --base main
```

Read the token scopes before offering a PR: a read-only `GITHUB_TOKEN` will fail, and a `GH_TOKEN`
with `repo` may be set separately in the environment. End the PR body with:

```
🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## Report back

Two lines: commit (sha + subject + file count) and push (branch + remote). PR URL if one was opened.
Name anything left uncommitted on purpose.
