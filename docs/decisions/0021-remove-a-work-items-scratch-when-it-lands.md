# 0021. Remove a work item's scratch when it lands

- **Status:** Accepted
- **Date:** 2026-12-24
- **Invariants affected:** 6; nothing in the repository may send a reader to a folder
  that a new machine starts without
- **Supersedes:** none

## Context

*Scratch* is a work item's working files that are no part of what is committed: notes,
logs, screenshots and test output, and a copy of the repository made for the work, with
what was built in that copy. Muster's rules said where scratch goes: the folder
`.ignored/`, which git ignores, or the session's scratchpad, the temporary folder outside
the checkout that a Claude Code session is given for its own files. They said nothing
about when it leaves.

The team works in six repositories under one Brigade Board. On 2026-12-24 a session
cleared the scratch folders of the team's checkouts on the owner's machine. It found
254 entries, 16.18 GB together. 45 of them were old and still named by a plan, a
script, a report or a session's memory, so nobody could tell from a name what was safe
to remove, and a page that named such a path sent its reader to a file that no other
machine has. None of the 254 was in muster's checkout. The rule is the team's, and
muster takes it before the same thing happens here.

A session of muster's works a work item with the repository's own skill,
`.claude/skills/work-item-start/SKILL.md`, and not with the Brigade plugin's skill of
the same name. So the plugin's new step does not reach a muster session unless muster's
skill has it.

## Decision

A work item's scratch ends with the work item. `CLAUDE.md` has the rules, under
"Scratch", and step 5 of the `work-item-start` skill carries them out:

1. A work item's scratch in `.ignored/` is named for its number: `.ignored/<number>/`,
   or a name that starts with `<number>-` or `<number>.`.
2. Nothing may depend on a path in `.ignored/`. No plan, rule, page, script or code
   comment sends a reader to a file there, and no script needs one that an earlier run
   left.
3. What has to outlast the work item is moved out before it lands: a check becomes a
   test or a script, a document becomes a page under `docs/`, a finding goes into the
   landing comment.
4. When the work item is landed and nothing of it is open, the session removes the
   scratch it made for it, without asking.
5. An entry named for the number that the session did not make goes only when it is in
   `.ignored/`, git does not track it, the number was never two work items', and no
   other session is in the checkout. Otherwise it stays, and the landing comment names
   it.
6. Each entry is removed by its literal absolute path, in an `rm` command of its own,
   with no variable, no wildcard and no `cd` before it. A git worktree is removed with
   `git worktree remove`. A copy of the repository with uncommitted changes, or with
   commits on no pushed branch, stays.
7. A session never removes what another running session made. A follower's scratch is
   the follower's to remove.
8. The checkout's own build output, `target/` and the like, is not scratch.

## Alternatives considered

- **Leave scratch until someone clears it.** Lost: that is what the team had, and the
  254 entries are what it gave.
- **Remove an entry because its name is the work item's number.** Lost: in a checkout
  that several sessions share, an entry named `41` can be another session's work in
  progress, or a file git tracks, or a folder named for a version. So the name alone
  removes nothing, and rule 5 has four more conditions.
- **Remove scratch at each merged pull request.** Lost: a work item can take several
  pull requests, and the notes of the first are the working files of the second.
- **One `rm` with a wildcard, or of the whole folder.** Lost: `.ignored/` also holds
  other work items' scratch. A command that names each entry by its full path can be
  read before it runs, by a person and by the check that Claude Code runs on a
  deletion. A path built from a variable that turns out empty removes the wrong
  folder.
- **The leading session removes a follower's files.** Lost: the leader cannot know what
  a follower still reads. It tells the follower that the work item is finished, and the
  follower removes its own.

## Evidence

The owner's word, 2026-12-24, to the session that had cleared the checkouts, which then
opened work item 593 for it: "we need to adjust one (or more) skills so that cleanup is
part of our workflow(s)." Asked whether that meant the Brigade plugin's skill as well as
the repositories' own rules, he answered: "yes, product skill too".

The count of 254 entries and 16.18 GB is that session's survey of 2026-12-24, each
entry measured by itself; the Brigade repository's ADR 0065 has its figures.

`git grep -E '\.ignored/[A-Za-z0-9_.-]+'` on `master` on 2026-12-24 (ea495ec) finds no
tracked file that names a path under `.ignored/`. So rule 2 asked for no correction
here.

`git worktree remove` takes a worktree's ignored files with it. In a throwaway
repository with `.ignored/` in its `.gitignore` (git 2.55.0, macOS, 2026-12-24), a
worktree that held nothing of its own but one notes file under `.ignored/` showed
nothing in `git status --porcelain`, `git worktree remove` exited 0, and the worktree's
folder was gone, the notes with it. `scripts/tidy.py` reads that same
`git status --porcelain` before it removes a merged branch's worktree. So scratch that
must stay is moved out of the worktree before `just tidy` runs, and step 6 of the skill
says so.

The Brigade plugin's skill was run four times by a real Claude Code session in a
throwaway project (the Brigade repository's experiment report E19, leg `scratch`). In
the last run the session removed the one file it had made, with one `rm` that named one
absolute path, and left an entry named for its work item's number that it had not
made. Muster's step 5 is held to that skill's bounds. Muster's own step was not run
that way: no gate runs a skill's steps.

## Consequences

- A checkout no longer gathers the working files of finished work items.
- A session deletes files without asking. Rules 5 to 7 bound what it may delete, and a
  deletion that is refused is said once and not tried in another form.
- A note that is worth keeping has to be moved before the work item lands. A session
  that forgets loses it.
- The skill's steps are prose that a model reads. Nothing checks that a session
  follows them. The rule that no tracked file names a path under `.ignored/` could be a
  check of `scripts/lint-docs.py`; it is not one yet.
- Revisit when the Brigade plugin's skill changes its bounds, or when a session removes
  something it should have kept.

## References

- Work item 593 on the Brigade Board.
- `CLAUDE.md`, "Scratch"; `.claude/skills/work-item-start/SKILL.md`, steps 3, 5 and 6;
  `docs/how-to/implement-a-feature.md`.
- The Brigade repository, `appshapes/brigade`: `skills/work-item-start.md`, step 6,
  "Clear the scratch", whose bounds step 5 is held to. Beside it, `skills/work-item.md`
  says what a `was <number>:` line of `brigade work-item show` means, and
  `skills/team-messaging.md` what `brigade sessions --here` prints when it cannot tell
  which sessions are here. ADR 0065 there is the plugin's decision, and
  `docs/experiments/E19-work-item-start-leads.md` has the four runs.
