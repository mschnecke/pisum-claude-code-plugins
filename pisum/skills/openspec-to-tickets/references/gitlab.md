# GitLab commands

The main ticket and every slice ticket are **issues** without a parent. Write every body to a
`.md` file in the system temp directory with the Write tool and pass the file; delete it when the
step is done. `<main>` and `<iid>` are IIDs.

## Checks

```bash
glab auth status
glab api "projects/:id" | jq '{path_with_namespace, default_branch, squash_option, autoclose_referenced_issues}'
glab api "projects/:id/templates/issues?per_page=100" --paginate | jq -r '.[] | "\(.key)\t\(.name)"'
```

- `squash_option` is `never` → stop; a squashed MR is not possible.
- `autoclose_referenced_issues` is `true` → preview warning: merging the feature branch's
  `Resolve #<iid>` MR into the default branch closes the main ticket.
- Choose the template by the table in [glab-create-issue](../../glab-create-issue/SKILL.md), Step 3.
  All tickets of the run use it. A failed request → stop.

## Reading a source issue

```bash
glab issue view <iid> -F json
glab api "projects/:id/issues/<iid>/notes?per_page=100" --paginate
```

Skip notes with `"system": true`. An issue URL is usable only when its project path equals
`path_with_namespace`. `issue_type` must be `issue`; for anything else stop and ask for an issue.

Existing child tickets of the issue:

```bash
glab api graphql -F path=:fullpath -f iid=<iid> -f query='query($path: ID!, $iid: String!) { namespace(fullPath: $path) { workItem(iid: $iid) { widgets { ... on WorkItemWidgetHierarchy { children { nodes { iid title state webUrl } } } } } } }' \
  | jq '[.data.namespace.workItem.widgets[] | .children.nodes[]?]'
```

## Ticket bodies

Fill the chosen template by [glab-create-issue](../../glab-create-issue/SKILL.md), Steps 3 (fetch),
4 (map), 5 (labels) and 6 (fill in place, no priority). Each ticket's end-to-end behaviour and
acceptance criteria are the content. Step 8's body check (item 2) must pass for every file before the
preview. The approval in that skill's Step 7 is replaced by this skill's one approval.

## Creating a ticket

The same for the main ticket and every slice ticket:

```bash
glab api --method POST "projects/:id/issues" --raw-field title="<title>" --field description=@<file>
```

Then run the read-back below.

## Read-back of a ticket

```bash
glab api "projects/:id/issues/<iid>" | jq '{title, issue_type, labels, description, web_url}'
```

- `issue_type` is `issue`. A reused ticket from version 4.1.0 may be a `task`.
- The description is the posted file without its quick-action lines: every heading on its own line, no
  `- [x]`, and no quick action left.
- `labels` holds every label of the approved `/label` line, if any, and none starting with `priority::`.

When the quick actions were not applied, set the labels, remove the leftover quick-action lines from
the description, and report it:

```bash
glab api --method PUT "projects/:id/issues/<iid>" --raw-field add_labels="<label>,<label>" --field description=@<file>
```

Any other mismatch is a failed write.

## Blocking link

On the **blocked** ticket, once per blocker:

```bash
glab api --method POST "projects/:id/issues/<blocked>/links" \
  --field target_project_id=:fullpath --raw-field target_issue_iid=<blocker> --raw-field link_type=is_blocked_by
glab api "projects/:id/issues/<blocked>/links" | jq '[.[] | {iid, link_type}]'
```

The edge is native only when the read-back shows the blocker with `is_blocked_by`. Without Premium,
GitLab refuses the POST (403 `Blocked issues not available for current license`) or stores a plain
`relates_to`. Neither is a failed write; any other error is. For an edge that is not native, add
`Blocked by: #<blocker>` as the first line of the blocked issue's current description (PUT with
`description=@<file>`, as above), read it back, and report that native blocking is unavailable.

## Breakdown comment

```bash
# post
glab api --method POST "projects/:id/issues/<main>/notes" --field body=@<file>
# find
glab api "projects/:id/issues/<main>/notes?per_page=100" --paginate \
  | jq '[.[] | select(.system == false and (.body | startswith("## Ticket breakdown"))) | {id, author: .author.username, created_at, body}]'
# update
glab api --method PUT "projects/:id/issues/<main>/notes/<note-id>" --field body=@<file>
```

## Draft MR

```bash
glab mr create --draft --squash-before-merge --push=false --yes \
  --source-branch <branch> --target-branch <target> \
  --title "<MR title>" --description-file <file>
glab mr list --source-branch <branch> -F json | jq '[.[] | {iid, title, description, draft, squash, target_branch, web_url}]'
```

The description is `Related to #<iid>`. A branch without commits is fine. The title depends on the
target:

| Target | MR title |
| --- | --- |
| default branch (main ticket) | `Resolve #<iid> <ticket title>` |
| feature branch (slice ticket) | `<ticket title>`, without "Resolve" |

The read-back must show exactly one MR with `draft: true`, `squash: true`, the right target, and the
title `Draft: <MR title>`. If a new MR is not a draft, run
`glab mr update <mr> --draft --yes` and read back again; if it still is not, run
`glab mr close <mr>` and treat it as a failed write. `squash: false` is a failed write too.

## Lookups for continuing

| Item | Lookup |
| --- | --- |
| Slice tickets without a number | the title search below |
| Links | `projects/:id/issues/<iid>/links`, or the `Blocked by:` line |
| MR | `glab mr list --all --source-branch <branch> -F json`, with `state` |

```bash
glab api --method GET "projects/:id/issues" --raw-field search="<title>" --raw-field in=title \
  --raw-field per_page=100 --paginate | jq --arg t "<title>" '[.[] | select(.title == $t) | {iid, title, state, web_url}]'
```
