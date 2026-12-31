# AI Quality Gates

[繁體中文](README.md)

An executable Python reference for constraining AI-assisted development with specifications, automated tests, measurable engineering gates, and bounded agent loops.

The repository implements unit and integration tests, Gherkin acceptance tests, a command-boundary QA smoke, branch coverage, mutation testing, cyclomatic complexity, module-size limits, dependency contracts, static analysis, supply-chain checks, and GitHub CI. A fail-closed `loop-policy.toml` adds iteration, time, token, isolation, independent-verifier, human-approval, and stopping constraints. It does not claim that metrics prove correctness.

## Quick start

Windows:

```powershell
pwsh -NoProfile -File tools\bootstrap_dev.ps1
pwsh -NoProfile -File tools\dev_check.ps1 -Quick
pwsh -NoProfile -File tools\dev_check.ps1
```

Linux or WSL:

```bash
bash tools/bootstrap_dev.sh
bash tools/dev_check.sh
bash tools/mutation_check.sh
```

The full gate writes machine-readable evidence to `artifacts/`. See the [engineering principles](docs/engineering-principles.md), [quality gate rationale](docs/quality-gates.md), [bounded Loop Engineering policy](docs/loop-engineering.md), and [architecture](docs/architecture.md).

## Global Cursor governance

The Python thresholds in this repository must not be copied blindly into every stack. The portable contract is: discover the repository's own gate, run it, retain evidence, and never claim verified completion over a missing or failing gate. The global Cursor adapter resolves the active repository dynamically, so it covers both existing and future cloned or initialized repositories without writing configuration into each one:

```powershell
python tools/install_cursor_global.py --dry-run --trusted-github-owner <your GitHub owner>
python tools/install_cursor_global.py --trusted-github-owner <your GitHub owner>
```

See [Cursor global governance installation](docs/cursor-global-governance.md) for detection order, safety boundaries, overrides, and rollback.

## Related tools

These five repositories each govern a different layer of AI coding. Use one on its own, or stack them:

| Layer | Repo | What it does |
| --- | --- | --- |
| Supply chain | [SkillSpector](https://github.com/SanHsien/SkillSpector) | Scan before installing: vulnerability and malicious-pattern detection for agent skills, with a risk score and a `SAFE` / `CAUTION` / `DO_NOT_INSTALL` verdict |
| Dispatch decision | [agent-advisor](https://github.com/SanHsien/agent-advisor) | Risk-gated routing -- `solo`, `delegate`, `audit`, `full`: whether to delegate at all, and to whom |
| Action interception | [harness-guard](https://github.com/SanHsien/harness-guard) | Agent runtime hooks that actually block dangerous commands, unevidenced claims, and commits over red tests |
| Output quality | **AI Quality Gates (you are here)** | Executable specs and quantified thresholds: coverage, mutation, cyclomatic complexity, dependency structure, bounded loop policy |
| Delivery lifecycle | [paulsha-cortex](https://github.com/SanHsien/paulsha-cortex) | Multi-agent lifecycle: Candidate -> Verify -> Independent Review -> Delivery -> CompletionRecord |

Adjacent but different layers: [agent-governance-toolkit](https://github.com/SanHsien/agent-governance-toolkit) governs autonomous agents once they are deployed -- policy enforcement, zero-trust identity, sandboxing, tamper-evident audit records -- not the coding agent that writes them. [opencodex](https://github.com/SanHsien/opencodex) is a provider proxy that decides which LLMs these agents can run on. It does not constrain agent behaviour.

## Multi-agent pipeline

This repo is part of the [agent-relay](https://github.com/SanHsien/agent-relay) multi-agent dispatch and verification pipeline (Phase 3: Acceptance Closure, serving as the executable specifications, coverage, and mutation gate).

Gate commands are defined in the `[verification]` section of [loop-policy.toml](loop-policy.toml):

- **Quick gate (invoked by agent-relay)**: `pwsh -NoProfile -File tools/dev_check.ps1 -Quick`
  - agent-relay's `dispatch.verify` reads and executes `quick_gate` from `loop-policy.toml` only when `"command"` is set to `"loop-policy"` or `"auto"`.
- **Full gate (local maintainer verification or CI)**:
  - Windows: `pwsh -NoProfile -File tools/dev_check.ps1`
  - Linux / WSL: `bash tools/dev_check.sh`
- **Mutation gate**:
  - Windows: `pwsh -NoProfile -File tools/dev_check.ps1 -Mutation`
  - Linux / WSL: `bash tools/mutation_check.sh`

### Exit Code Semantics

- **Quick gate returns `0` (PASS / GREEN)**: Indicates that compile, ruff, mypy, lint-imports, loop policy, pytest, behave, qa smoke, xenon, and module size all passed.
- **Full gate returns `0` (PASS / GREEN)**: In addition to the Quick checks, coverage (including branch coverage), documentation links, pip-audit, build, and artifacts (`artifacts/coverage.json`, `artifacts/junit.xml`, and `artifacts/quality-summary.json`) all passed.
- **Non-zero (FAIL / RED)**: Any check fails or throws an error; execution terminates immediately with diagnostic output, preventing unverified deliverables from proceeding.

The protocol spec and the index of all related repos live in [agent-relay](https://github.com/SanHsien/agent-relay).

## License

[MIT](LICENSE)

### Position on AI training

This project is MIT-licensed, and anyone may use it under that license. What follows is the author's wish, not a license condition.

AI companies that train on public knowledge should give the public fair access to the results. I object to training on public work while restricting legitimate public research, or offering the most capable models only to a select few. I ask companies that do this not to train on this project, or to change their practices first.

Inspired by [MITNC 1.1](https://github.com/the-shop/mitnc). This project does not use that license.
