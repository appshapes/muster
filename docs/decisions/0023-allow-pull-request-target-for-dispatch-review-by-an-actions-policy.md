# 0023. Allow `pull_request_target` for `dispatch review` alone, by an Actions policy of the repository

- **Status:** Accepted
- **Date:** 2026-12-24
- **Invariants affected:** 6; the review loop of ADR 0004 and ADR 0005 is unchanged
- **Supersedes:** none

## Context

ADR 0005 starts the reviewer from `.github/workflows/dispatch-review.yml`, which runs on
`pull_request_target`. That trigger is there for one reason: a run that Dependabot's
own events raise on `pull_request` gets a read-only token and no secrets, so it cannot
start the reviewer. A run on `pull_request_target` gets the permissions the workflow
declares, and Dependabot's pull requests reach the reviewer like any other. The workflow
holds no secret, checks out nothing and runs nothing from the pull request.

GitHub now restricts `pull_request_target` on public repositories by default. This
repository is public. From 2026-12-08 every run of `dispatch review` ended in
`startup_failure` with no job: two runs for a Dependabot pull request on 2026-12-08,
four for Dependabot's pull requests 39 and 40 on 2026-12-15, and three for pull
request 41 on 2026-12-24. The last runs that started were on 2026-12-01. So no review
started for sixteen days, and nothing told anyone: a pull request with green checks and
the `auto-merge` label waited. `gh run view <id>` said only "This run likely failed
because of a workflow file issue". The run's page on github.com said why: "GitHub
restricts `pull_request_target` on public repositories by default. To allow the event
trigger, configure an Actions policy." The workflow file's one change between the last
run that started and the first that failed was its runner label, on 2026-12-04
(74fa213, ADR 0019).

Cavalry, whose review loop muster's is copied from, met the same fault on 2026-12-05
and settled it on 2026-12-13 (Cavalry's ADR 0184). Nobody carried that to muster.

An *Actions policy* is a rule of the repository's settings, outside the repository's
files. It names the workflows it applies to by path and the events they may run on. A
fork of this repository, or a repository made again from it, does not carry it.

## Decision

The repository has one Actions policy, id 40222, "Allow pull_request_target for
dispatch review": enforcement `active`, for the one workflow path
`.github/workflows/dispatch-review.yml`, with the one rule `restrict_action_events` that
allows `pull_request_target`. It is Cavalry's policy, with the same name and the same
body. No other workflow may run on `pull_request_target`, and `dispatch-review.yml`
keeps its trigger. The rule is an allow-list of events for that path, so a trigger added
to the workflow later is added to the policy in the same change. The workflow's header
names the policy, says what its absence looks like, and gives the commands that read it
and make it again; `docs/how-to/ask-the-agent.md` has the case under "When it does not
work".

## Alternatives considered

- **Change the trigger to `pull_request`.** Lost for now: a run that Dependabot's own
  events raise on `pull_request` gets a read-only token and no secrets, so it could not
  start the reviewer for Dependabot's pull requests (the workflow's header; ADR 0005,
  Context). ADR 0005's other gap of that trigger, the exchange's check of the workflow
  file, belongs to the reviewer, which runs on `workflow_dispatch` and does not change
  here. Whether something else now covers that gap is left open: this decision only
  makes the loop start again.
- **Start each review by hand,** with the call the workflow makes: `gh workflow run
  review-pull-request.yml --ref master -f pr_number=<n> -f head_sha=<sha>`. Lost: every
  pull request, the fixer's pushes and Dependabot's weekly ones included, would need a
  person or a session to start its review. The loop exists so that none does.
- **Allow `pull_request_target` for every workflow of the repository.** Lost: only
  `dispatch-review.yml` needs it, and a policy for one path keeps a workflow added later
  from running in the base's context without anyone deciding it.

## Evidence

- The owner's word, 2026-12-24, to the session that found the fault on pull request 41:
  "regarding `muster`, go ahead and make any `pull_request_target` adjustments needed."
- The failed runs, `startup_failure` with no job: 47996605956 and 47996606599
  (2026-12-08); 49473383091, 49473383125, 49473442613 and 49473442722 (2026-12-15);
  51605915366, 51605919293 and 51607824881 (2026-12-24). The last runs that started
  before them were on 2026-12-01: 46587245739, which succeeded, and 46587248312 a second
  later, which was skipped.
- The repository's policies before: `gh api -H "X-GitHub-Api-Version: 2026-03-10"
  repos/appshapes/muster/actions/policies` returned `{"total_count":0,"policies":[]}`.
  Cavalry's returned its one policy, id 31416, and its `dispatch review` runs of the
  same day succeeded.
- The policy was made on 2026-12-24 with
  `gh api -i -X POST -H "X-GitHub-Api-Version: 2026-03-10" repos/appshapes/muster/actions/policies --input <file>`,
  which answered `201 Created` and the new policy. The file held this body; `exclude` is
  in it though it is empty, as Cavalry's ADR says GitHub requires:

  ```json
  {
    "name": "Allow pull_request_target for dispatch review",
    "enforcement": "active",
    "conditions": {
      "workflow_path": {
        "include": [".github/workflows/dispatch-review.yml"],
        "exclude": []
      }
    },
    "rules": [
      {
        "type": "restrict_action_events",
        "parameters": { "allowed_events": ["pull_request_target"] }
      }
    ]
  }
  ```

- The policy as GitHub holds it: the list command with `/40222` at its end returns those
  fields, and the ones GitHub adds: the id, `"target":"actions"`, where the policy comes
  from, its dates and its links.
- After the policy, with the `review` label added to each pull request: run 51624698551
  of `dispatch review`, for pull request 41, succeeded and started the reviewer (run
  51624715574, which requested changes). Runs 51624888285 and 51624895686, for
  Dependabot's pull requests 39 and 40, succeeded and started runs 51624914245 and
  51624917235. Pull request 40 was approved and merged within two minutes of its run; 39
  got a request for changes, and the fixer's run followed it. The push that answered the
  review of pull request 41 raised run 51627586664 with no label. The other workflows
  start as before.
- Of the team's six repositories, only Cavalry and muster have a workflow on
  `pull_request_target`, read from each one's `.github/workflows/` on 2026-12-24.

## Consequences

- The review loop rests on a setting outside the repository's files. Whoever forks the
  repository, or makes it again, makes the policy too. The workflow's header says how.
- A new trigger on `dispatch-review.yml` is a change to the policy as well.
- A `startup_failure` of `dispatch review` with no job is the first sign that the policy
  is missing or changed. Read the run's page on github.com, where GitHub names the
  reason; `gh run view` does not show it.
- Nothing tells anyone when the review stops starting: the pull request waits, and its
  checks are green. The `pr` skill looks in two places, step 7, "Confirm the review
  started", and its rule for a head with no review after fifteen minutes, and both now
  name this case. They look only for a pull request a session opened. Dependabot's wait
  until someone reads the list of pull requests.
- Revisit when GitHub changes this default again, or when the trigger moves off
  `pull_request_target`.

## References

- Work item 596 on the Brigade Board, which this decision was carried by; found on work
  item 593's pull request, 41.
- The number: an ADR on the branch of pull request 39, open when this one was written,
  holds 0022. Should that pull request close unmerged, 0022 stays unused.
- ADR 0004 (the loop), ADR 0005 (the trigger and why), ADR 0019 (the runner label, the
  only other change to the workflow in that time).
- Cavalry's ADR 0184, the same decision there.
- `.github/workflows/dispatch-review.yml`, its header.
- `docs/how-to/ask-the-agent.md`, "When it does not work".
