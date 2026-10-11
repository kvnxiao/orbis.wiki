# Specification and plan workflows

Status: Accepted; integration awaits developer merge of [PR 93](https://github.com/kvnxiao/orbis/pull/93).

Scope: Specification and research formats, executable plans, agent delegation, GitHub tracking, and checkpoint model attribution.

## Decision

The installed global `write-spec`, `plan-from-spec`, and `implement-spec-plan` skills define specification, planning, and plan execution. Orbis supplies package locations, Pi domain rules, authorization boundaries, and GitHub delivery through `work-issue`. The repository does not copy the global formats or override their research, approval, delegation, review, or task-state procedures.

- Package specifications stay at `packages/<name>/SPEC.md`, with declared files that divide requirements by area and research in the package. Detailed terminal interaction contracts retain their repository location and normative role.
- Executable plans and their task state use `.plans/<spec-slug>/`. Issues record scope, authorization, dependencies, and handoffs and link to the plan files. Reconcile existing issue-body plans through the planning skill before executing them, preserving approved decisions and completion evidence.
- The active global skill selects its research, implementation, and review profiles. Orbis uses the global reviewer and retains direct implementation without a spec-derived plan and full package-conformance review as distinct repository profiles. A global skill's completed review satisfies the corresponding delivery check for unchanged inputs.
- Oxfmt preserves authored paragraph wrapping in specification, research, and plan files. Ordinary documentation continues to wrap. This supports single-line paragraphs without converting unrelated documents.
- A checkpoint is an issue comment that records paused work, delivery, or approved design decisions. Its author resolves the model from current runtime metadata. For Codex, locate the session by its exact thread ID, verify that identity in its metadata, and read the latest turn's model without printing conversation text. Delegate attribution uses that delegate's verified metadata or explicit spawn selection. If attribution is unavailable, record the limitation and continue without asking the developer.

The prerequisite workflow PR precedes the memory specification amendment. The memory package's approved design remains pending its format conversion and final validation. [Issue 92](https://github.com/kvnxiao/orbis/issues/92) tracks conversion of other retained package specifications separately; it does not authorize their runtime implementation. Existing contracts and research evidence are preserved in the prerequisite change.

## Rationale and alternatives

The developer selected the global skills as the shared workflow. Keeping repository-specific copies would require reconciling two sets of format and execution instructions. Repository instructions therefore state Orbis constraints and defer the common procedures to installed skills.

| Decision | Alternatives explored | Outcome and rationale | Reconsideration or follow-up |
| --- | --- | --- | --- |
| Specification and planning workflow | Keep the local contract and issue-plan skills; keep local wrappers with separate format rules; use the global workflows directly. | Use the global workflows and remove duplicate local skills. Orbis retains its tracking and delivery coordinator. | Reconsider an adapter only for a concrete repository constraint that the global workflow cannot express. |
| Executable plan storage | Keep executable plans in issue bodies; mirror issue tasks into local files; use the global plan directory and link it from issues. | Use the global plan directory. One task-state record avoids conflicting completion and dependency records. | Preserve existing decisions and evidence during plan reconciliation; do not change tracking policy in this PR. |
| Migration order | Convert workflow and memory together; convert all packages together; deliver the workflow prerequisite first. | Deliver the prerequisite first, then resume memory and handle other retained packages in a separate ticket. This keeps the review scope bounded. | Resume memory after the prerequisite merges. Other package conversion remains separately authorized work. |
| Model attribution | Infer the model from defaults; ask the developer; inspect the author's runtime metadata. | Inspect runtime metadata automatically. Configuration can differ from the model executing the turn. | Use an explicit unavailable value when the host does not expose verifiable metadata; attribution does not block delivery. |

Codex agent definitions are installed as regular files. Codex 0.162.1 reads custom agent files without following a final symlink; a valid symlink can therefore appear in discovery and fail during spawning. The host deployment keeps one source definition and installs it in the required form. The repository does not copy global agent definitions.

## Superseded constraints

This record supersedes issue-body implementation-plan authority in [Work tracking](Work-tracking) and [Checkpoint journals](Checkpoint-journals). It supersedes the local contract-skill routing and session-context-only model lookup in [Lean agent workflow](Lean-agent-workflow). It supersedes local format ownership in [Research and SPEC scaffolding](Research-and-SPEC-scaffolding).

The rules for issue-backed and PR-only delivery, when to publish checkpoints, scoped wiki reads, dated research evidence, and the requirement for a package SPEC before scaffolding runtime files remain applicable. Research format changes follow the installed specification skill; research findings do not add package requirements.

## Consequences and reconsideration

Agents need the global skills installed in their host environment. If a required skill is missing, they report it and stop dependent work. Repository checks do not establish conformance of existing documents to the new format; each scoped conversion runs the global structural checks and review.

Model attribution depends on what the host exposes. A recorded unavailable value is an explicit evidence limitation, not a request for the developer to identify the model. Historical checkpoints remain append-only, with corrections recorded in a later checkpoint comment.

## References

- [Development workflow](https://github.com/kvnxiao/orbis/blob/main/docs/development-workflow.md)
- [Memory design work](https://github.com/kvnxiao/orbis/issues/81)
- [Package specification format update](https://github.com/kvnxiao/orbis/issues/92)

- [Codex agent-file reader at 0.162.1](https://github.com/openai/codex/blob/rust-v0.162.1/codex-rs/exec-server/src/regular_file.rs)
