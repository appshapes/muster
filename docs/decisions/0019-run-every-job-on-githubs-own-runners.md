# 0019. Run every job on GitHub's own runners, and none on Blacksmith's

- **Status:** Accepted
- **Date:** 2026-12-04
- **Invariants affected:** 6; every gate runs as before, on other machines
- **Supersedes:** ADR 0004, in part: its choice of Blacksmith runners for CI and the
  agents' loop ("all on Blacksmith runners", and the alternative "GitHub-hosted runners"
  it gave up). The rest of ADR 0004 stands. ADR 0004's Status now links here.

## Context

Since ADR 0004 every job of this repository's workflows ran on Blacksmith's runners,
`blacksmith-4vcpu-ubuntu-2404` and `blacksmith-6vcpu-macos-latest`, the labels Cavalry
and Brigade used. Blacksmith bills each minute of a job, a macOS minute at ten times a
Linux one, and the organization pays the one bill for all three repositories.

The organization's Blacksmith bill for November 2026 was one the owner cannot pay again.
Seventy per cent of it was macOS minutes, and almost all of it was Cavalry's and
Brigade's runs; this repository's share was small, but its `gates (macos)` ran on
Blacksmith's macOS runner for every pull request and every push to `master`. Blacksmith
offers no limit that stops jobs at a spend: its one control is an email when a month's
spend passes a threshold (docs.blacksmith.sh, "Settings", "Spending Alerts").

This repository is public. GitHub's standard runners cost nothing on a public
repository, Linux and macOS alike, and their use is not metered against the
organization's plan.

## Decision

Every job of this repository's workflows runs on a runner of GitHub's own:
`ubuntu-24.04` where it ran on `blacksmith-4vcpu-ubuntu-2404`, and `macos-15` where it
ran on `blacksmith-6vcpu-macos-latest`. No workflow names a Blacksmith label. Once
Cavalry and Brigade have done the same, the owner uninstalls Blacksmith's GitHub App from
the organization, so that a Blacksmith label anywhere waits for a runner that never
comes and costs nothing (work item 552). The gates still run on both operating systems
for every pull request and every push to `master`, with the job names branch protection
requires. Each bound is set again from runs on GitHub's runners where there are runs to
measure (`ci.yml`), and doubled until there are (`release.yml`).

## Alternatives considered

- **Keep Blacksmith for Linux, and move macOS to GitHub's runners.** Lost: no limit on
  what is left, and the owner chose to leave Blacksmith whole.
- **Suspend Blacksmith's app first, and move after.** Lost: every job on a Blacksmith
  label would wait until its file moved, and no pull request could merge meanwhile.

## Evidence

The owner's ruling, 2026-12-04, asked with three options (leave Blacksmith; suspend it
today, then move; keep it for Linux only): "Leave Blacksmith (Recommended)" (work item
552).

`ci.yml` on GitHub's runners, at the tree of this change, runs 47367572803 (cold cache)
and 47369742058 (warm), 2026-12-04, both green: gates (linux) 116 s and 76 s, gates
(macos) 111 s and 89 s. On Blacksmith's runners the same jobs took at most 60 s and
99 s over eleven runs (APP-26, 2026-11-03).

## Consequences

CI costs nothing however often it runs. The Linux job is slower, the macOS one about
the same; both stay under the four-minute bound. A macOS job waits when five already
run in the organization, the limit GitHub's Team plan sets. `auto-merge.yml` still
strips the footer of Blacksmith's Codesmith app, which goes with Blacksmith's app and
leaves that step with nothing to do.

Revisit if this repository turns private, where GitHub's minutes are metered: the
organization's GitHub Actions budget stops metered use at zero since 2026-12-04, so CI
would stop rather than bill.

## References

Work item 552 on the Brigade Board. ADR 0004.
