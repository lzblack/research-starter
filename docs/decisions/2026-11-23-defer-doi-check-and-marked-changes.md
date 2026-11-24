# Defer DOI verification and marked-change rendering

Date: 2026-11-23

## Decision

Two proposals from issues #25 and #26 are listed in PRD section 19a (Later) and not built in v0: an opt-in check that verifies `doi` entries against their registered metadata, and a rendering of the paper with changes marked against a milestone tag. If one is picked up, DOI verification comes first.

## Reason

Neither is in the v0 scope (section 3a). DOI verification closes a real correctness gap, since a wrong DOI on an imported or hand-edited entry passes every check, but it needs network lookups, a cache, and matching rules for titles and names. Marked-change rendering is a convenience: comparing two docx files in a word processor already produces a marked version, and building it in would require diffing after variable substitution and separate handling for docx and Typst, whose feasibility is unchecked. The pilots are the next step and will show whether either problem occurs often enough to justify the added code.

## Alternatives considered

- Build the DOI check now as an opt-in test like the `compat` tests. Not adopted: it adds network code and maintenance before any pilot has reported a wrong DOI.
- Add a mode to the add-paper skill that re-verifies existing entries. Not adopted: it would be an instruction rather than a check, and the gap it closes has not yet been observed.
- Document the word-processor comparison as a procedure in generated projects. Not adopted until a pilot submits a revision.

## Decided by

maintainer
