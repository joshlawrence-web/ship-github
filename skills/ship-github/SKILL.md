---
name: ship-github
description: Get a verified change onto GitHub — version bump, commit, push, PR, merge to main. Use when the user asks to commit, push, "ship it", or open a PR, and when another skill needs the commit-and-push chain after proving a change. Does not build, deploy or test.
---

# Get a change onto GitHub

The chain: **version bump → commit → push → PR → merge**. Only the commit is local; nothing is on
GitHub until the push, and nothing is on `main` until the merge.

Assumes the change carries **proof**. A build, a deploy, a test run — and on a change that cannot be
executed (a skill, a doc, a prompt), the user's own read of the diff is the proof. Record which one
it was and ship. Offer to go get proof only when there is none of either.

## 1. Version bump, in a plugin repo

A repo with `.claude-plugin/` publishes a plugin, and an agent loads it from
`~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/` — not from the source repo. **Without a
bump the change never reaches a running agent**, however clean the merge.

Two files carry the version and must match:

```bash
ls .claude-plugin/                                    # plugin.json, marketplace.json
grep -n '"version"' .claude-plugin/*.json
```

Bump both to the same new semver:

- **patch** — wording, a fixed command, a pruned line
- **minor** — a new step, a new skill, a new capability
- **major** — a renamed or removed skill, a changed trigger: anything that breaks an existing caller

Done when both files read the same new version and the old one appears nowhere.

## 2. Stage only what changed

`git status` is usually noisy: regenerated test responses, run logs, downloaded config, `build/`.
**Never `git add -A`** — it sweeps unrelated churn into the commit.

```bash
git status --short
git diff --stat
git add <the specific files>
```

Regenerated artifacts (saved API responses, run logs) belong in the commit only when the user wants
them as the record of the run — ask if it is ambiguous.

Done when `git diff --cached --stat` accounts for every file — the bumped JSON among them — and each
one is there on purpose.

## 3. Branch

```bash
git branch --show-current
```

On the default branch (`main`/`master`), branch before committing:

```bash
git switch -c <type>/<short-slug>
```

## 4. Commit

Conventional commit. The subject says what changed; the body carries the **proof** — what was
verified and how (deploy `isSuccess`, driver pass count, test suite) — so it travels with the change
instead of living in a chat log. Nothing was run? Say that in the body, and name what the next run
will exercise.

```bash
git commit -m "$(cat <<'EOF'
fix(rating): …

<the proof: deploy isSuccess, driver pass count, test suite — or "not executed", and what will exercise it>
EOF
)"
```

The environment supplies the `Co-Authored-By` trailer — leave it out of the message body.

## 5. Push

```bash
git push -u origin $(git branch --show-current)
```

An SSH `origin` needs no token. A pre-push hook or protected branch that rejects the push is a real
failure — report it, do not `--force`.

## 6. Pull request

A PR is a *request* to merge — opening one changes nothing on `main`. It changes nothing on the
plugin cache either, so a bumped version sitting in an open PR is still invisible to every agent.

```bash
gh auth status        # needs a token with repo scope
gh pr create --fill --base main
```

Read the token scopes first — and when they look too thin for a PR, **suspect the environment before
the token**. An agent's shell inherits `GITHUB_TOKEN` as it stood when the session launched, so a
token rotated since then is invisible to it while the good one sits in the shell profile:

```bash
gh auth status                                    # scopes as this shell sees them
grep -h 'GITHUB_TOKEN=\|GH_TOKEN=' ~/.zshrc ~/.zshenv ~/.bashrc 2>/dev/null   # scopes on disk
```

Differ? Re-export from the profile for the run rather than reporting a scope failure that no longer
exists. A genuinely unscoped token needs `gh auth refresh -h github.com -s repo`, which is
interactive — the user runs it, not you. End the PR body with:

```
🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## 7. Merge

"Ship it" means merged. Carry the chain to `main` unless the user asked for a PR to review:

```bash
gh pr merge --merge --delete-branch     # merge commit, not squash
git switch main && git pull
```

Landing on `main` is the completion criterion — an open PR is unfinished work, and for a plugin repo
the new version only becomes reachable once `main` has it.

**A merged plugin is still not a loaded plugin.** The cache only picks up the new version when the
user updates the plugin — an agent cannot do it for them. Close the report by telling them to run
`/plugin` and update to the version just shipped, and that the running session keeps the old copy
until they do.

A branch protection rule, a required review, or a failing check that blocks the merge is a real
result — report it with the PR URL and stop. Bypassing protection is the user's call, not yours.

## Report back

One line per phase that ran: version (old → new, if bumped), commit (sha + subject + file count),
push (branch + remote), PR (URL), merge (landed on `main`, branch deleted). Name anything left
uncommitted on purpose.
