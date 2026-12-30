# 9: Close the ticket automatically on merge

https://github.com/sdingel/coding-agent-workspaces/issues/9

## Progress

- [x] Spec and notes approved by the developer
- [x] Code and tests written, all checks pass (there are no checks yet)
- [x] Reviewed by a subagent, all findings done
- [x] Pull request created: https://github.com/sdingel/coding-agent-workspaces/pull/10
- [ ] Result approved by the developer

## Notes

- The pull request contains a phrase such as "Closes #12", so that GitHub closes the
  ticket automatically on merge. This replaces the plain link to the ticket in phase 2,
  step 4 of `AGENTS.md`.
- Only `AGENTS.md` changes. The spec stays as it is. There are no automated checks yet.

## Decided by the AI

## Questions and findings

- [x] Review of the notes: GitHub closes the ticket only if it is a GitHub issue and the
  pull request targets the default branch. The AI suggested adding no rule for other
  ticket systems, because "such as" leaves enough room. The developer approved the notes
  without changes.
- Wording suggested by the AI in the dialog, not prescribed: "The AI creates the **pull
  request** with a short summary and a phrase such as "Closes #12", so that GitHub closes
  the ticket on merge."
- [x] Review by a subagent: no findings.
