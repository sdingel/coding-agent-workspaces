# 9: Close the ticket automatically on merge

https://github.com/sdingel/coding-agent-workspaces/issues/9

## Progress

- [x] Spec and notes approved by the developer
- [x] Code and tests written, all checks pass (there are no checks yet)
- [x] Reviewed by a subagent, all findings done
- [x] Pull request created: https://github.com/sdingel/coding-agent-workspaces/pull/10
- [ ] Result approved by the developer

## Notes

- The pull request contains a reference to the ticket that, if possible, closes it on
  merge, e.g. "Closes #12". This replaces the plain link to the ticket in phase 2, step 4
  of `AGENTS.md`. The text does not name GitHub, because GitLab supports the same phrase,
  and other platforms at least get a reference. Text approved by the developer:

  > The AI creates the **pull request** with a short summary and a reference to the ticket
  > that, if possible, closes it on merge, e.g. "Closes #12".

- Only `AGENTS.md` changes. The spec stays as it is. There are no automated checks yet.

## Decided by the AI

## Questions and findings

- [x] Review of the notes: GitHub closes the ticket only if it is a GitHub issue and the
  pull request targets the default branch. The AI suggested adding no rule for other
  ticket systems, because "such as" leaves enough room. The developer approved the notes
  without changes. Later replaced by the correction below.
- [x] Review by a subagent: no findings.
- [x] Correction by the developer after the review: word the sentence independently of
  GitHub. Done, see the notes. The review was not repeated, because the correction is
  small.
