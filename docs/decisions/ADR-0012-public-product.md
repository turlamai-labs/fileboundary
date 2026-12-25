# ADR-0012: Published product

- **Status:** accepted
- **Date:** 2026-12-25
- **Deciders:** owner (turlamai)
- **Supersedes:** [ADR-0001](ADR-0001-project-scope-and-boundaries.md) clause 1

## Context

ADR-0001 clause 1 froze FileBoundary as a private, internal-use repository: no licence, no website, no Pages, no public releases until decided otherwise. That was the right call while the project was still measuring whether the mechanism could be worked with at all.

The engine, the CLI contract, the native GUI and the verification pipeline now exist and run on CI. The owner decided the product ships like the rest of the portfolio, and the repository, the README licence and the product site are already public. Keeping "private, internal-use, nothing published" in the security model now describes a state that no longer exists — and, worse, it makes the authorization story look like it depends on the code being hidden, which it never did.

## Decision

1. FileBoundary is a **published product**. The repository is public, the product site is public, and the README licence is the licence: proprietary, free for personal use on machines the owner administers, redistribution / resale / commercial use by written permission, no source licence granted.
2. Research material stays unpublished as **data hygiene, not method secrecy**: real samples, recovered plaintext, key material and bypass tooling are not committed, not attached to issues and not shipped. That rule survives because those artefacts are other people's file content and live key material, not because the repository is hidden.
3. The authorization basis narrows to what it always was: the operator owns and administers the machine and recovers **their own files** ([ADR-0001](ADR-0001-project-scope-and-boundaries.md) clause 2, [security.md](../security.md)).
4. Public copy states only what the engine can demonstrate. Release artefacts follow the release-channel ADRs ([ADR-0008](ADR-0008-release-channel-and-self-update.md), [ADR-0010](ADR-0010-windows-msi-install-face.md), [ADR-0011](ADR-0011-rivet-signed-update-pipeline.md)).

## Alternatives considered

- **Stay private and internal** — rejected: the product is useful to other people now, and a portfolio product that cannot be pointed at is not a product.
- **Publish the research as well** — rejected: real encrypted samples and recovered plaintext are third-party file content, and key material is a live hazard; publishing either harms the people whose files they are.
- **Open-source licence** — not chosen: the README licence keeps redistribution and commercial use under written permission.

## Consequences

- ADR-0001 clause 1 is superseded; every other clause of ADR-0001 stands.
- Documents that described the repository as private are corrected: `docs/security.md` (authorization basis), `docs/adversarial-research.md` (ground rules), `docs/development.md` (branch-protection note), `docs/windows-qa.zh-CN.md` (access prerequisites), `AGENTS.md` (PR-enforcement note).
- `docs/product-history.md` and `docs/product-history.zh-CN.md` keep their historical statements verbatim: they record what was true when written, and history is not retroactively edited.
- The product homepage becomes a maintained surface alongside the rest of the portfolio.

## Scope of effect

`docs/security.md`, `docs/adversarial-research.md`, `README.md`, `README.zh-CN.md`, `AGENTS.md`, `docs/development.md`, `docs/windows-qa.zh-CN.md`, `docs/decisions/ADR-0001-project-scope-and-boundaries.md` (status line), `docs/decisions/README.md` (index).
