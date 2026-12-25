# Change requests from the human's review

Findings on the scaffold draft. They are collected first and then implemented
together.

- [ ] `AGENTS.md`: `work/` is mentioned in rule 6 and the implementation notes in
  rule 4 before they are introduced. Add a short section "Where things are" before
  the ground rules, covering `spec/`, `process/`, `work/` (with `status.md` and
  `implementation-notes.md`) and `ARCHITECTURE.md`. Agreed.
- [ ] `AGENTS.md`, rule 7: add the reason for English. It is the common language if
  more developers join later. Agreed.
- [ ] Delete `work/implementation-notes.md`. Everything else in it has been
  transferred to the scaffold. That there are no IDs needs no explanation.
- [ ] `AGENTS.md`, session rule: specify the change of session unambiguously.
  Recommended by the AI at the human's request:
  - A new session is a separate session that knows only the files and that the
    human can open and talk to. A subagent does not count.
  - Handover: update `work/status.md`, commit and push. Then start the new session
    with nothing but the ticket, the branch and the step. Everything else is in the
    files. If the tool cannot start sessions, ask the human to do so.
  - The dialog with the human continues in the new session. The old one tells the
    human where to find it, and is finished. The exception is step 6, where the
    implementer session stays open until the review is completed.
