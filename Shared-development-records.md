# Shared development records

Status: Accepted

Scope: Repository development, planning, and delivery.

## Decision

Authoritative implementation plans are in initiative and work issue bodies. An initiative is an issue
for a bounded delivery, from an entire extension to one capability. Native sub-issues track independent
outcomes; checklists track smaller steps. Issues link SPEC requirements to their contributing work.

Repository SPECs and interaction contracts define approved behavior. Wiki decision records preserve
consequential rationale. At the start of substantive repository work, agents read the decision index
once and open records relevant to the affected package or mechanism.

Agents maintain authorized records, prepare verified changes, and open focused PRs. Developers decide
whether to merge. PR closing links identify the issues that a merge will complete. The final delivery
PR closes the initiative when its required outcomes are delivered and integrated acceptance passes.
Substantial designs can use a separate SPEC PR; later scoped amendments can combine contract and code.

## Constraints and alternatives

Local-only plans require private files for another contributor to resume work. Mirroring them into
issues introduces two records to reconcile. Issues contain the shared plan; local files contain scratch
work and raw evidence. [Checkpoint journals](Checkpoint-journals) define the shared authored work
history and selective retrieval policy.

Decision files in the source repository require a repository change for each record. Wiki changes can
be published independently of source changes. Issue conversations can contain the deliberation,
while the wiki index identifies the lasting choice and its rationale.

One PR for an entire extension can mix several reviewable outcomes. A separate SPEC merge for every
amendment adds a checkpoint even when the contract and code fit together. PR boundaries follow
coherent outcomes while the initiative records scope across deliveries.

## Consequences and reconsideration

Shared planning and decision retrieval require GitHub access. During an outage, drafts remain local
and agents report missing remote context. Raw logs are not public by default.

Reconsider this choice if offline collaboration, wiki access, or issue size prevents reliable
resumption. Historical rationale does not override current approved behavior. Accepted design and
verified implementation remain separate from developer merge approval.
