# Research and SPEC scaffolding

Status: Accepted; local specification and research format ownership is superseded by [Specification and plan workflows](Global-specification-workflows)

Scope: Research behind package contracts and repository standards, how a SPEC links that research, and how a new package is scaffolded.

## Decision

- Research is dated evidence. It is written when a decision needs facts, it records what was found and when, and it is not edited to follow later contract changes. The SPEC and decision records own the choices, and research never adds requirements.
- A research document has a date, the questions investigated, pinned sources, findings, implications, and gaps, under headings that fit its topic. One marker, `Observed in <version or conditions>`, identifies a finding that Orbis inspected, probed, or measured and can recheck. Unmarked text is reasoning or a claim made by others.
- Every research directory has a README index that lists each document and the question it answers. Package research lives in `packages/<name>/docs/research/`, and repository research lives in `docs/research/`.
- A re-check of the same topic rewrites the document in place with a new date. When a different document replaces it, the old document is deleted, and the replacement links its last version at a pinned commit.
- A SPEC whose package has research ends with a Supporting evidence section that links the research index. Rows that trace a requirement to research are optional, and References lists external contracts.
- The extension template does not ship a SPEC starter. The specification guide has a short outline, and `just new` scaffolds only a package whose SPEC already exists.
- The research format is an agent procedure that the contract skill loads only when it saves research.

## Constraints and alternatives

Keeping research consistent with every contract change would cost work on each revision without improving the evidence. A version on each observed finding tells a reader when to recheck it.

The SPEC starter restated the specification guide section by section, so each change to the SPEC format edited both files. The scaffold copied the starter only when the SPEC-first workflow had been skipped.

## Explored alternatives

- Research maintained alongside the contract, with a last-verified date. Rejected because revisions would edit research whose value is its dated record.
- Deleting research once the SPEC links it at a pinned commit. Rejected because current packages and later designs need the evidence in the tree.
- A fixed heading skeleton, a header-only rule, or front matter fields. Rejected: fixed headings burden short notes, a header alone leaves findings undistinguished, and front matter suits script checks of document structure, which the repository excludes.
- Four or five evidence labels, or two labels for verified and unverified claims. Rejected in favor of one marker, because the only guarantee a SPEC relies on is that an observation can be rechecked against a named version.
- Keeping a replaced document with a banner, or appending dated addenda. Rejected because obsolete research would stay in the tree and ship to npm.
- Repository research in the wiki or as decision records. Rejected: the wiki holds decisions, not evidence, and converting the documents would drop their measurements and comparisons.
- A hand-maintained skeleton starter, or a starter generated from the guide. Rejected: the skeleton still needs both files changed together, and generation makes a script depend on instruction text.

## Consequences and reconsideration

Existing package research keeps its structure; only broken links, a stale skill name, and missing dates were fixed. The Effect research is organized by topic, so later packages can find its general findings, and its earlier per-package assessments remain at a pinned commit.

Reconsider:

- Unmaintained research if readers repeatedly act on outdated findings despite their version markers.
- The single marker if SPEC readers need to distinguish kinds of unobserved evidence.

## References

- [Delivery PR](https://github.com/kvnxiao/orbis/pull/90)
- [Specification guide](https://github.com/kvnxiao/orbis/blob/main/docs/specifications.md)
- [Repository research index](https://github.com/kvnxiao/orbis/blob/main/docs/research/README.md)
- [Research format](https://github.com/kvnxiao/orbis/blob/main/.agents/skills/specify-package/references/research-format.md)
- [Lean agent workflow](Lean-agent-workflow)
