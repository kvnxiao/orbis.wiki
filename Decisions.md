# Decisions

Read this index once when starting substantive repository work. Open relevant records and check
current source and versions before relying on historical constraints.

| Scope | Decision or constraint | Status | Record |
| --- | --- | --- | --- |
| Repository development | Track package behavior changes in issues and deliver fixes and documentation by PR alone; keep behavior in SPECs; record unreleased-package decisions on the owning delivery issue and repository-wide decisions in the wiki; developers merge verified PRs. | Accepted | [Shared development records](Shared-development-records) |
| Issue classification | Use initiative, epic, and task labels for delivery roles and one primary work-kind label; replace the default labels and keep execution state in its existing records. | Accepted | [Issue classification](Issue-classification) |
| Checkpoint persistence | Publish authored checkpoint comments at stage transitions, blocked or interrupted handoffs, and delivery; retrieve history only when needed and keep GitHub prose naturally wrapping. | Accepted | [Checkpoint journals](Checkpoint-journals) |
| Reference implementation libraries | Prefer Effect v4 where quality and legibility benefits outweigh complexity and runtime costs; keep the library choice out of package SPECs and use installed documentation. | Accepted | [Effect v4 in reference implementations](Effect-v4-reference-implementations) |

Add a record here for a repository-wide constraint, or for a package with a stable release, when a
choice creates or replaces a lasting constraint and its consequential rationale is not clear from
current code or the SPEC. A package without a stable release records its decisions as comments on
its owning delivery issue. Keep routine discoveries in checkpoint comments. Preserve superseded records
and link their replacements.
