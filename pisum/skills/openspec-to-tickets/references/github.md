# GitHub commands

The main ticket and every slice ticket are **issues**, never sub-issues. Write every body to a
`.md` file in the system temp directory with the Write tool and pass the file; delete it when the
step is done. `<main>` and `<n>` are issue numbers.

## Checks

```bash
gh auth status
gh repo view --json nameWithOwner,defaultBranchRef,squashMergeAllowed
```

`squashMergeAllowed` is `false` → preview warning: the PRs cannot be squash-merged until the
repository allows it. GitHub chooses squash at merge time, so nothing is set on the PR. `Refs #<n>`
and a title without a closing keyword close nothing, so there is no auto-close warning.

## Reading a source issue

```bash
gh issue view <n> --json number,title,body,state,url,comments,labels,subIssues,blockedBy
```

`subIssues` are the existing child tickets.

An issue URL is usable only when its `owner/repo` equals `nameWithOwner`.

## Ticket bodies

```md
## What to build

<the end-to-end behaviour, from the user's perspective>

## Acceptance criteria

- [ ] <criterion>
```

Only assert what the source or the codebase supports; leave open points in a `## Open questions`
checklist.

## Main ticket

```bash
gh issue create --title "<title>" --body-file <file>
```

## Slice ticket

```bash
gh issue create --title "<title>" --body-file <file> --blocked-by <blocker>,<blocker>
```

Leave out `--blocked-by` for a slice ticket without blockers.

## Read-back of a ticket

```bash
gh issue view <n> --json number,title,url,body,blockedBy
```

The title and body are the approved ones, and `blockedBy` holds every blocker.

## Blocking link

The edge is native when the read-back's `blockedBy` holds the blocker. If it does not, or for an edge
added later, set it and read back again:

```bash
gh issue edit <blocked> --add-blocked-by <blocker>
```

If it is still missing, add `Blocked by: #<blocker>` as the first line of the blocked issue's current
body (`gh issue edit <blocked> --body-file <file>`), read it back, and report that native blocking is
unavailable.

## Breakdown comment

```bash
# post
gh issue comment <main> --body-file <file>
# find
gh api --paginate "repos/{owner}/{repo}/issues/<main>/comments" \
  --jq '.[] | select(.body | startswith("## Ticket breakdown")) | {id, author: .user.login, created_at, body}'
# update
gh api --method PATCH "repos/{owner}/{repo}/issues/comments/<comment-id>" -F body=@<file>
```

## Draft PR

GitHub refuses a PR whose branch has no commits beyond its base. Give every branch that has none one
empty commit before pushing it: `git commit --allow-empty -m "Start work on #<n>"`. A slice branch
starts at the feature branch's head, so each one needs its own. Squash merging drops the commit.

```bash
gh pr create --draft --head <branch> --base <target> --title "<ticket title>" --body-file <file>
gh pr view <branch> --json number,title,body,isDraft,baseRefName,url
```

The body is `Refs #<n>`. The read-back must show `isDraft: true`, the right base and the ticket
title. When `gh pr create --draft` fails because the repository does not support drafts, it is a
failed write: stop, with no PR created. If a new PR is not a draft, run `gh pr ready --undo <pr>` and
read back again; if it still is not, run `gh pr close <pr>` and treat it as a failed write.

## Lookups for continuing

| Item | Lookup |
| --- | --- |
| Slice tickets without a number | the title search below |
| Links | `gh issue view <n> --json blockedBy`, or the `Blocked by:` line |
| PR | `gh pr list --head <branch> --state all --json number,title,state,isDraft,baseRefName,url` |

```bash
gh issue list --state all --limit 100 --search '"<title>" in:title' --json number,title,state,url \
  | jq --arg t "<title>" '[.[] | select(.title == $t)]'
```
