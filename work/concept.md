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
- The developer is free to decide what the spec contains and how detailed it is. The
  workflow does not prescribe topics such as the data model or interfaces.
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
- What the developer wants to control is in the spec. The AI decides everything else.
- The responsibilities stay separate, but not the time: "build it" means "enough to
  start", not "finished". It is normal that the spec grows during coding. For every
  affected part, the spec comes first, then the code. At the merge, both agree.
- There is no separate approval of the ticket or the spec.
- Problems are solved where they are noticed, without going back formally.

### Specifying

- On request, the AI may make mechanical changes to the spec: spelling, translation,
  renaming.
- Missing details are not a finding, unless the AI would have to ask about them
  during coding (see below). "No findings" is a valid result.
- The AI points out if a change is too large. Criteria: the developer can try out the
  result in one go, and the title works without "and".

### Coding

- Coding starts in a new session that knows only the files. It first reports what is
  unclear or contradictory in the spec.
- A gap in the spec means that the AI decides. It asks only if the spec is unclear or
  contradictory, if a decision is expensive or hard to reverse, or if existing behavior
  would change without a reason in the spec or the notes.
- A project can add its own rules to the spec, e.g. "Ask before changing the data
  model". There is no fixed list of topics.
- It lists its own decisions that a user would notice. The fresh review session looks
  for decisions missing from the list.
- The review is normally one round: the fresh session delivers a list, the coding
  session works through it, and the developer decides disputes.
- The review checks the code against everything the spec says, and always checks
  security.
- The developer tries out the result and goes through the list of the AI's decisions.
  Reading code is optional.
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
