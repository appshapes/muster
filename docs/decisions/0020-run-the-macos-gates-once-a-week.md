# 0020. Run the macOS gates once a week

- **Status:** Accepted
- **Date:** 2026-12-04
- **Invariants affected:** 5, 6; the macOS half of every gate runs each week, and the
  Linux half for every change as before
- **Supersedes:** ADR 0004, in part: its two required checks, `gates (linux)` and
  `gates (macos)`. `gates (linux)` is now the one required check. The rest of ADR 0004
  stands. ADR 0004's Status now links here.

## Context

`ci.yml` ran its gates job on Linux and on macOS for every push to `master` and every
pull request, and branch protection on `master` required both jobs. Since ADR 0019 both
run on GitHub's own runners, at no cost on this public repository. A macOS job still
waits when five already run in the organization, and Cavalry, which shares that limit,
runs its macOS gates once a week (Cavalry's ADR 0170).

## Decision

On Linux the gates job runs as before: for every push to `master`, every pull request
and by hand. On macOS it runs once a week, Mondays at 04:53 UTC, at `master`'s head,
and by hand, through `.github/workflows/macos.yml`, which calls `ci.yml` with
`macos: true`, so that the two operating systems run the same steps. Branch protection
on `master` requires `gates (linux)` alone. A red week is not a red `master`: it is a
task, found by bisecting the week's commits on a Mac. The release's macOS build is
unchanged: it builds the binary that ships and runs no gates.

## Alternatives considered

- **Keep macOS for every change.** Lost: the owner's ruling below.
- **Once a month.** Lost: the owner offered a week or a month and left the choice to
  the session that landed this. A week keeps a failure on macOS to a week's commits,
  matches Cavalry's schedule, and costs nothing on GitHub's runner.

## Evidence

The owner's word, 2026-12-04, on work item 552: "I think we want a weekly or monthly
macOS job, rather than every push or release. Generally if it works on Linux, it
works on macOS, and I am okay with some delay between macOS runs. Especially if this
simplifies our on-push jobs."

In the two runs ADR 0019 measured on GitHub's runners, both jobs passed (runs
47367572803 and 47369742058).

## Consequences

A pull request merges on `gates (linux)` alone, so a change that breaks only macOS
reaches `master` and shows at the next Monday's run. The developer's laptop, a Mac,
runs the gates before each commit, so it is where a change meets macOS first.

## References

Work item 552 on the Brigade Board; ADR 0004; ADR 0019; Cavalry's ADR 0170 and ADR 0182.
