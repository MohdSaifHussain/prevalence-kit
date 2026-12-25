# prevalence-kit project guide for agents

These instructions apply throughout this repository. Read them at the start of each session.
Use the files in the current checkout. Recheck them after changing branches. Keep this guide
in step with the project when its architecture or rules change.

## Before changing anything

1. Read [README.md](README.md) for the shipped product and [PROJECT_CHARTER.md](PROJECT_CHARTER.md)
   for binding scope, amendments, hard rules (§5), validation (§6) and honest limits (§8).
   [The vision](prevalence-kit-VISION.md) explains the original proposal. Phase 0 corrected it.
   Follow the ratified charter and its amendments wherever the two differ.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and the working rules in
   [CLAUDE.md](CLAUDE.md). Check the relevant contract, its outcome and later decisions below.
   Some handoff notes describe earlier milestones. Verify current status against the record,
   source, tests and Git history.
3. Check the branch, working tree and applicable instructions. Preserve others' edits. Trace the
   requested change through the code, operator output, tests and recorded claims before editing.
4. Follow the project's manual approval process. The director rules on scope and judgment calls,
   authorizes pushes and runs phase close. Use the authority already given for the task. For an
   unresolved choice, give numbered options and a recommendation. Record the ruling before
   building. Keep independent review separate. Never close your own findings.

## Follow a measurement

The offline Python CLI measures the share of a defined population that violates a policy.
Humans supply labels. Deterministic math produces estimates. Keep AI out of the evidence path.
No runtime network calls or telemetry. Use synthetic examples for development. Keep run keys,
private data and unsealed content out of commits, logs and chat.

The six commands live under [src/prevalence_kit](src/prevalence_kit/). Start at `cli.py` and
follow the workspace and step handling in `run.py`.

| Command | Main files | What to protect |
|---|---|---|
| `plan` | `plan.py`, `canonical.py` | Validate and hash the plan before observing results. Require an explicit interval compatible with its design. |
| `sample` | `sampling.py`, `stratified.py` | Reproduce the draw from the recorded seed across supported Python versions. Respect the registered frame and allocation. Warn when a stratified interval may be unavailable. |
| `ingest-labels` | `run.py`, `seal.py`, `ledger.py` | Seal content in Fernet chunks. Bind the ordered manifest and count to the hash-linked JSONL ledger. Allow safe previews only. Log every explicit unseal. |
| `estimate` | `estimators.py`, `stratified.py`, `coverage.py` | Apply the registered method. Refuse unsupported combinations with a named reason from `errors.py`. |
| `verify` | `verify.py` | Check the chain, step order, plan, sample redraw, labels, seals, method and recomputed estimate. Shared estimation code limits what recomputation proves. |
| `emit-report` | `report.py` | Preserve stamped JSON and Markdown, hashes, method disclosures and the mandatory Honest Limits block. |

- Simple random sampling supports `wilson` and `clopper_pearson`. Stratified plans use
  `design_wilson` or `design_korn_graubard`. There is no default. Never substitute methods.
- At rare rates, Wilson and both design intervals can fall below nominal coverage. A zero
  design standard error can leave no interval. State the conditions behind every quoted rate.
- Rogan–Gladen correction treats pre-registered sensitivity and specificity as known. Preserve
  the supported method restrictions, refusal reasons, raw bounds and any clamping disclosure.
- Verification establishes internal consistency. It cannot independently validate the estimator,
  repair biased labels or fix a poor sampling frame. Keep sampling uncertainty distinct from
  label quality. Avoid claims of regulatory compliance or production deployment.

## Where to find the record

Read the relevant documents in full before relying on a rule or changing a claim.

- **Origins** — [Prior art](docs/PRIOR-ART.md), [Phase 0 verification](docs/PHASE-0-VERIFICATION.md),
  [rulings queue](docs/RULINGS-QUEUE.md) and [ratification](docs/RATIFICATION.md).
- **Engineering record** — [Decisions](docs/DECISIONS.md), [corrections](docs/CORRECTIONS.md),
  [findings](docs/FINDINGS.md), [standards](docs/STANDARDS.md) and [tripwires](docs/TRIPWIRES.md).
