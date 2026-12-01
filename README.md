# Zero-Trust Verification

Zero-Trust Verification is a Claude Code plugin for specifying, implementing, auditing, and merging software changes. The Verification Manifest gives each acceptance behavior a stable ID. The plugin uses those IDs to connect requirements to tests, audit findings, and production events.

Agents help draft specs and review changes. The suite uses reproducible evidence, such as test results, mutation runs, and build status, when a check can determine whether a change meets the spec.

![Zero-Trust Verification manifest loop: spec generation emits the Verification Manifest, which binds Autopilot execution and mutation gates, codebase health audits, bounded remediation, and production triage](docs/assets/architecture.png)

## What the plugin does

| Domain | What it does |
| --- | --- |
| [Spec generation](./plugins/zero-trust/skills/spec) | Turns requirements into a spec and Verification Manifest. Completeness rules gate finalization. A human confirms critical money and authorization requirements. |
| [Autopilot](./plugins/zero-trust/skills/autopilot) | Plans and implements the work, runs tests and independent reviews, and opens one draft pull request per story. Its determinism gate repeats tests five times. It supports GitHub and Bitbucket Data Center. |
| [Codebase health](./plugins/zero-trust/skills/cleanup-audit) | Audits dead code, duplication, flaky or weak tests, observability, transactional integrity, security, and critical user journeys. To confirm a fix, `/verify` reruns the closing test five times. |
| [Marshal](./plugins/zero-trust/docs/marshal) | Runs the build on the rebased merge candidate and processes merges in sequence. This catches changes that pass separately and fail together. |
| [Org memory](./plugins/zero-trust/docs/org-memory) | Indexes committed project records such as glossaries, architecture decisions, and manifests. Its read-only CLI and MCP server enforce repository access on each query. |
| [Triage](./plugins/zero-trust/skills/triage) | Reads production events within a bounded time window and matches them to manifest journeys and behaviors. It produces a resumable incident spec. The default input is OpenTelemetry JSON. CloudWatch and Dynatrace use adapters. |

The suite also supports these workflows.

- **Mutation testing.** Autopilot’s D6.5 gate changes code in a disposable worktree and checks whether tests catch the change. A surviving mutant on a changed line blocks that gate. The PR gate reports results for critical paths in comments. [ADR 0016](./docs/adr/0016-mutation-testing-first-class-gate.md)
- **Remediation.** `/remediate` converts confirmed audit findings into a spec and sends it to Autopilot. The workflow checks for duplicate work and limits recursive remediation. A human reviews the resulting PR. [ADR 0017](./docs/adr/0017-remediation-loop-wiring.md), [ADR 0018](./docs/adr/0018-remediation-ratchet-guards.md)
- **Health loop.** `/health-loop` runs an attended audit in waves. It merges each wave under the configured approval rules, then verifies the merged result with `/verify --strict`. A regression or an increase in the tracked findings stops the run. [ADR 0024](./docs/adr/0024-health-loop-attended-wave-drain.md)
- **Outcome measurement.** Marshal reports DORA metrics, and the audit reports what share of critical journeys has instrumentation. Each metric identifies whether it comes from a deterministic check or agent judgment. These reports are advisory. [ADR 0023](./docs/adr/0023-outcome-measurement-report-only.md)
- **System-design coverage.** The manifest records where a control runs, such as the app, gateway, or service mesh. The audit verifies in-repository controls and reports externally owned controls as outside its scope. [ADR 0021](./docs/adr/0021-manifest-control-locus.md), [ADR 0022](./docs/adr/0022-out-of-scope-by-declaration.md)

## The Verification Manifest

A spec ships with a machine-readable manifest. It records acceptance behaviors in Given/When/Then form, the user journeys they belong to, their criticality, the signals the implementation must emit, and any idempotency requirements. A spec can also use the optional `locus` field to name the system that owns a control.

Spec generation writes the manifest. Autopilot maps implementation tasks to behavior IDs, and the audit checks the implementation against the manifest. Triage uses the same IDs and event names to trace a production incident back to the affected journey. The [manifest specification](./docs/specs/verification-manifest-v1.md) defines the schema.

## Install

