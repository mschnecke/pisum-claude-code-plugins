# GitLab commands

The main ticket is an **issue**, each sub-ticket a **Task** whose parent is that issue. Write every
body to a `.md` file in the system temp directory with the Write tool and pass the file; delete it
when the step is done. `<main>` and `<iid>` are IIDs.

## Checks

```bash
glab auth status
glab api "projects/:id" | jq '{path_with_namespace, default_branch, squash_option, autoclose_referenced_issues}'
glab api "projects/:id/templates/issues?per_page=100" --paginate | jq -r '.[] | "\(.key)\t\(.name)"'
```

- `squash_option` is `never` → stop; a squashed MR is not possible.
- `autoclose_referenced_issues` is `true` → preview warning: merging the feature branch's
  `Resolve #<iid>` MR into the default branch closes the main ticket. Sub-ticket MRs merge into the
  feature branch; their `Resolve #<iid>` commit titles can close the sub-tickets in that same merge.
- Choose the template by the table in [glab-create-issue](../../glab-create-issue/SKILL.md), Step 3.
  All tickets of the run use it. A failed request → stop.

## Reading a source issue

```bash
glab issue view <iid> -F json
glab api "projects/:id/issues/<iid>/notes?per_page=100" --paginate
```

Skip notes with `"system": true`. An issue URL is usable only when its project path equals
`path_with_namespace`. `issue_type` must be `issue`: a Task cannot have Tasks as children, so for
anything else stop and ask for an issue.

## Ticket bodies

Fill the chosen template by [glab-create-issue](../../glab-create-issue/SKILL.md), Steps 3 (fetch),
4 (map), 5 (labels) and 6 (fill in place, no priority). Each ticket's end-to-end behaviour and
acceptance criteria are the content. Step 8's body check (item 2) must pass for every file before the
preview. The approval in that skill's Step 7 is replaced by this skill's one approval.

## Main ticket

```bash
glab api --method POST "projects/:id/issues" --raw-field title="<title>" --field description=@<file>
```

Then run the read-back below (without the parent).

## Sub-ticket

```bash
glab work-items create --type task --parent <main> --title "<title>" --description-file <file> -F json
```

## Read-back of a ticket

`glab work-items` is experimental, so confirm what was stored:

```bash
glab api "projects/:id/issues/<iid>" | jq '{title, issue_type, labels, description, web_url}'
glab api graphql -F path=:fullpath -f iid=<iid> -f query='query($path: ID!, $iid: String!) { namespace(fullPath: $path) { workItem(iid: $iid) { workItemType { name } widgets { ... on WorkItemWidgetHierarchy { parent { iid } children { nodes { iid title state webUrl } } } } } } }' \
  | jq '.data.namespace.workItem | {type: .workItemType.name, hierarchy: (.widgets | map(select(has("children"))) | first)}'
```

- Type is right, and a Task's `parent.iid` is `<main>`.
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
`Blocked by: #<blocker>` as the first line of the blocked Task's current description (PUT with `description=@<file>`, as above), read it back, and report that native blocking
is unavailable.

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
  --title "Resolve #<iid> <ticket title>" --description-file <file>
glab mr list --source-branch <branch> -F json | jq '[.[] | {iid, title, description, draft, squash, target_branch, web_url}]'
```

The description is `Related to #<iid>`. A branch without commits is fine.

The read-back must show exactly one MR with `draft: true`, `squash: true`, the right target, and the
title `Draft: Resolve #<iid> <ticket title>`. If a new MR is not a draft, run
`glab mr update <mr> --draft --yes` and read back again; if it still is not, run
`glab mr close <mr>` and treat it as a failed write. `squash: false` is a failed write too.

## Lookups for continuing

| Item | Lookup |
| --- | --- |
| Sub-tickets | `children` of `<main>` in the GraphQL query above |
| Links | `projects/:id/issues/<iid>/links`, or the `Blocked by:` line |
| MR | `glab mr list --all --source-branch <branch> -F json`, with `state` |
