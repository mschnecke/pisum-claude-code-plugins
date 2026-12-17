---
name: openspec-to-tickets
description: Break a plan, an issue or the conversation into a main ticket and blocking-linked tracer-bullet slice tickets, with a branch, a draft MR/PR and an OpenSpec proposal for each.
argument-hint: '[plan-or-spec-file | issue]'
disable-model-invocation: true
---

# OpenSpec to tickets

Turn a plan into one **main ticket** and **tracer-bullet** slice tickets with **blocking edges**. Give
each ticket a branch and a draft MR/PR, and put an OpenSpec proposal on every slice branch.

Slice tickets are ordinary, independent issues. Never create them as Tasks, sub-issues or children of
the main ticket.

There is **one approval**, in Step 6. Before it, create nothing: no ticket, branch, MR/PR or commit.
After it, run to the end and ask only where a step says so.

Tracker commands live in the references. Read only the one that matches the repository:
[gitlab.md](references/gitlab.md) or [github.md](references/github.md).

**On a failed write**, stop at once. Report what exists, what is missing, and that invoking the skill
with the main ticket continues the run.

## Step 1: Preconditions

Check all of them. A failed check stops the run before anything is drafted.

1. **Tracker.** `git remote get-url origin` names a GitLab or GitHub host (an SSH alias counts). If
   the host does not tell which, ask. Read the matching reference now.
2. **CLI and repository settings.** Run the reference's *Checks*. They give the default branch and the
   warnings for the preview.
3. **Clean tree.** `git status --porcelain` prints nothing. Otherwise ask how to proceed; the changes
   stay as they are.
4. **Current remote.** `git fetch origin --prune` succeeds.
5. **OpenSpec.** `git ls-tree -d origin/<default> openspec` prints an entry, `openspec --version`
   works, and the `openspec-propose` skill is available. If not, tell the user to set up OpenSpec on
   the default branch first.

## Step 2: Resolve the source

The source is `$ARGUMENTS`:

- **An issue** (number, `#number` or URL) → it becomes the main ticket. Read its description and all
  its comments; where a comment supersedes the description, the comment wins. Its description and
  state stay unchanged. An issue of another repository → stop and tell the user to run the skill in a
  checkout of that repository.
- **A file path** → read the whole file.
- **Other text** → use it as the plan.
- **Nothing** → use the current conversation, without asking the user to restate it. If it holds
  several candidate plans, ask which one.

