# Spec change requests

Findings of the review by a subagent (dff533e). The suggestions are recommendations of
the AI; the developer has not decided about them yet.

- [ ] 1 (high): "Has commits but no `WORK.md`" is taken for an approval, although the
  developer may have committed the spec before the first session. Only a commit that
  deleted `WORK.md` means that the change is approved.
- [ ] 2 (medium): Nothing says that the state must be pushed. Rule 5: the AI commits and
  pushes after every step.
- [ ] 3 (medium): Changes to `AGENTS.md` and `process/` have no place in the phases.
  Rule 8: they count as code, so the AI writes them in phase 2 and a subagent reviews
  them.
- [ ] 4 (medium): Security decisions of the AI can go unnoticed. Rule 2: the AI also
  lists decisions that affect security.
- [ ] 5 (medium): Without subagents, the reviewing session cannot report its findings.
  It writes them into `WORK.md` itself.
- [ ] 6 (low): There is no way back once `WORK.md` is deleted. If anything has to change
  after that, the AI restores the file from the Git history, and the developer approves
  again.
- [ ] 7 (low): Rule 8 contradicts "The AI keeps this command up to date". Drop the
  sentence, so that rule 8 also applies to the command.
- [ ] 8 (low): Instructions that are only in the ticket are not covered. The copied ticket
  counts as part of the notes.
- [ ] 9 (low): The template can be copied with its examples, and the review in phase 1 is
  missing in the progress list. Mark the examples and add the item.
