# Shared development records

Status: Accepted. Hierarchy terminology is superseded by [Issue classification](Issue-classification); the remaining decisions below still apply.

Scope: Repository development, planning, and delivery.

## Decision

Work that introduces, improves, or changes package behavior is tracked in GitHub issues. Authoritative implementation plans are in initiative and work issue bodies. An initiative is an issue for a bounded delivery, from an entire extension to one capability. Native sub-issues track independent outcomes; checklists track smaller steps. Issues link SPEC requirements to their contributing work. A fix within a package's existing contract, a documentation change, or a workspace tooling change goes straight to a PR whose body records the outcome, acceptance, and verification; no issue or handoff table is created for it.

Repository SPECs and interaction contracts define approved behavior and state only the current approved behavior. A SPEC may carry one informative "Explored alternatives" section listing each abandoned idea with the reason it was dropped; later planning reads it before proposing approaches.

Decision records preserve consequential rationale, and their location follows their scope. A package without a stable release, meaning no published version at 1.0.0 or later, keeps its decision records as comments on its initiative issue, because implementation and dogfooding are expected to change them. Repository-wide constraints, and decisions for a package with a stable release, are wiki decision records. At the start of substantive repository work, agents read the decision index once and open the records relevant to the affected package or mechanism.

Agents maintain authorized records, prepare verified changes, and open focused PRs. Developers decide whether to merge. PR closing links identify the issues that a merge will complete. The final delivery PR closes the initiative when its required outcomes are delivered and integrated acceptance passes. Substantial designs can use a separate SPEC PR; later scoped amendments can combine contract and code.

## Constraints and alternatives

Local-only plans require private files for another contributor to resume work. Mirroring them into issues introduces two records to reconcile. Issues contain the shared plan; local files contain scratch work and raw evidence. [Checkpoint journals](Checkpoint-journals) define the shared authored work history and selective retrieval policy.

Decision files in the source repository require a repository change for each record. Wiki changes can be published independently of source changes. Issue conversations can contain the deliberation, while the wiki index identifies the lasting choice and its rationale.

A wiki record for a package under active implementation is superseded each time dogfooding changes the design, and each supersession costs a wiki edit and an index update. Comments on the initiative issue keep those records beside the work that changes them, and the SPEC's explored alternatives keep only what a future planner needs.

One PR for an entire extension can mix several reviewable outcomes. A separate SPEC merge for every amendment adds a checkpoint even when the contract and code fit together. PR boundaries follow coherent outcomes while the initiative records scope across deliveries.

## Explored alternatives

- A wiki decision record for every consequential package decision regardless of release state. Dropped because an unreleased package changes through implementation and dogfooding, and each change would supersede the record.
- An issue for every change, including fixes within the contract and documentation edits. Dropped because the issue, handoff table, and checkpoint added a round trip to the most common change size without adding a record the PR does not already hold.

## Consequences and reconsideration

Shared planning and decision retrieval require GitHub access. During an outage, drafts remain local and agents report missing remote context. Raw logs are not public by default. A package decision made before a stable release is only as discoverable as its initiative issue; the SPEC's explored alternatives section is the index a planner reads first.

Reconsider this choice if offline collaboration, wiki access, or issue size prevents reliable resumption. Historical rationale does not override current approved behavior. Accepted design and verified implementation remain separate from developer merge approval.
