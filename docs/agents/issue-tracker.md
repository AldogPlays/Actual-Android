# Issue tracker: GitHub

Issues and specs live in GitHub Issues for AldogPlays/Actual-Android.
Use the `gh` CLI from this repository.

Before creating issues, verify the target with:
`gh repo view --json nameWithOwner`

- Read: `gh issue view <number> --json number,title,body,labels,comments`
- List: `gh issue list --state open`
- Create: `gh issue create --title "..." --body-file <file>`
- Comment: `gh issue comment <number> --body-file <file>`
- Label: `gh issue edit <number> --add-label "..."`
- Remove label: `gh issue edit <number> --remove-label "..."`
- Close: post the explanation, then run `gh issue close <number>`.

Use files for multiline bodies. Represent parent relationships with
GitHub sub-issues when supported; otherwise use “Part of #<parent>”.
Represent dependencies with native issue dependencies when supported;
otherwise use “Blocked by: #<number>”.

## Pull requests as a triage surface

PRs as a request surface: no.

## Skill instructions

“Publish to the issue tracker” means create a GitHub issue.
“Fetch the relevant ticket” means read the GitHub issue.
Follow the current session’s authorization for external writes.
