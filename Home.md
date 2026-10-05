# Orbis decisions

This page indexes the wiki's decision records. Each record explains a lasting repository-wide constraint and its trade-offs. Package SPECs define current approved behavior, and a record does not override them.

Read this index once when starting substantive repository work. Open a record when its "Read when" condition matches the work, and check current source and versions before relying on its constraints.

| Record | Read when | Decision | Status |
| --- | --- | --- | --- |
| [Shared development records](Shared-development-records) | Choosing between an issue and a direct PR, deciding where a decision record belongs, or preparing a delivery for merge. | Track package behavior changes in issues and deliver fixes and documentation by PR alone; keep behavior in SPECs; record unreleased-package decisions on the owning delivery issue and repository-wide decisions in the wiki; developers merge verified PRs. | Accepted; hierarchy terminology superseded by [Issue classification](Issue-classification) |
| [Issue classification](Issue-classification) | Creating, labeling, or restructuring issues, sub-issues, or PR labels. | Use initiative, epic, and task labels for delivery roles and one primary work-kind label; replace the default labels and keep execution state in its existing records. | Accepted |
| [Checkpoint journals](Checkpoint-journals) | Publishing a checkpoint comment, resuming work from issue history, or running a retrospective. | Publish authored checkpoint comments at stage transitions, blocked or interrupted handoffs, and delivery; retrieve history only when needed and keep GitHub prose naturally wrapping. | Accepted |
| [Effect v4 in reference implementations](Effect-v4-reference-implementations) | Choosing libraries for a reference implementation or repository script, planning implementation, or reviewing Effect code. | Prefer Effect v4 where quality and legibility benefits outweigh complexity and runtime costs; keep the library choice out of package SPECs and use installed documentation. | Accepted |

## Add a record

Add a record when a choice creates or replaces a lasting constraint and its consequential rationale is not clear from current code or the SPEC. The record must cover a repository-wide constraint or a package with a stable release. Add a row for it in this index, and write its "Read when" condition as the work that needs the record so a reader can skip records that do not apply. A package without a stable release records its decisions as comments on its owning delivery issue. Keep routine discoveries in checkpoint comments. Preserve superseded records and link their replacements.
