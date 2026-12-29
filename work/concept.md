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
- The developer decides whether a change needs a change to the spec.
- Specifying ends with the explicit approval by the developer. The AI does not start
  coding before that.
- The description of the process stays short, about as long as a one-page summary.
- The list of the AI's decisions is in `WORK.md` until the approval, and afterwards in
  the message of the commit that deletes the file. The pull request does not repeat it.
- A subagent reviews the code instead of a separate session, so that the developer has
  only one contact. Without subagents, a new session does it.
- Everything except the spec is code, including `AGENTS.md` and `process/`.
- Everything important from the ticket that is not in the spec goes into the notes.
- Tickets stay, as an explicit history. They are short. Commit messages contain the
  ticket number.
- The state of the change stays in a file, because the AI cannot always access tickets.
  The developer can then give it the number and the text of the ticket, and the workflow
  still works. It is a single file in the root directory, without a `work/` directory.
- Coding also ends with the explicit approval by the developer. After that, the AI
  deletes the file.

## Proposed by the AI, no objection so far

Confirm these with the developer when drafting the texts.

### Two processes

| | Specifying | Coding |
| --- | --- | --- |
| Writes | developer | AI |
| Reviews | AI, in dialog | automated checks, a subagent, then the developer |
| Ends with | explicit approval by the developer | explicit approval by the developer, then merge |

- Whoever writes does not review, and whoever reviews does not change anything.
- Hints from the AI are suggestions, those from the developer are binding.
- What the developer wants to control is in the spec. The AI decides everything else.
- The responsibilities stay separate, but not the time: the approval means "enough
  to start", not "finished". It is normal that the spec grows during coding. For every
  affected part, the spec comes first, then the code. At the merge, both agree.
- The ticket needs no approval. Later changes to the spec need no new approval, because
  the developer makes them.
- Problems are solved where they are noticed, without going back formally.

### Specifying

- Specifying is never skipped, but can be very short. The developer changes the spec if
  needed, and names further instructions for the coding in the dialog. The AI records
  them in `WORK.md`. The approval covers both.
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
- It lists its own decisions that a user would notice. The subagent looks
  for decisions missing from the list.
- The review is normally one round: the subagent delivers a list, the coding
  session works through it, and the developer decides disputes.
- The review checks the code against everything in the spec and the notes, and always
  checks security.
- The developer tries out the result and goes through the list of the AI's decisions.
  Reading code is optional.
- If a request contradicts the spec, the developer changes the spec first.

### Tickets

- A ticket is the starting point, not a step. It has a title and one to three
  sentences on why and what for, plus a few optional bullet points.
- The ticket says why, the spec says what applies afterwards, and the pull request says
  what has changed.
- The developer writes tickets. The AI creates one only on request, equally short.
- If a bug already contradicts the spec, the spec does not change, and the developer can
  approve the start of the coding immediately.

### `WORK.md`

- The name is a suggestion, in line with `AGENTS.md` and `ARCHITECTURE.md`. "Progress"
  would be too narrow for the contents.
- This single file replaces the directory `work/` and its four files. The AI creates and
  maintains it. It exists only in the branch.
- Contents: ticket number and link (the text only if the AI cannot read the ticket), notes, progress as a checklist,
  decisions of the AI, open questions and findings.
- During the change, the file counts, not the ticket.

### Pull request and end of the coding

1. When the checks pass and the findings of the AI review are done, the AI creates the
   pull request. The developer can then see the diff, and CI can build a product to try
   out.
2. The developer tries out the result. Findings are discussed in the dialog, and the AI
   corrects them in the same pull request. After larger corrections, a subagent
   reviews again.
3. The developer explicitly approves the result.
4. The AI deletes `WORK.md` and moves the list of its decisions to the commit message.
   Nothing else changes after the approval. If `main` has changed in a way that affects
   the result, the developer checks it again.
5. The developer merges.

- The list of the AI's decisions is not binding. If a decision should last, the developer
  adds it to the spec before the approval. With a squash merge, the text of the commit
  message has to be kept.
- Recommended for each project: CI prevents the merge as long as `WORK.md` exists.
- The AI only needs the local repository. If it cannot push or create the pull request,
  the developer does, and the AI provides the text.

### Size of the rules

`AGENTS.md` contains the whole process on one or two pages, for humans and the AI.
`process/` only keeps `writing-specs.md` and a template for `WORK.md`. The files for
the eight steps and `process/README.md` are deleted; its section on using the scaffold
in a new project moves elsewhere.
