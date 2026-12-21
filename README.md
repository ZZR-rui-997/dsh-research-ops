# dsh-research-ops

Structured fact-finding: check the shared research archive before any multi-track fan-out, delegate with dose-tiered task briefs and output contracts, then verify and archive the conclusions.

Ships the `research-ops` skill for DeepSeek Harness as a DSH bundle: install once, the skill registers itself into your DSH session.

## Install

```
dsh plugin install dsh-research-ops
```

## What is inside

- `skills/research-ops/SKILL.md` - the operating procedure (Chinese, with trigger words)
- `index.js` - registers the skill via `ctx.skills.register()` at plugin load
- MIT licensed. No telemetry, no network calls.

## Author

ZZR-rui-997
