# Checkpoint journals

Status: Accepted

Scope: Repository development records and retrieval.

## Decision

Within authorized shared work, the orchestrator publishes an authored checkpoint packet as an issue comment at each stage transition, at a blocked or interrupted handoff, and at delivery. The packet summarizes every assignment completed since the previous checkpoint, including reviews with no findings; an intermediate assignment does not get its own comment. Each packet has a structured metadata table identifying its authoring agent and model, assignment, outcome, and source revision, followed by the result, evidence, and next action. When an author summarizes another agent's work, the packet identifies that agent and model separately. GitHub's comment creation timestamps record publication time; packets omit recording timestamps, work intervals, and durations. Raw conversation turns, tool-call dumps, and JSONL are excluded.

Comments remain append-only by convention; corrections appear in new comments linking earlier records. GitHub permits edits and deletion, so this is not a tamper-proof audit store. The issue body contains the compact current plan and handoff. Agents batch necessary body edits and skip unchanged writes.

For routine task discovery and resumption, agents request issue metadata and bodies without comments. Agents fetch selected checkpoint records only to resolve a gap, inspect supporting evidence, or conduct a requested retrospective. Retrospectives can produce reusable conclusions and approved decisions in the record location the decision's scope requires.

GitHub issue and PR bodies and comments use one physical line per prose paragraph or list item, preserving Markdown structure and code blocks. Publication drafts remain outside formatter reflow, including during prose audits.

## Constraints and alternatives

Cross-machine resumption needs a current shared plan, durable work summaries, and pushed source changes. Keeping only ignored local records loses access to the history when changing machines. Committing journals alongside code adds review files unrelated to the implementation.

Issue comments attach records to the work without another repository to configure or maintain. A separate journal repository or the wiki's Git repository can store more structured history, but either requires its own indexing and synchronization. The wiki stores distilled conclusions; work issues retain checkpoint evidence.

Fetching entire comment threads on every resume spends context on historical details. Explicit field selection and direct comment retrieval keep ordinary task selection bounded. A comprehensive retrospective requires deliberate pagination rather than relying on issue search results.

## Explored alternatives

- A checkpoint comment after every completed agent assignment, including each review with no findings. Dropped because each assignment cost a drafted packet, a publish, a stored-body verification, and often a handoff edit, while resumability needs a record only at the points where a session can stop.
- One checkpoint per delivery, with the PR body as the primary record. Dropped because a session can stop between stage transitions before a PR exists.
- No routine checkpoint comments, with the handoff table and the PR body as the only records. Dropped for the same reason, and because a blocked handoff needs its unresolved obligations in a durable record.

## Consequences and reconsideration

The orchestrator verifies and publishes authored records at checkpoints. Missing publication and incomplete retrospective coverage remain explicit. Outages leave unpublished local drafts; checkpoint comments do not transfer unpushed code. Work between two checkpoints has no shared record until the next checkpoint is published.

Reconsider storage if issue volume, retrieval limits, or retention requirements prevent reliable resumption or retrospectives. Reconsider the cadence if resumption between transitions loses work that a per-assignment record would have preserved. Historical summaries do not override the approved contract or grant execution authority.

The [development workflow](https://github.com/kvnxiao/orbis/blob/main/docs/development-workflow.md) defines the publication and retrieval procedure. [Issue #33](https://github.com/kvnxiao/orbis/issues/33) tracks its repository delivery.
