# ADR 0001: Revisions are versioned

**Status:** Accepted
**Date:** 2026-12-30

## Context

The first version was published in May 2026. By December some of the guidance it relied on had changed, and editing it in place would have hidden what it used to say.

## Decision

1. The current text lives at the root of the repository.
2. Each earlier version is kept unchanged under `versions/`.
3. A revision lists what changed and why.

## Consequences

Older versions still cite guidance that has since been replaced. They are a record, not advice.
