# Effect v4 in reference implementations

Status: Accepted

Scope: Orbis reference implementations, implementation plans, coding guidance, and repository scripts.

## Decision

Use Effect v4 as the preferred implementation library across Orbis reference packages and repository scripts. Consider it wherever it can improve code quality, separation of concerns, maintainability, or high-level legibility. This includes synchronous operations and data modeling as well as asynchronous execution.

Use Effect when the benefits outweigh added complexity and runtime cost. If it makes code quality or legibility worse, keep the clearer implementation. Uniform syntax alone does not justify a wrapper, service, or runtime. Import, execution, allocation, and memory costs are nonzero; measure consequential or uncertain costs with equivalent work.

Keep this choice in the agent coding guidance and implementation issues. Never mention Effect as a library choice or requirement in a package SPEC or the SPEC template. Specifications continue to describe observable behavior for independent implementers. A library migration does not itself require a behavioral amendment.

Use the selected installation's `AGENTS.md`, linked examples, and public source documentation for version-specific guidance. Keep local rules focused on discovery and integration constraints instead of copying the upstream manual. Preserve existing TypeBox boundary contracts and Pi's ownership of host responsibilities.

## Delivery and authorization

The developer approved issue creation and plan amendments, plus an initial ruleskill draft and handoff based on a local library installation. Runtime rewrites are future work. The ruleskill handoff must be followed by re-ejection from its updated source into a verified Orbis PR; a hand-edited generated draft does not complete that delivery.

The current initiative, #51, covers plan, tiered-memory, scripts, and shared guidance. It reuses #37 and #38 for size-limit work and preserves #12's full MVP obligations. Unfinished tiered-memory runtime work waits for migration of its already implemented foundation. The policy also applies to future reference-package work without authorizing unrelated implementation now.

Effect v4 is a release candidate. The developer accepts the possibility of API changes; pin the selected version and verify upgrades. The inspected baseline is `4.0.0-rc.117`.

## Alternatives and rationale

- An asynchronous-only adoption rule would exclude useful data and synchronous APIs before evaluating their benefit. Apply the quality and cost criteria to each candidate instead.
- Effect in every function would introduce wrappers where direct code is clearer and impose runtime cost without a demonstrated gain. Retain direct TypeScript when it is the better implementation.
- A copied best-practices manual would drift from the installed prerelease. Read the library's own guidance progressively and document only local integration constraints.
- Adding the dependency choice to package SPECs would couple independent implementations to the reference code. Keep the choice in implementation policy and work plans.

## Consequences and reconsideration

Reviewers assess both code structure and the selected Effect mechanisms. Passing tests, reducing line counts, or using more library APIs does not establish improved quality. Preserve durable receipts, cross-process locking, identity checks, and actual external-operation completion; runtime interruption does not replace these guarantees.

Reconsider a particular use when it:

- Adds indirection without a useful responsibility boundary.
- Worsens legibility.
- Cannot preserve the host contract.
- Exceeds the accepted runtime costs.

Revalidate installed guidance and integration checks when the selected v4 version changes. This decision broadens the earlier research's package-specific recommendation while retaining its supported compatibility and correctness findings.

## References

- [Effect adoption initiative](https://github.com/kvnxiao/orbis/issues/51)
- [Effect research](https://github.com/kvnxiao/orbis/blob/a63bcf978ea2be33dc20a902c05d8ea4c67bc464/docs/effect-ts-research.md)
- [Package specifications](https://github.com/kvnxiao/orbis/blob/main/docs/specifications.md)
- [Effect adoption guidance](https://github.com/kvnxiao/orbis/blob/main/.agents/shared/effect-adoption.md)
- [Work tracking](Work-tracking)
