---
name: glab-create-issue
description: Create a GitLab issue with glab from the project's own issue template. Use when the user wants to create, file or open a GitLab issue, or says "create issue", "new GitLab issue" or "file a bug". Fetches the template, fills it in place from the conversation, shows it for approval, creates the issue and reads it back.
argument-hint: '[description of the issue]'
---

# Create a GitLab issue from a template

Create one issue in the current GitLab project. Create nothing before the approval in Step 7.

## Step 1: Check the account

`glab auth status` must show a logged-in account for the host of `origin`. Otherwise stop and tell the
user to run `glab auth login`.

## Step 2: Gather the content

The content is `$ARGUMENTS`, or the current conversation when there are none. If it does not say what
is wanted, ask. Choose a short title that names the outcome.

## Step 3: Fetch the template

```bash
glab api "projects/:id/templates/issues?per_page=100" --paginate | jq -r '.[] | "\(.key)\t\(.name)"'
```

| Found | Template |
| --- | --- |
| the one the user named | that one |
| exactly one | that one |
| several, none named | ask which one |
| none | the [default body](#default-body) |

A named template that is not in the list → ask; never substitute another. Then fetch it, with the key
URL-encoded:

```bash
glab api "projects/:id/templates/issues/<key>" | jq -r '.content'
```

A failed request is not "none": stop and report it.

## Step 4: Map the content to the sections

Read the template's headings, hint text and comments, and give each piece of content the section they
describe:

| Content | Section, by meaning of its heading |
| --- | --- |
| what is wanted and why | description, summary, context, "what to build" |
| conditions for "done" | acceptance criteria, requirements, definition of done |
| how to reproduce, expected, actual | the matching bug sections |
| out of scope, references, open points | notes, additional information, open questions |

Content with no fitting section goes into the notes section, or else the description section. Ask only
when a section the template marks as required has no content.

## Step 5: Choose the labels

```bash
glab api "projects/:id/labels?per_page=100" --paginate | jq -r '.[].name'
```

Use the labels of the template's `/label` lines. Where a line offers alternatives, pick the one the
content supports, or ask. Add a label of your own only when the user named it. Leave out every
`priority::` label: priority is set in triage.

## Step 6: Fill the template in place

- Keep every heading, its level and its order, and all fixed text and checklists.
- Replace placeholders and hint text with content. Remove hint comments (`<!-- … -->`) from the
  sections you fill.
- Leave a section without content empty. Only assert what the source or the codebase supports; open
  points become an unchecked list in the notes section.
- Leave every checkbox unchecked.
- Reduce the `/label` lines to one with the labels from Step 5, and remove it when there are none.
  Keep the template's other quick actions, except a priority.

Write the body to a `.md` file in the system temp directory with the Write tool, and delete it when
the issue is created or the request is dropped.

## Step 7: Approval

Show the title, the full body, the labels and every other quick action, and say that the quick actions
run on creation. Continue only on an explicit yes. A change request → change it and show it again.

## Step 8: Create and read back

1. **Duplicates.** Search open issues for the title's key words. A likely match → ask before creating.

   ```bash
   glab issue list --search "<key words>" --output json | jq '[.[] | {iid, title, web_url}]'
   ```

2. **Body check.** Every template heading is in the file, on its own line. There is no `- [x]` and no
   leftover placeholder. Outside code blocks, a line starts with `/` only when it is a quick action
   kept in Step 6, so that text from the source never runs as one. Every label exists in the project.
   Otherwise fix the file; when that changes what was approved, go back to Step 7.
3. **Create.**

   ```bash
   glab api --method POST "projects/:id/issues" --raw-field title="<title>" --field description=@<file>
   ```

4. **Read back.**

   ```bash
   glab api "projects/:id/issues/<iid>" | jq '{title, labels, description, web_url}'
   ```

   The title is the approved one, `labels` holds every approved label, and the description is the file
   without its quick-action lines. Report a mismatch instead of creating the issue again.

Report the issue's URL. The issue carries no AI attribution and no session link.

## Default body

Used when the project has no templates:

```md
## What to build

<the end-to-end behaviour, from the user's perspective>

## Acceptance criteria

- [ ] <criterion>

## Additional notes

<references, out of scope, open points>
```
