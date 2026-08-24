# Agent operating guide

## Read first

1. `README.md`
2. `memory-bank/aiContract.md`, `memory-bank/architecture.md`, and `memory-bank/decisions.md`
3. `config/review_rules.md` and `prompts/system.txt` for reviewer-behavior changes
4. Relevant source and tests

Project behavior belongs in source and tests; architecture and decisions belong in README, `docs/`, or `memory-bank/`. Keep this file focused on how to operate.

## Working rules

- Preserve explicit review states, fixed finding labels, bounded context, and managed-comment deduplication unless a requested change updates the contract.
- Keep provider-specific behavior behind the provider abstraction.
- Make small changes and add or update focused tests for behavior changes.
- Do not make live model calls, post PR comments, or run paid patch evaluations without explicit approval.
- Never expose or commit `.env`, API keys, GitHub tokens, model prompts containing secrets, or generated eval output.
- Preserve unrelated uncommitted changes.

## Commands

Use the existing environment when available:

```bash
venv/bin/python -m pytest
venv/bin/python -m app.main --help
```

Patch evaluation is optional and requires explicit approval because it calls a model:

```bash
venv/bin/python scripts/run_patch_evals.py --model claude-haiku-4-5
```

## Completion checks

- Unit tests pass for code changes.
- CLI and workflow interfaces remain synchronized with README and examples.
- Changes to review semantics update tests, prompt/rules documentation, and durable architecture or decisions when warranted.
- No external comments, commits, pushes, or paid model calls occur without approval.
- Report commands run, results, and any validation not performed.
