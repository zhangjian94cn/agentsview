# Usage review follow-ups design

## Context

The branch-filtering PR lazily enriches the Usage summary when the user first
selects Branch grouping. Three review findings remain:

- the focused enrichment replaces the summary and invalidates comparison work,
  which can hide completed comparison data or discard in-flight comparison and
  pairwise results;
- Usage branch selection compares only branch names, so project-qualified
  branches with the same name collide;
- comparison-only backend queries retain branch aggregation even though their
  responses consume totals only.

## Goals

- Preserve completed and in-flight comparison state across branch enrichment.
- Keep project-qualified branch selections independently selectable.
- Preserve plain branch-picker behavior for unqualified values.
- Avoid branch aggregation in prior-period and pairwise comparison queries.
- Cover each regression at the narrowest observable store or service boundary.

## Non-goals

- Do not change the Usage API response shapes or branch token format.
- Do not restart unrelated comparison requests solely because Branch grouping
  was selected.
- Do not add compatibility adapters or restructure the general Usage refresh
  lifecycle.
- Do not change SQLite or PostgreSQL aggregation behavior for ordinary summary
  requests that explicitly enable branch breakdowns.

## Focused branch enrichment

Branch enrichment remains a single opt-in summary request, but it is independent
of the general summary refresh lifecycle. It captures the current summary
generation and applies its response only while that generation is still current.
It does not advance the summary generation or abort comparison and pairwise
requests.

When enrichment completes, it merges the branch-rich response with the current
summary's `comparison` value. When an in-flight comparison completes after
enrichment, comparison handling merges into the then-current summary rather than
the summary snapshot captured when the request started. These complementary
merges make both completion orders safe. Pairwise data remains separate store
state and can complete normally because enrichment does not invalidate its
request.

A general summary refresh remains authoritative. It invalidates or supersedes a
focused enrichment through the existing summary generation check, preventing a
branch response for stale filters from replacing newer data.

## Branch selection identity

Qualified branch tokens are compared and removed by their complete
`(project_key, branch)` token. Selecting `project-a/main` therefore does not
mark `project-b/main` as selected, and clearing one leaves the other intact.

Plain picker values continue to normalize to their branch name. This preserves
the existing behavior where a plain `main` selection can match a retained
qualified token from an older selection path. Normalization is applied only when
the caller supplies an unqualified value; it is never used to compare two
qualified tokens.

## Auxiliary query shape

The prior-period filter used by the Usage comparison endpoint sets both
`Breakdowns` and `BranchBreakdowns` to false before calling `GetDailyUsage`. The
left and right filters used by direct pairwise comparison do the same. Session
counts remain enabled for pairwise results because those counts are part of the
response contract.

This change affects query work only. Totals, deltas, filters, date ranges, and
observable response shapes remain unchanged across SQLite and PostgreSQL stores.

## Validation

- Frontend store tests verify that a completed comparison survives enrichment.
- Frontend store tests control request completion order and verify that
  in-flight comparison and pairwise results still commit after enrichment.
- Frontend store tests select two qualified `main` tokens from different
  projects, then clear one and verify the other remains selected.
- The server comparison test captures its prior-period filter and verifies that
  branch breakdowns are disabled even when requested by the caller.
- A direct-service boundary test captures both pairwise filters and verifies
  that ordinary and branch breakdowns are disabled while the two total queries
  still execute.
- Targeted frontend and Go tests run during the red-green cycles, followed by
  frontend checks and the relevant Go package tests before commit.