The plugin requires [Claude Code](https://claude.com/claude-code). Clone the repository and link the plugin into Claude Code’s skills directory.

```bash
git clone https://github.com/bmjcoding/zero-trust-verification.git
ln -s "$(pwd)/zero-trust-verification/plugins/zero-trust" ~/.claude/skills/zero-trust
```

Restart Claude Code and run `claude plugin list` to confirm that `zero-trust@skills-dir` loaded. To update, run `git pull` in the clone and restart Claude Code. To pin a release, check out its Git tag.

For one session, you can run `claude --plugin-dir /path/to/clone/plugins/zero-trust` if your managed settings allow sideloading. The skills directory is the supported installation path.

If you installed the plugin from the old marketplace in v2.0.x or earlier, run these commands before linking the clone.

```
/plugin uninstall zero-trust
/plugin marketplace remove zero-trust-verification
```

For a v1.x installation, uninstall the separate `spec-gen`, `autopilot`, `codebase-health`, `marshal`, `org-memory`, and `triage` plugins. The consolidated plugin keeps their command names.

## Run the self-tests

From the repository root, run the suite with Bash. The Python checks use [uv](https://docs.astral.sh/uv/) and the plugin’s checked-in lockfile. The shell tooling supports Bash 3.2 and later.

```bash
bash scripts/suite_self_test.sh
SUITE_STRICT=1 bash scripts/suite_self_test.sh
```

The suite runs the manifest validator, each domain’s self-tests, and the cross-domain contract checks. For contract checks with a negative test, the suite plants a violation and confirms that the check fails. The default run reports any sections it skipped. Strict mode, which CI uses, fails on skips. Install `uv`, `jq`, `ruff`, and `jscpd` for the strict run.

## Test and check IDs

| Prefix | Meaning | Where to look |
| --- | --- | --- |
| `V<n>` | Cross-domain contract check | [Root lint script](./scripts/lint_consistency.sh) |
| `L<n>` | Autopilot or spec-generation contract check | [Autopilot lint](./plugins/zero-trust/skills/autopilot/scripts/lint_consistency.sh), [spec-generation lint](./plugins/zero-trust/scripts/lint_spec_gen.sh) |
| `T`, `HD`, `HG`, `H50`, `W345-*`, `AV3-x.n` | Autopilot self-test assertions | [Autopilot self-test](./plugins/zero-trust/skills/autopilot/scripts/self_test.sh) |
| `AP-x` | Autopilot review finding cited in a behavior contract | [Autopilot lifecycle](./plugins/zero-trust/skills/autopilot/references/lifecycle.md) |
| `CH-x` | Codebase-health manifest checks | [Codebase-health self-test](./tests/codebase-health/self_test.sh) |
| `MT-x` | Mutation-testing gate | [Mutation adapter](./plugins/zero-trust/skills/cleanup-audit/scripts/mutation_adapter.sh) |
| `RL-x` | Remediation-loop item | [Remediation loop reference](./plugins/zero-trust/skills/cleanup-audit/references/remediation-loop.md) |
| `SD-x`, `OM-x`, `OWM-x` | System-design coverage, outcome measurement, and org-memory items | [Specifications](./docs/specs/) |
| `MG`, `TR-x` | Marshal real-backend tests and triage items | [Marshal self-test](./plugins/zero-trust/scripts/self_test_marshal.sh), [triage self-test](./plugins/zero-trust/scripts/self_test_triage.sh) |
| `HC-n` | Spec-generation or Autopilot hard contract | [Spec skill](./plugins/zero-trust/skills/spec/SKILL.md), [Autopilot skill](./plugins/zero-trust/skills/autopilot/SKILL.md) |
| `MS §n`, `DL-###` | Manifest specification section and per-manifest decision-log entry | [Manifest specification](./docs/specs/verification-manifest-v1.md) |
| `A–H` | Historical remediation findings retained in script comments | [Cleanup-audit scripts](./plugins/zero-trust/skills/cleanup-audit/scripts/) |

## Repository layout

| Path | Contents |
| --- | --- |
| [`plugins/zero-trust/`](./plugins/zero-trust/) | The installable plugin, including commands, agents, skills, scripts, schemas, and the org-memory MCP server |
| [`scripts/`](./scripts/) | The suite entry point, cross-domain lint, and shared test scripts |
| [`tests/`](./tests/) | Manifest fixtures and codebase-health tests |
| [`docs/adr/`](./docs/adr/) | Architecture decisions, including proposals that were superseded |
| [`docs/specs/`](./docs/specs/) | Specifications and test coverage records |
| [`CONTEXT.md`](./CONTEXT.md) and [`CHANGELOG.md`](./CHANGELOG.md) | Shared terminology and release history |

## License

Copyright © 2026 Bailey Jones. Distributed under the [Apache License, Version 2.0](./LICENSE).
