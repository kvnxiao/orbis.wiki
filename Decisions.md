# Decisions

Read this index once when starting substantive repository work. Open relevant records and check
current source and versions before relying on historical constraints.

| Scope | Decision or constraint | Status | Record |
| --- | --- | --- | --- |
| Repository development | Keep plans in issues, behavior in SPECs, and rationale in the wiki; developers merge verified PRs. | Accepted | [Shared development records](Shared-development-records) |
| Checkpoint persistence | Keep authored checkpoint artifacts in append-only issue comments; retrieve history only when needed and keep GitHub prose naturally wrapping. | Accepted | [Checkpoint journals](Checkpoint-journals) |
| `@orbis/tiered-memory` storage | Persist each memory revision as an immutable file, publish it through a head pointer, and materialize Markdown views after the head is durable. | Accepted | [Revision files with head pointers](Revision-files-with-head-pointers) |

Add a record when a choice creates or replaces a lasting constraint and its consequential rationale
is not clear from current code or the SPEC. Keep routine discoveries in checkpoint comments. Preserve
superseded records and link their replacements.