When the main ticket has a breakdown comment (the reference's *find* command), this is a **continued
run**: go to [Continuing a run](#continuing-a-run).

## Step 3: Explore the codebase

Read what the plan touches: the affected layers, the OpenSpec specs on `origin/<default>` and the
project's vocabulary. Look for prefactoring that makes the change easy. Done when every layer the plan
touches is named with its real modules.

## Step 4: Draft the breakdown

Draft the main ticket and its slice tickets:

- **Tracer bullet.** Each slice ticket is a narrow but *complete* path through every affected layer
  (schema, API, UI, tests). It is verifiable on its own and fits one fresh context window.
- **Prefactoring first**, in its own slice ticket that blocks the ones it makes easy.
- **Wide refactor → expand–contract.** When one mechanical change would break call sites across the
  codebase: an *expand* step adds the new form beside the old, *migrate* batches are blocked by it,
  and a *contract* step, blocked by every batch, deletes the old form.
- **Unique titles.** A continued run may have to find slice tickets by title.
- **Blocking edges.** Each slice ticket names the slice tickets that must be completed before it can
  start, or "none". Parallel slice tickets that would change the same OpenSpec requirement get an edge
  or are merged.

Done when every part of the plan is in a slice ticket or listed as out of scope, and the slice tickets
can be put in an order with every blocker before what it blocks. Resolve a **cycle** with the user
before going on.

## Step 5: Quiz the user

Show the breakdown as a numbered list in that order. For each slice ticket: title, what it delivers,
blocked by. Ask whether the granularity is right, whether each edge really gates its ticket, and what
to merge or split. When the main ticket is an existing issue that already has child tickets, ask how
they belong to the breakdown.

Iterate until the user approves the breakdown.

## Step 6: Preview and the one approval

Write the full ticket bodies by the reference's *Ticket bodies*. Check for an existing
[feature branch](#feature-branch). Then show in one message:

- the full title and body of every ticket to be created;
- every branch with its base, and every MR/PR with its title and target, all as drafts;
- every slice ticket that gets an OpenSpec proposal;
- an existing feature branch: that it is reused, its own commits, which of them are **unpushed** (they
  become visible and part of every slice branch), and how far it is behind the default branch;
- the number of branches that receive a push (each push may start CI);
- the warnings from Step 1;
- that the approval covers the whole run, including the proposals, commits and pushes.

Continue only on an explicit yes. A change request → change it and show the preview again.

### Feature branch

A new main ticket has no branch yet. For an existing one, look for `feature/<main-id>-*`:

```bash
git for-each-ref --format='%(refname)' 'refs/heads/feature/<main-id>-*' 'refs/remotes/origin/feature/<main-id>-*'
```

| Found | Feature branch |
| --- | --- |
| nothing | `feature/<main-id>-<slug>`, created from `origin/<default>` |
| one name, no commits in `origin/<default>..<branch>` | reused, fast-forwarded to `origin/<default>` |
| one name, with own commits | reused as it is, also when it is behind the default branch |
| one name, local behind remote | the local branch is fast-forwarded to the remote first |
| one name, local and remote diverged | **stop and ask** which state to use |
| several names | **stop and ask** which one to use |

Its commits are always kept: move it only by fast-forward and push it only as a plain push, after the
approval.

`<slug>` is the ticket title in kebab-case: lowercase ASCII letters, digits and hyphens, at most 40
characters.

## Step 7: Publish the tickets

1. **Main ticket.** Create it unless the source is an existing issue. Done when its read-back matches.
2. **Breakdown comment.** Post it on the main ticket in the format below, *before any slice ticket*.
   Done when the *find* command returns exactly this comment.
3. **Slice tickets**, blockers first. Right after creating each one, replace `pending` in its `Ticket:`
   line of the breakdown comment with its number. Done when every slice ticket's read-back matches and
   the comment, read back, holds every number.
4. **Blocking links.** Set and read back every edge. Done when each edge is either natively blocking
   or written as a "Blocked by" line and noted for the report.

```md
## Ticket breakdown

### 1. <title>

- Ticket: pending
- Delivers: <what it delivers>
- Blocked by: none

### 2. <title>

- Ticket: pending
- Delivers: <what it delivers>
- Blocked by: 1
```

`Blocked by` holds the numbers of this list; `Ticket` becomes `#<slice-id>`.

Tickets, comments, MRs and PRs carry no AI attribution and no session link.

## Step 8: Branches and draft MRs/PRs

Finish this step for **all** tickets before the first proposal. Where the reference asks for an empty
commit, make it before the push.

1. **Feature branch.** Take it from the table in Step 6. A new one:

   ```bash
   git switch --no-track -c feature/<main-id>-<slug> origin/<default>
   ```

   A reused one: `git switch <branch>`, then `git merge --ff-only <target>` where the table asks for
   a fast-forward. Then `git push -u origin <branch>`. Done when the local and remote branch are the
   same commit.
2. **Its draft MR/PR** into the default branch. Done when the read-back shows a draft with the right
   title and target.
3. **Each slice branch**, from the *feature branch*, whatever blocks the ticket:

   ```bash
   git switch --no-track -c feature/<slice-id>-<slug> feature/<main-id>-<slug>
   git push -u origin feature/<slice-id>-<slug>
   ```

4. **Its draft MR/PR** into the *feature branch*. Its title is the ticket title, without "Resolve" or
   another closing keyword. Done when every slice ticket's read-back shows a draft with the right title
   and target.

Every MR/PR is created as a draft and stays one. When drafts are not available, that is a failed
write. MR/PR descriptions hold only the ticket reference, with no closing keyword and no
implementation summary.

## Step 9: Propose on every slice branch

For each slice ticket, blockers first:

1. `git switch <slice-branch>`.
2. **Read the blockers' proposals**, direct and indirect, from their branches:

   ```bash
   git ls-tree -r --name-only origin/<blocker-branch> openspec/changes/<blocker-change>
   git show origin/<blocker-branch>:<path>
   ```

3. **Invoke `openspec-propose`** with the slice ticket (title, body, URL) as the request, a change name
   no other slice branch uses, and these rules:
   - Write the delta **as if the blockers' changes were already archived**. A requirement that a
     blocker adds or modifies is changed with a MODIFIED requirement that starts from the blocker's
     full text. The blockers' files are not copied, and requirements that stay the same are not
     repeated.
   - A delta for a capability missing from the main specs has a `## Purpose` of at least 50 characters.
     When a blocker's delta has one, copy it. `proposal.md` lists a capability that a blocker adds under
     *Modified Capabilities*.
   - `proposal.md` names each blocker's ticket and change as **archive first**.

   Where these rules differ from the artifact instructions of OpenSpec, these rules win.

   A question that would change the scope goes to the user; after the answer, go on with this
   slice ticket and the remaining ones. `openspec-propose` ends with "stop and wait": here that ends the
   planning of *this slice ticket*. The approval in Step 6 covers the next one. Nothing is implemented.
4. **Validate.** `openspec validate <change> --strict` passes; otherwise fix the artifacts and
   validate again. Read its messages too: one saying that archiving would refuse the delta is accepted
   only when a blocker's proposal provides the missing spec or requirement. Otherwise fix the delta.
5. **Check for an overlap.** Compare the delta's requirements with those of every existing proposal of
   this breakdown. When this slice ticket changes a requirement that a slice ticket also changes which does not
   block it, directly or indirectly, **ask** before committing. On a yes, this slice ticket is the
   blocked one: set and read back the link, update the breakdown comment, and go back to 2. On a no,
   settle with the user how to go on.
6. **Commit and push.** `git status --porcelain --untracked-files=all` lists only files under
   `openspec/changes/<change>/`. Then:

   ```bash
   git add openspec/changes/<change>
   git commit -m "Propose <change> for #<slice-id>"
   git push
   ```

   The message has no closing keyword.

A slice ticket is done when `git diff --name-only origin/<feature-branch>...origin/<slice-branch>` lists
only files of its one new change. The step is done when that holds for every slice ticket.

## Step 10: Report

`git switch <feature-branch>`, then report:

- per ticket: URL, blockers, branch, MR/PR URL, OpenSpec change;
- the slice tickets that **can start now** (no blockers);
- the **archive order** of the changes: blockers first, because archiving a blocked change early is
  refused or loses the blocker's text, and strict validation does not catch it;
- for a blocked slice ticket: update its branch from the feature branch once its blockers are merged;
- that merging a slice MR/PR does not close its ticket: close it by hand after the merge;
- edges without a native link, reused MRs/PRs that are no longer drafts, corrected labels, and any
  other deviation.

## Continuing a run

The breakdown is the one in the comment; nothing is split again. With several matching comments, ask
which one counts.

1. Match existing slice tickets to the breakdown by the `Ticket:` line. Where it is `pending` or missing
   (comments from version 4.1.0), search by the exact title, leaving out the main ticket. One hit → it
   is reused: the preview names it as found by title, and after the approval its number goes into the
   comment. Several hits → ask. Reused tickets that are children of the main ticket stay so.
2. Look up what exists, by the reference's *Lookups for continuing*:
   - links; a "Blocked by" line counts as an existing edge;
   - branches: `feature/<id>-*`, local and remote, judged by the table in Step 6. For a slice branch, read
     the feature branch wherever the table says `origin/<default>` or default branch;
   - MRs/PRs by source branch. Open ones are reused in the state they are in, also when no longer a
     draft. A merged one means that the ticket is finished: skip it. A closed one → ask;
   - proposals: the change that `git diff --name-only <feature-branch>...<slice-branch> -- openspec/changes`
     lists, on the local or the remote slice branch. One that does not pass strict validation is finished
     in Step 9. A local commit that is not pushed counts and is listed in the preview.
3. Write the missing ticket bodies again from the comment and the source, then run Step 6. Its preview
   also names the **breakdown comment's author**, because others can comment too, and lists what is
   reused and what is missing.
4. After the approval, run Steps 7–10 for the missing items only. Read reused items back too, except
   their texts, and report a mismatch instead of changing them. With nothing missing, skip the approval
   and go to Step 10.