- **Evidence chain** — [Phase 1 contract](docs/contracts/PHASE-1-CONTRACT.md),
  [review stop](docs/contracts/PHASE-1-REVIEW-STOP.md) and [V1 proposal](docs/contracts/PHASE-1-V1-PROPOSAL.md).
- **Statistics** — [Phase 2 contract](docs/contracts/PHASE-2-CONTRACT.md) and
  [hand run](docs/contracts/PHASE-2-HAND-RUN.md). Check which implementation actually produced
  each reference value in [r](r/) and [svy](svy/). Keep the svy environment separate.
- **Publication** — [Phase 3 contract](docs/contracts/PHASE-3-CONTRACT.md),
  [history review](docs/contracts/PHASE-3-HISTORY-REVIEW.md) and [rehearsal](docs/contracts/PHASE-3-REHEARSAL.md).
  Check the outcome for carried items, including O-14, O-15 and Q-2.
- **Operator experience** — [SOP](docs/SOP.md), [examples](examples/),
  [release notes](docs/RELEASE-NOTES-1.0.0.md) and [changelog](CHANGELOG.md).

## Change the code and its record together

- Use plain English, short sentences and common words. Keep operator messages ASCII. Follow
  Ruff's configured 100-column limit and strict mypy checks.
- Follow the admission rule in DECISIONS. Record material choices, alternatives and reasons.
  Log charter changes in its amendment table. Preserve dated readings, including the rulings
  queue, Phase 1 review stop and Phase 2 hand run. Record errors in CORRECTIONS with the date
  and direction of the change. Keep [TIME-LOG.txt](TIME-LOG.txt) append-only.
- Pin methods, formats and controls to official primary sources in STANDARDS. Use versioned
  references. Cite papers without committing their text. Validate estimators against authoritative
  results before shipping. State exactly what each witness checks.
- Derive numbers from artifacts. Use the consumer's parser for structured files. Check what a
  test actually reads. Give each refusal a named reason, an actionable fix and both positive
  and negative controls. Reproduce the real failure and assert the precise reason.
- Preserve evidence and Git history. Report security issues privately as described in SECURITY.
  Keep release tags, publishing and visibility changes separately authorized.

## Credit Codex contributions

When Codex contributes to a change, include this exact line once at the end of the commit
message, including commits made through GitHub tools and the final squash message.

```text
Co-authored-by: Codex <noreply@openai.com>
```

Keep the original author and all other trailers. Leave one blank line between the message
body and the trailer block. Check the resulting commit on the target branch. Do not rewrite
published history to add credit or claim work Codex only reviewed or merged.

See [OpenAI's Codex attribution instructions](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/ext/git-attribution/src/world_state.rs#L18-L21).

## Review dependencies and pull requests

1. Inspect the diff, reviews and checks at the exact PR head. Recheck after conflict resolution.
2. Match runtime pins in `pyproject.toml` and `requirements.in`. Regenerate `constraints.txt`
   with the documented pip-compile command. Verify a clean hash-enforced install, the container
   and the SBOM input. For sealing changes, check charter §5.1, SECURITY, S-5.1 and compatibility
   with existing synthetic runs.
3. Match tool pins to S-6. Resolve action tags to full upstream commit SHAs. Check action inputs,
   runtimes and S-5.4 or S-5.4a. The gate tripwire does not cover every release action.
4. Verify the combined tree and final CI results. Release publication needs its own rehearsal.

## Run the full gate

From the repository root, use an isolated environment with `python -m pip install -e ".[dev]"`.
Run all seven checks after the final edit, including documentation edits. Compare these commands
with [the workflow](.github/workflows/gate.yml) and the machine-read block in CLAUDE.md.

```sh
ruff check .
ruff format --check .
mypy --strict src
mypy
python tools/check_claims.py --selftest
python tools/check_claims.py
pytest
```

Keep both mypy commands. The second covers tests too. Do not add `-q` to pytest because the
configuration already sets it and the count is evidence. Run `python tools/check_tripwires.py`
for offline baselines. Reserve the live `--check` for the phase-close procedure. Check the
Python matrix in CI. Report what changed, checks run, counts and skips, and remaining findings
by name and severity. State which checks you could not run.
