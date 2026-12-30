# 7: Clarify branch names and dialogs without a ticket

https://github.com/sdingel/coding-agent-workspaces/issues/7

## Progress

- [x] Spec and notes approved by the developer
- [x] Code and tests written, all checks pass (there are no automated checks yet)
- [ ] Reviewed by a subagent, all findings done
- [ ] Pull request created
- [ ] Result approved by the developer

## Notes

- Only `AGENTS.md` changes. The spec stays as it is. There are no automated checks yet.
- The branch naming of the process takes precedence over any default branch naming of the
  AI tool.
- `AGENTS.md` explicitly permits the AI to push to the branch of the change, even if its
  tool prescribes another branch. Rule 6 already permits pushing to the branch of the
  change without asking, so extend it instead of adding a second rule.
- If the tool technically blocks the branch of the change, the AI tells the developer and
  does not switch to another branch on its own.
- Every session is a free dialog until the developer names a ticket or branch to work on.
  The sentence "When you start a session, switch to the branch of the change and read
  `WORK.md`" assumes that every session is about a change, so it is reworded. Text
  approved by the developer:

  > Every session starts as a free dialog about the project, until the developer names a
  > ticket or branch to work on. In a free dialog, the AI changes nothing in the
  > repository. If the developer asks for a change without a ticket, the AI asks for one or
  > offers to create it.
  >
  > As soon as the session is about a change, switch to its branch and read `WORK.md`.

  The sentence "Every change has a ticket and its own branch" and the rest of that
  paragraph stay.
- There is no exception for cosmetic changes: they need a ticket, too. `AGENTS.md` already
  says "Every change has a ticket", so this needs no new text.

## Decided by the AI

## Questions and findings

- [x] What should the AI do if its tool technically blocks the branch of the change?
  Decided by the developer, see the notes.
- [x] How is a free dialog distinguished from the process? Decided by the developer, see
  the notes.
- [x] Review: rule 6 lacked "technically", so a mere instruction of the tool could be read
  as a block. Fixed.
- [x] Review: "This name" in phase 1, step 1 was ambiguous. Fixed.
- [ ] Review: "until the developer names a ticket or branch to work on" does not literally
  cover a coding session started by the AI. This is text approved by the developer, so the
  developer decides. Possible wording: "until a ticket or branch to work on is named".
