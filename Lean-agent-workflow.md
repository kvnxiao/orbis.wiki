# Lean agent workflow

Status: Accepted; plan storage, contract-skill routing, and Model lookup are superseded by [Specification and plan workflows](Global-specification-workflows)

Scope: How agent sessions load repository instructions, record issue state, publish checkpoints and decision records, and read this wiki.

## Decision

Orbis keeps each kind of record on one surface. The repository stores current state, GitHub issues and the Project store plans and progress records, and this wiki stores repository-wide decision records. Agent instructions link each rule at the step that needs it, so a session reads only the rules it uses.

- Every development request, including one that names a specialist skill, starts in the `work-issue` skill. It is a short card that finds the target, classifies it, routes it, and delivers. Shared rules are read at the step that uses them:
  - Issue and label rules, before creating or changing an issue or PR.
  - Record rules, before writing GitHub text.
  - Package rules, before working on package code.
  - Instruction rules, before editing instructions.
- `AGENTS.md`, which every session and delegate loads, keeps the roles, hard limits, developer decisions, file editors, commands, the contract-first rule, and a table of triggers. Package conventions, test rules, and code design live in a shared package rules file that the implementer, the reviewers, and planning read.
- An issue's Current handoff table records authorization, work, blocker, next action, and a link to the checkpoint the next session needs. Issues no longer carry a Stage field; the plan, the PR state, and the Project status show progress.
- The orchestrator publishes a checkpoint when work pauses with obligations another session must resume, at delivery, and as the single consolidated decision record of an approved brainstorm. A packet's Model row comes from the model the host reports in the session context.
- Agents read this wiki only before creating, reopening, or superseding a repository-wide or stable-package decision, by fetching its pages directly, and clone it only to publish.
- One skill, `specify-package`, writes new SPECs, amends existing ones, and reconciles a SPEC with code that changed first. It stops at the approved contract; `work-issue` routes planning, implementation, and verification.

## Constraints and alternatives

Instruction text costs context in every session that loads it, and each required step costs tool calls. Every development request used to read the start, work-path, GitHub, and authorization rules before acting, and every delegate loaded package conventions it did not need. These bookkeeping steps added tool calls without adding information that a resuming session needs:

- A checkpoint at every stage transition.
- A handoff edit at every stage change.
- A transcript lookup for each Model row.
- A summary comment beside each brainstorm record.
- A wiki clone at the start of every session.

Decision records are history, which does not belong in the repository's current state, so they stay in the wiki. The repository's instruction files state the current rules, so a session needs a record only when a decision is in play.

## Explored alternatives

- No router skill, with a short start, route, and deliver procedure in `AGENTS.md`. Rejected because every delegate would load routing text it never uses.
- Keeping the router and its shared files, but reading them at the point of use. Rejected because consolidating the files also removes duplicated rules.
- Stage as a one-line list without derivation rules. Rejected because the plan and PR state already show the stage, and each stage change cost a write.
- Dropping the handoff table, so that the latest checkpoint is the handoff. Rejected because resuming would require paging through comment metadata.
- The PR body as the only record for issue work delivered by PR. Rejected because a session can stop before a PR exists.
- Moving decision records into the repository, or copying the wiki index rows into `AGENTS.md`. Rejected: the first mixes history into current state, and the second keeps two copies of each row.
- Keeping two contract skills with trimmed steps, or also merging implementation planning into the contract skill. Rejected: two skills kept their duplicated steps and hand-offs, and planning runs only when authorized, so contract sessions would carry planning rules they rarely use.
- A path-scoped Claude Code rules file for package conventions. Rejected because Codex has no equivalent.

## Consequences and reconsideration

A rule read at its point of use is skipped if an agent misses its trigger, so the instructions name each trigger in the step that performs the action. Existing issues keep their older handoff tables until their next edit removes the Stage and Verification rows. An open handoff that names a former contract skill resumes through `work-issue`, which routes to `specify-package`. Work between two pauses has no shared record until the next checkpoint or the PR.

This record supersedes the checkpoint cadence and Model lookup in [Checkpoint journals](Checkpoint-journals), and the session-start index read in [Work tracking](Work-tracking).

Reconsider:

- The checkpoint cadence if sessions lose work between pauses that a stage checkpoint would have preserved.
- Point-of-use reads if reviews find rules skipped because an agent missed their trigger.
- The single contract skill if new-package design and contract revision diverge enough that sessions carry large sections they never use.

## References

- [Delivery PR](https://github.com/kvnxiao/orbis/pull/90)
- [Agent instructions](https://github.com/kvnxiao/orbis/blob/main/AGENTS.md)
- [Development workflow overview](https://github.com/kvnxiao/orbis/blob/main/docs/development-workflow.md)
- [Research and SPEC scaffolding](Research-and-SPEC-scaffolding)
- [Checkpoint journals](Checkpoint-journals)
- [Work tracking](Work-tracking)
