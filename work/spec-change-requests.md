# Spec change requests

Findings of the review by a subagent (dff533e). The developer has decided about all of
them on 2026-12-29.

- [x] 1 (high): "Has commits but no `WORK.md`" is taken for an approval, although the
  developer may have committed the spec before the first session. Only a commit that
  deleted `WORK.md` means that the change is approved.
- [x] 2 (medium): Nothing says that the state must be pushed. Rule 5: the AI commits and
  pushes after every step.
- [x] 3 (medium): Changes to `AGENTS.md` and `process/` have no place in the phases.
  Everything except the spec is code (rule 8).
- [x] 4 (medium): Security decisions of the AI can go unnoticed. Rule 2: the AI also
  lists decisions that affect security.
- [x] 5 (medium): Without subagents, the reviewing session cannot report its findings.
  It writes them into `WORK.md` itself.
- [x] 6 (low): There is no way back once `WORK.md` is deleted. Left as it is: that the
  file can be restored from the Git history is obvious.
- [x] 7 (low): Rule 8 contradicts "The AI keeps this command up to date". Changes to the
  command need the developer's approval, as before.
- [x] 8 (low): Instructions that are only in the ticket are not covered. Everything
  important that is not in the spec goes into the notes. The whole text is copied only if
  the AI cannot read the ticket.
- [x] 9 (low): The template can be copied with its examples, and the review in phase 1 is
  missing in the progress list. Left as it is: examples are always fine and need no special
  treatment.
