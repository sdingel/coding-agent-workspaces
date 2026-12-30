# 7: Clarify branch names and dialogs without a ticket

https://github.com/sdingel/coding-agent-workspaces/issues/7

## Progress

- [ ] Spec and notes approved by the developer
- [ ] Code and tests written, all checks pass
- [ ] Reviewed by a subagent, all findings done
- [ ] Pull request created
- [ ] Result approved by the developer

## Notes

- Only `AGENTS.md` changes. The spec stays as it is.
- The branch naming of the process takes precedence over any default branch naming of the
  AI tool.
- `AGENTS.md` explicitly permits the AI to push to the branch of the change, even if its
  tool prescribes another branch. Rule 6 already permits pushing to the branch of the
  change without asking, so extend it instead of adding a second rule.
- Text for dialogs without a ticket, after the paragraph "Every change has a ticket and
  its own branch":

  > The developer can also talk to the AI about the project at any time, without a ticket.
  > In such a dialog, the AI changes nothing in the repository. If it leads to a change,
  > that change starts with a ticket.
- There is no exception for cosmetic changes: they need a ticket, too. `AGENTS.md` already
  says "Every change has a ticket", so this needs no new text.

## Decided by the AI

## Questions and findings

- [ ] Review of the notes: what should the AI do if its tool technically blocks the branch
  of the change? Suggestion: it tells the developer and does not switch to another branch
  on its own.
