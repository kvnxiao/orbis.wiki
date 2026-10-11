# Instruction loading and conformance review

Status: Accepted; integration awaits developer merge of [PR 93](https://github.com/kvnxiao/orbis/pull/93).

Scope: Repository instruction placement, README guidance, and package conformance review across agent hosts.

## Decision

Keep universal repository rules in `AGENTS.md` and load coordination procedures through `work-issue`. Keep the local `write-readme` skill as the entry point for Orbis README guidance. This extends [Specification and plan workflows](Global-specification-workflows), which assigns common specification, planning, and execution procedures to global skills. These are instruction packages installed in the agent host and shared across repositories.

Move the coordination definitions into `work-issue`:

- Issue-backed work uses a GitHub issue to track changes to package behavior. PR-only work delivers documentation, tooling, or changes within an approved package contract through a pull request alone.
- The Current handoff table at the top of an issue records authorization, work, blockers, and the next action.
- A checkpoint comment on the issue records paused work, a delivery, or approved design decisions.

Authorization boundaries, file ownership, domain-rule loading, and restrictions on delegates remain in `AGENTS.md`, which every repository agent loads.

Conformance review checks a package implementation against its specification and checks whether the specification covers its public behavior. Apply the same procedure on every host:

- Supply resolved paths to `verify-conformance`, `write-spec`'s `references/spec-format.md`, applicable domain rules, and their references whose Read when conditions match the change. Reviewers read those files directly.
- In Codex, omit the conformance reviewer's skill catalogue through `skills.include_instructions = false`.
- In Claude Code, disable the conformance reviewer's `Skill` tool while preserving direct file reads and repository instructions.
- On Pi and other hosts without delegates, perform the same conformance check in the main session and disclose that the review is not independent. The main session retains skill discovery.

When a reviewer profile or delegation is unavailable, follow global `review-changes` to select an available reviewer or perform the check in-session. A missing required skill stops dependent review and delivery until its instructions are available. The loading changes preserve the conformance procedure's evidence requirements, coverage checks, discrepancy classifications, and verdicts.

## Rationale and alternatives

The developer approved the complete design and required the conformance procedure to apply across all harnesses. Host-specific configuration changes control how a reviewer loads instructions; they do not change what it reviews.

| Decision | Alternatives explored | Outcome and rationale | Follow-up |
| --- | --- | --- | --- |
| README guidance | Retain the local entry point or remove it as part of skill consolidation. | Retain `write-readme`. It provides the route to repository-specific README guidance without duplicating the global review procedure. | Reconsider only if another installed workflow provides the same discovery and checks. |
| Coordination definitions | Keep work-path and handoff definitions in every agent's startup context or load them through `work-issue`. | Move them to `work-issue`. Delegates continue to receive universal rules and bounded assignments. | Keep authorization and ownership rules available to every agent. |
| Conformance instruction loading | Retain catalogue-based discovery for the dedicated reviewer or provide explicit paths and direct reads. | Provide explicit paths, omit the Codex catalogue, and disable Claude's `Skill` tool for this role. The assigned review procedure remains available without general skill discovery. | Keep the paired definitions equivalent and supply all required paths. |
| Hosts without delegates | Depend on a native reviewer profile or run the same procedure in-session when delegation is unavailable. | Use the global review fallback and disclose the absence of independent review. The developer requires conformance coverage on every host. | Report actual coverage and host limitations; do not describe an in-session check as independent. |

## Verification and limits

Repository checks and independent review passed for the implementation in [PR 93](https://github.com/kvnxiao/orbis/pull/93). The Codex and Claude definitions passed static validation and have equivalent review instructions. The revised loading settings have not been tested in fresh live host sessions. Claude and Pi runtime behavior remains unverified.

Estimates of tokens in loaded instructions support the loading change but do not measure model recall or billed tokens. Equivalent written obligations and successful repository checks do not establish equivalent review quality; concrete omissions should trigger a focused correction.

## References

- [Repository review rules](https://github.com/kvnxiao/orbis/blob/e42f2ee36147ad167b6a6badce94573e7c705514/.agents/shared/review.md)
- [Conformance procedure](https://github.com/kvnxiao/orbis/blob/e42f2ee36147ad167b6a6badce94573e7c705514/.agents/skills/verify-conformance/SKILL.md)
- [Development workflow](https://github.com/kvnxiao/orbis/blob/e42f2ee36147ad167b6a6badce94573e7c705514/docs/development-workflow.md)
