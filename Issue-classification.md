# Issue classification

Status: Accepted

Scope: GitHub issue hierarchy and work kinds across Orbis.

## Decision

Classify issues on two independent axes: delivery role and primary work kind. Reserve initiatives for rare efforts spanning most of the repository. Use epics for substantial package or capability deliveries, and tasks for independently executable outcomes. Native sub-issues express the actual relationships; labels identify each issue's role. The hierarchy may skip levels, and an epic or task may stand alone.

Use exactly one `level:*` label and one `kind:*` label per issue. Apply only a primary `kind:*` label to PRs, based on the PR's deliverable. The [development workflow](https://github.com/kvnxiao/orbis/blob/c038f896fd9fa17a5deddaff06243b4dc2430eab/docs/development-workflow.md#issue-labels) defines the ten labels and their application rules. Those labels replace every GitHub default label. Do not create extra issues to fill hierarchy levels.

The user approved classification of all existing open and closed issues. Classification preserves issue content and native relationships. It does not authorize work or change issue state. Existing records retain execution state and permissions. A feature in the Design stage remains feature work; design is its own work kind only when an approved design is the deliverable.

This decision supersedes the hierarchy terminology in [Shared development records](Shared-development-records). That record used initiative for any coordinated package delivery; such deliveries now normally use epic. Unreleased-package decisions remain on the owning package delivery issue, normally its epic. The earlier record's other development and authorization rules remain in force.

## Alternatives

- Two roles, initiative and task, would match the earlier vocabulary but would not distinguish rare repository-wide efforts from ordinary package deliveries.
- A flat label set would mix delivery scale with purpose. Separate axes allow a refactor to be an initiative, epic, or task.
- Area labels would support package filtering but would add classification work before a need has been demonstrated.
- Retaining default labels would leave overlapping categories beside the canonical vocabulary. No issue or PR used those defaults when cleanup was approved.

## Consequences and reconsideration

Agents select labels when creating work records and reconcile them when the issue's scope changes. Classification does not grant execution permission or replace acceptance checks. Labels describe intended delivery responsibility rather than nesting depth or estimated effort.

Reconsider the taxonomy if repeated classification ambiguity or concrete filtering needs outweigh the cost of another label. Keep definitions in the development workflow and link to them from the SDLC skills.
