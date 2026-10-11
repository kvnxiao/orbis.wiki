# Checkpoint journals

Status: Accepted; the checkpoint cadence is superseded by [Lean agent workflow](Lean-agent-workflow), and plan storage and Model lookup by [Specification and plan workflows](Global-specification-workflows)

Scope: Development records and their retrieval for issue-backed work.

## Decision

Within authorized issue-backed work, the orchestrator publishes an authored checkpoint packet as an issue comment at each stage transition, at a blocked or interrupted handoff, and at delivery. The packet summarizes every assignment completed since the previous checkpoint, including reviews with no findings; an intermediate assignment does not get its own comment. PR-only work uses its PR body as the record instead.

Each packet starts with a metadata table that identifies its authoring agent and model, assignment, outcome, and source revision, followed by the result, evidence, and next action. When the orchestrator summarizes another agent's work, the packet identifies that agent and model separately. GitHub's comment creation timestamps record publication time, so packets omit recording timestamps, work intervals, and durations. Packets do not include raw conversation turns, tool-call dumps, or JSONL. A brainstorm checkpoint stays private until the developer approves the complete design.

Comments are append-only by convention, and a correction appears in a new comment that links the earlier record. GitHub permits edits and deletion, so comments are not a tamper-proof audit store. The issue body has the compact current plan and the Current handoff table. Agents batch necessary body edits and skip unchanged writes.

For routine task discovery and resumption, agents request issue metadata and bodies without comments. They fetch selected checkpoint records only to resolve a gap, inspect supporting evidence, or run a requested retrospective. A retrospective can produce reusable conclusions and approved decisions in the record location that the decision's scope requires.

GitHub issue and PR bodies and comments use one physical line per prose paragraph or list item, and preserve Markdown structure and code blocks. Publication drafts stay outside formatter reflow, including during prose audits.

## Constraints and alternatives

Cross-machine resumption needs a current shared plan, durable work summaries, and pushed source changes. Keeping only ignored local records loses the history when changing machines, and committing journals alongside code adds review files unrelated to the implementation.

Issue comments attach records to the work without another repository to configure or maintain. A separate journal repository or the wiki's Git repository can store more structured history, but either needs its own indexing and synchronization. The wiki stores distilled conclusions, and work issues keep checkpoint evidence.

Fetching entire comment threads on every resume spends context on historical details. Explicit field selection and direct comment retrieval keep ordinary task selection bounded. A comprehensive retrospective needs deliberate pagination, because issue search results are not exhaustive.

## Explored alternatives

- A checkpoint comment after every completed agent assignment, including each review with no findings. Dropped because each assignment cost a drafted packet, a publish, a stored-body verification, and often a handoff edit, while resumability needs a record only at the points where a session can stop.
- One checkpoint per delivery, with the PR body as the primary record. Dropped because a session can stop between stage transitions before a PR exists.
- No routine checkpoint comments, with the handoff table and the PR body as the only records. Dropped for the same reason, and because a blocked handoff needs its unresolved obligations in a durable record.

## Consequences and reconsideration

The orchestrator verifies and publishes authored records at checkpoints. Missing publication and incomplete retrospective coverage remain explicit. An outage leaves unpublished local drafts, and checkpoint comments do not transfer unpushed code. Work between two checkpoints has no shared record until the next checkpoint is published.

Reconsider the storage if issue volume, retrieval limits, or retention requirements prevent reliable resumption or retrospectives. Reconsider the cadence if resumption between transitions loses work that a per-assignment record would have preserved. Historical summaries do not override the approved contract or grant execution authority.

## References

- [Checkpoint rules](https://github.com/kvnxiao/orbis/blob/405932fbefac5e3955b4fcb03166022fcdeecc7a/.agents/shared/checkpoints.md): when to publish, the packet format, and publication recovery.
- [Starting work](https://github.com/kvnxiao/orbis/blob/405932fbefac5e3955b4fcb03166022fcdeecc7a/.agents/shared/starting-work.md): bounded GitHub retrieval during resumption.
- [Work tracking](Work-tracking): work paths and where each record lives.
- [Issue #33](https://github.com/kvnxiao/orbis/issues/33): the repository delivery of checkpoint journals.
