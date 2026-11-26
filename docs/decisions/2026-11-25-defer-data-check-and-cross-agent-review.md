# Defer a data-check skill, cross-agent review, and skill trigger scenarios

Date: 2026-11-25

## Decision

Three ideas from the public claude-academic-setup repository are listed in PRD section 19a (Later) and not built in v0: a data-check skill for new datasets and transformed data, a reviewer mode that calls the other tested agent's CLI, and skill trigger scenarios in the agent smoke checks.

## Reason

Each addresses a known gap. The template has no step that checks a dataset's structure before analysis; the reviewer's preference for a second model family (section 19) has no way to call one; and the agent smoke checks do not test whether skills trigger. None is in the v0 scope (section 3a), and the pilots will show which gaps occur often enough to justify the added files.

## Alternatives considered

- Copy the source repository's skills now. Not adopted: its data check assumes R, and its review skill pins model names and CLI flags that change often and would need verifying against current documentation.
- Adopt its shared lessons file for memory. Not adopted: a single file every agent edits conflicts with section 10, which keeps each memory record in its own file.

## Decided by

maintainer
