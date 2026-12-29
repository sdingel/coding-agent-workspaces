# Concept for the simplified workflow

Result of the dialog between the developer and the AI so far. Input for step 2: the
new texts for `AGENTS.md` and `process/` are based on it. Deleted with `work/`.

## Decided by the developer

- The workflow becomes much simpler: fewer steps, no frequent returns to earlier
  steps. It must be easy to overview for humans and also suit simpler, self-hosted
  models.
- The developer writes the spec. This forces real thinking, keeps the spec short, and
  avoids approving long texts without really checking them.
- The AI reviews the spec and gives hints. It names problems and possible approaches,
  but does not supply text for the spec.
- Tickets stay, as an explicit history. They are short. Commit messages contain the
  ticket number.
- `work/` stays, because the AI cannot always access tickets. The developer can then
  give it the number and the text of the ticket, and the workflow still works.

## Proposed by the AI, no objection so far

Confirm these with the developer when drafting the texts.

### Two processes

| | Specifying | Coding |
| --- | --- | --- |
| Writes | developer | AI |
| Reviews | AI, in dialog | automated checks, a fresh AI session, then the developer |
| Ends with | "build it" | merge |

- Whoever writes does not review, and whoever reviews does not change anything.
- Hints from the AI are suggestions, those from the developer are binding.
- There is no separate approval of the ticket or the spec.
- Problems are solved where they are noticed, without going back formally.

### Specifying

- On request, the AI may make mechanical changes to the spec: spelling, translation,
  renaming.
- Missing details are not a finding, unless the AI would have to ask about them
  anyway (see below). "No findings" is a valid result.
- The AI points out if a change is too large. Criteria: the developer can try out the
  result in one go, and the title works without "and".

### Coding

- Coding starts in a new session that knows only the files. It first reports what is
  unclear or contradictory in the spec.
- The AI always asks about stored data, security and permissions, external interfaces,
  new dependencies, and domain rules that are not in the spec. It decides other
  details itself.
- It lists its own decisions that a user would notice. The fresh review session looks
  for decisions missing from the list.
- The review is normally one round: the fresh session delivers a list, the coding
  session works through it, and the developer decides disputes.
- The developer tries out the result, compares it with the spec, and reads only
  critical parts of the code.
- If a request contradicts the spec, the developer changes the spec first.

### Tickets

- A ticket is the starting point, not a step. It has a title and one to three
  sentences on why and what for, plus a few optional bullet points.
- The ticket says why, the spec says what applies afterwards, and the pull request says
  what has changed and what the AI has decided.
- The developer writes tickets. The AI creates one only on request, equally short.
- If a bug already contradicts the spec, coding starts immediately.

### `work/change.md`

- This single file replaces the four current files in `work/`. The AI creates and
  maintains it.
- Contents: ticket number and copied ticket text, notes, progress as a checklist,
  decisions of the AI, open questions and findings.
- During the change, the file counts, not the ticket.
- Before the merge, the AI deletes `work/` and moves the list of its decisions to the
  commit message. It creates the pull request, or gives the developer the text for it.
- The AI only needs the local repository. If it cannot push, the developer does.

### Size of the rules

All rules fit on one or two pages in `AGENTS.md`.
