# ship-github

Claude Code plugin: one skill, `/ship-github`, that gets an already-verified change onto GitHub
without dragging unrelated churn along.

Stage only the touched files (never `git add -A`) → branch if on `main` → conventional commit whose
body records what was verified → push → PR only if asked, after checking token scopes.

Pairs with [ship-socotra](https://github.com/joshlawrence-web/ship-socotra), which does the
build-deploy-test half for Socotra Enterprise Core config repos, but this skill is repo-agnostic.

## Install

```
/plugin marketplace add joshlawrence-web/ship-github
/plugin install ship-github@ship-github
```

Then `/ship-github`, or just ask to commit and push.
