# Revision files with head pointers

Status: Accepted

Scope: `@orbis/tiered-memory` session storage below `.pi/tiered-memory/sessions/`.

## Decision

Each committed memory revision is one immutable JSON file, `sessions/<session-id>/revisions/<revision-id>.json`, written once through a durable write: an exclusively created temporary file, write, fsync, rename, and directory fsync. A commit writes the revision file first and then rewrites `sessions/<session-id>/head.json`, which names the current revision and records a content digest for every managed Markdown file. A revision file that no head names is an orphan: readers ignore it and nothing removes it. The revision record names its parent revision, so the chain of committed revisions is readable from the head alone.

`current/*.md` and `learnings/*.md` are views. The commit materializes them after the head is durable and rewrites only a file whose digest differs from the one the head records. Opening a store compares each view with the head's digest. A matching view needs nothing. An absent view, or one whose digest equals the parent revision's rendering of the same note, is an interrupted materialization and is rewritten. Any other difference is an external edit and is preserved for the curation policy. Both writes and the head check against the proposal's expected revision run under the project mutation lock.

## Constraints and alternatives

`REQ-session-lineage` requires navigation to select an earlier committed revision and requires recovery after interruption to expose a complete prior or new revision. `REQ-user-curation` requires external edits to be detected and preserved. The extension's only atomic primitive is the rename of one file, so the write order must leave every stopping point invisible or repairable.

A single overwritten revision file fails the navigation requirement: the earlier revision is gone after the next commit, and a torn write loses the current one.

Views written before the head fail the curation requirement: a stop between the views and the head leaves files ahead of the head, and the next inspection records them as user edits.

The first revision of PR #32 wrote a transaction journal, `before` and `after` byte snapshots of every managed file, and a completion marker containing the revision digest before the head, and recovery scanned every transaction in the project before accepting a write. The journal restated the revision content in three files per commit and needed three recovery paths: `rollbackIncomplete`, `recoverCompleted`, and `findCompleted`. Writing the revision file before the head gives the same guarantee with two records: a stop after the revision file leaves an orphan with no reader, and a stop after the head leaves views the head's digests identify on the next open.

## Consequences and reconsideration

Disk use grows by one file per revision; `REQ-memory-storage` permits growth and forbids pruning original records. Recovery is local to one session directory and reads the head, the named revision, and the view digests; no project-wide scan runs on open. Project learning digests and the publication sequence stay in `sessions/_project/` and change under the same lock, so a session head and the project state are not one atomic unit; a losing proposal is detected by the head check and the sequence comparison.

Reconsider this format if a commit must change records in more than one session directory atomically, if the revision count makes reading a lineage slow enough to need an index, or if a format change requires a migration rather than a rejected unsupported version.

[Issue #20](https://github.com/kvnxiao/orbis/issues/20) contains the design; [PR #32](https://github.com/kvnxiao/orbis/pull/32) delivers it on the layout from [issue #40](https://github.com/kvnxiao/orbis/issues/40).
