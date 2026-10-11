# Work tracking

Status: Accepted; the session-start index read is superseded by [Lean agent workflow](Lean-agent-workflow), and issue-body plan authority by [Specification and plan workflows](Global-specification-workflows)

Scope: Repository development, planning, issue classification, decision records, and delivery across Orbis.

## Decision

### Work paths

Every development request follows one of two work paths:

- Work that introduces, improves, or changes package behavior takes the issue-backed path. A GitHub issue tracks it: the issue body has the current plan and a Current handoff table, and checkpoint comments record the work history.
- A fix within a package's approved contract, a documentation change, or a workspace tooling change takes the PR-only path. The PR body records the outcome, acceptance, and verification, and no issue or handoff table is created.

Work that an issue already tracks resumes on that issue, even when the remaining change would qualify for the PR-only path. Both paths go through the same agent review before delivery.

### Issue hierarchy and labels

Issues are classified on two independent axes: delivery role and primary work kind.

- An initiative coordinates a rare effort that spans most of the repository. An epic delivers a substantial package or capability through coordinated tasks. A task is an independently executable, bounded outcome.
- Native sub-issues express the actual relationships, and labels identify each issue's role. The hierarchy may skip levels, an epic or task may stand alone, and agents do not create an issue only to fill a level. Checklists track smaller steps.
- Every issue has exactly one `level:*` label and one primary `kind:*` label. A PR has only a primary `kind:*` label, chosen by its deliverable. These labels replace GitHub's default labels, and every existing open and closed issue has them.
- A feature in the Design stage remains feature work. Design is the primary kind only when an approved design is itself the deliverable.

Classification preserves issue content and native relationships. It does not authorize work, change issue state, or replace acceptance checks; the issue's existing records keep its execution state and permissions. The [GitHub records rules](https://github.com/kvnxiao/orbis/blob/405932fbefac5e3955b4fcb03166022fcdeecc7a/.agents/shared/github-markdown.md) define each label and how agents apply it.

### Where behavior, plans, and decisions live

- Package SPECs and their interaction contracts define only the current approved behavior. A SPEC may have one informative Explored alternatives section that lists each abandoned idea with the reason it was dropped, and planning reads it before proposing approaches.
- Issue bodies have the authoritative implementation plans and link SPEC requirements to the work that contributes to them. Local files have only scratch work and raw evidence.
- Decision records preserve consequential rationale, and their location follows their scope. A package without a stable release, meaning no published version at 1.0.0 or later, keeps its decision records as comments on its owning package delivery issue, normally an epic. Implementation and dogfooding are expected to change those decisions. Repository-wide constraints, and decisions for a package with a stable release, are wiki decision records.
- At the start of substantive repository work, agents read the decision index once and open the records relevant to the affected package or mechanism.

### Approval, authorization, and delivery

- The developer approves a document, such as a design, a SPEC, or a plan's Design section, to confirm it as final and ready for work. The developer separately authorizes implementation or other execution. Approval does not authorize execution.
- A SPEC, or an amendment to an approved SPEC, can be approved and delivered without an implementation plan. Planning starts when the developer requests it or authorizes the reference implementation.
- Agents maintain authorized records, prepare verified changes, and open focused PRs. Developers review and merge them.
- PR closing links identify the issues that a merge completes. The final delivery PR closes a coordinating issue only when its required outcomes are delivered and integrated acceptance passes.
- PR boundaries follow coherent, reviewable outcomes. A substantial design can use a separate SPEC-only PR, and a small delivery or a later scoped amendment can combine the contract, code, and tests.

## Constraints and alternatives

Local-only plans require private files for another contributor to resume work, and mirroring them into issues creates two records to reconcile. Issues have the shared plan, and local files have scratch work and raw evidence. [Checkpoint journals](Checkpoint-journals) define the shared authored work history and its selective retrieval.

Decision files in the source repository require a repository change for each record, while wiki changes publish independently of source changes. Issue conversations can have the deliberation, and the wiki index identifies the lasting choice and its rationale.

A wiki record for a package under active implementation is superseded each time dogfooding changes the design, and each supersession costs a wiki edit and an index update. Comments on the owning delivery issue keep those records beside the work that changes them, and the SPEC's Explored alternatives section keeps only what a future planner needs.

One PR for an entire extension can mix several reviewable outcomes, and a separate SPEC merge for every amendment adds a checkpoint even when the contract and code fit together. PR boundaries follow coherent outcomes, and the delivery issue records the scope across deliveries.

The developer starts planning only when ready to begin the reference implementation, and an approved SPEC can still receive amendments in later issues and PRs. A SPEC therefore does not wait on a plan.

## Explored alternatives

- A wiki decision record for every consequential package decision, regardless of release state. Dropped because an unreleased package changes through implementation and dogfooding, and each change would supersede the record.
- An issue for every change, including fixes within the contract and documentation edits. Dropped because the issue, handoff table, and checkpoint added a round trip to the most common change size without adding a record that the PR does not already have.
- Two delivery roles, initiative and task. Dropped because they do not distinguish rare repository-wide efforts from ordinary package deliveries.
- A flat label set. Dropped because it mixes delivery scale with purpose; separate axes let a refactor be an initiative, an epic, or a task.
- Area labels, which would support package filtering. Not adopted, because they add classification work before a need has been demonstrated.
- GitHub's default labels beside the Orbis labels. Dropped because they overlap the Orbis labels, and no issue or PR used them.
- An implementation plan as a prerequisite for SPEC approval. Dropped because planning waits until the developer decides to start the reference implementation.

## Consequences and reconsideration

Shared planning and decision retrieval require GitHub access. During an outage, drafts remain local and agents report missing remote context. Raw logs are not public by default.

A package decision made before a stable release is only as discoverable as its owning delivery issue; the SPEC's Explored alternatives section is the index a planner reads first.

Agents select labels when they create work records and reconcile them when an issue's scope changes. Labels describe intended delivery responsibility, not nesting depth or estimated effort.

Historical rationale does not override current approved behavior. Design approval, verified implementation, and the developer's merge remain separate.

Reconsider:

- This record if offline collaboration, wiki access, or issue size prevents reliable resumption.
- The label set if repeated classification ambiguity or concrete filtering needs outweigh the cost of another label.

## References

- [Development workflow overview](https://github.com/kvnxiao/orbis/blob/main/docs/development-workflow.md)
- [Work paths and issue records](https://github.com/kvnxiao/orbis/blob/405932fbefac5e3955b4fcb03166022fcdeecc7a/.agents/shared/work-paths.md)
- [Decision record rules](https://github.com/kvnxiao/orbis/blob/405932fbefac5e3955b4fcb03166022fcdeecc7a/.agents/shared/decisions.md)
- [Checkpoint journals](Checkpoint-journals)
