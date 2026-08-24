# PR Buddy

PR Buddy is a low-cost AI pull-request reviewer built with Python and Anthropic. It reads a bounded diff plus a small amount of relevant repository context, produces structured findings, and can maintain a single managed GitHub PR comment.

## Current contract

- Anthropic is the active provider, behind a provider abstraction.
- Repository overrides live in `.pr-buddy.yml`; `.pr-buddy.example.yml` documents the shape.
- Oversized diffs are skipped rather than truncated.
- Review states include `reviewed`, `skipped`, `unchanged`, `no_changes`, and `error`.
- Findings use stable labels such as `Likely bug`, `Possible issue`, and `Missing tests`.
- Managed comments are deduplicated using hidden metadata and are recognized only when authored by `github-actions[bot]`.
- Workflow runs produce JSON usage data and a Markdown job summary.

## Architecture

- `app/main.py` — CLI orchestration and output handling
- `app/diff_reader.py` — changed-file and bounded-diff collection
- `app/context_loader.py` — limited relevant repository context
- `app/prompt_builder.py` and `prompts/system.txt` — prompt construction and reviewer contract
- `app/providers.py` and `app/reviewer.py` — provider configuration and model execution
- `app/github_comment.py` — managed PR comment synchronization
- `app/usage_reporting.py` — usage artifacts and step summaries
- `tests/` — unit coverage for the core workflow
- `evals/` and `scripts/run_patch_evals.py` — saved public-PR evaluation bundles

Durable rollout guidance lives in [`docs/rollout-plan.md`](docs/rollout-plan.md). Architecture and decision history also exist under `memory-bank/`.

## Install

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Add `ANTHROPIC_API_KEY` to the local `.env`. Never commit `.env` or API keys.

## Run locally

Review a local diff:

```bash
venv/bin/python -m app.main --base main --head HEAD --repo-path /path/to/repository
```

Review a saved patch without posting a GitHub comment:

```bash
venv/bin/python -m app.main --patch-file evals/public_prs/vscode_305127/pr.patch
```

Use `--help` for provider, model, limit, reporting, and comment-posting options.

## Test and evaluate

```bash
venv/bin/python -m pytest
venv/bin/python scripts/run_patch_evals.py --model claude-haiku-4-5
```

Patch evaluations call the configured model and may incur API cost. Unit tests do not require a live model call.

## Reusable GitHub workflow

Repositories can call `.github/workflows/pr-review-agent.yml`:

```yaml
jobs:
  review:
    uses: JohnGeiger8/pr-buddy/.github/workflows/pr-review-agent.yml@main
    permissions:
      pull-requests: write
      contents: read
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

Optional workflow inputs include provider, model, config file, diff limit, output-token limit, and Python version. This repository's `live-pr-review.yml` is the dedicated self-test caller.

## Documentation map

- `docs/rollout-plan.md` — rollout order and live validation
- `config/review_rules.md` — default review rules
- `.pr-buddy.example.yml` — per-repository configuration example
- `memory-bank/` — architecture, decisions, context, and progress
- `AGENTS.md` — coding-agent operating instructions
