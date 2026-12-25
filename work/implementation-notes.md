# Decisions

## Language

Everything visible on GitHub is in English: tickets, specs, branch names,
commit messages, code comments, class and method names, and so on. Only the
dialog with the AI can be in any language.

Reason: English is the common language if more developers join later, while
everyone can still talk to the AI in their own language.

## Form of the spec

1. **Requirements are free text.** A requirement may list cases, but does not
   have to. There is no fixed format such as Given/When/Then.
2. **No IDs.** Neither requirements nor cases get an ID. Every requirement has
   a meaningful heading that is unique within its file. Code and tests refer to
   the spec by file and heading where a reference is useful.

   Reason: keep the concept as simple as possible. IDs would mainly allow the
   build to report missing tests, but not whether a test checks the right
   thing. They can be added later if missing tests turn out to be a problem.

   Consequences for the concept:
   - `./check` does not match spec IDs, and CI does not point out changed tests
     with a spec ID.
   - The code review checks instead whether everything essential in the spec is
     tested, and whether tests changed without the spec requiring it.
3. **Prose by default, other forms welcome.** Formulas, tables or pseudocode
   are allowed and encouraged wherever they express something more simply than
   prose. There is no fixed rule about which parts are formal.
4. **Compact and abstract.** The spec explains the most important goals, ideas
   and requirements as compactly as possible. Where needed, it also sets
   important implementation decisions (e.g. programming language, database).
   It deliberately leaves gaps: the implementation determines the details, and
   the spec abstracts from them. A developer or the AI should understand the
   concept from the spec and find the details in the code. The whole spec
   should be much shorter than the code.
5. **Several files, one entry document, no subdirectories.** The spec is split
   into files directly in `spec/`. One document is the entry point.
   Subdirectories are not planned for now, since many would hold only one file.
6. **Each project decides what it specifies.** For example, the data model may
   be specified, left to the implementation, or not exist at all. A project
   starts with one or a few files and adds more when a need shows up. The
   process therefore only gives ideas and examples of what can be specified,
   not a list of what must be.
7. **Rule of thumb for what to specify:** "Specify what a developer needs to
   know to understand the project, and what the AI must not decide on its own.
   Leave everything else to the implementation." It is accompanied by this
   list of ideas, which goes into `process/`. Nothing in it is mandatory:

   | Topic | Worth specifying when, for example |
   | --- | --- |
   | Domain terms | terms are ambiguous or need explaining |
   | Features and rules | behavior matters to users |
   | Data model | data is stored permanently |
   | Interfaces | other systems depend on them |
   | User interface | layout or interaction follows a specific idea |
   | Security | there are users, permissions or sensitive data |
   | Technical decisions | a choice should not change freely |
   | Libraries | the human wants to decide which ones are used |

   If a project specifies its libraries, a new one is a spec change: the
   implementation goes back to step 2. The spec says whether the list is
   complete or names only the important ones.

## Workflow

1. **Always the full workflow, no short path.** Every ticket is first checked
   against the spec. If the spec needs no change, that is the result of step 2,
   and the spec reviews (steps 3 and 4) are done immediately, because reviews
   look at changes and there are none.

   Example: for "Button X should be red", check whether the spec says anything
   about button colors. If so, it probably has to change. If not, there is
   nothing to update.
2. **Ground rules first, step details on demand.** The AI always reads a few
   ground rules, which include the sequence of steps. Once it knows which step
   is next, it reads the details for that step only.

3. **One `work/` directory without subdirectories.** It exists only in the
   branch and always contains a `status.md`. If a branch covers several
   tickets, a leading ticket determines the branch name, and all tickets share
   the same `work/`.
4. **The ticket is input for step 2, not for the implementation.** Step 2
   turns it into spec changes and implementation notes. The notes hold what is
   too minor for the spec, e.g. "Button X is red". The implementation normally
   does not read the ticket again.

5. **A new session starts whenever the role changes.** Steps 1 and 2 share a
   session (author), and so do steps 3 and 4 (reviewer). Going back from step 3
   or 4 to step 2 is a change of role, too. Steps 5 to 8 are decided when we
   discuss them.

6. **No `guidelines/` directory and no style document.** The code is the AI's
   responsibility. Formatting is left to a formatter and linter, which each
   project chooses together with `./check`. Otherwise new code follows the
   existing code. If the human wants to prescribe something, it goes into the
   spec as a technical decision, following the rule of thumb.

7. **`work/spec-change-requests.md` contains only changes to make.** Each entry
   is marked as open or done, so that no change is made twice.

8. **The subject of the AI reviews (steps 3 and 6) is the diff.** The rest is
   context.
   - Spec review: the whole spec is read, because contradictions show up only in
     context and the spec is short.
   - Code review: the diff, the spec, and the related code, found with the help
     of `ARCHITECTURE.md`. Not the whole code.
   - Problems in unchanged parts are not findings of this review. The AI
     mentions them to the human, who can create a ticket for them.

## Ground rules for `AGENTS.md`

1. The human is responsible for the spec, the AI for the implementation. The
   AI must not assume that the human checks any particular part of the code.
2. The spec is binding. It changes only with the human's approval, and always
   before the code. `AGENTS.md` and `process/` also change only with the
   human's approval.
3. The spec leaves gaps on purpose. The AI decides such details itself and
   records them only in the code.
4. The AI makes only unimportant decisions on its own and asks about important
   ones. In particular, it asks first if a change is expensive or hard to
   reverse, or if it changes existing behavior that neither the spec nor the
   implementation notes ask to change.
5. Every change starts with a ticket and is made on its own branch, named
   after the ticket number and a few keywords. Every commit message contains
   the ticket number. The change reaches `main` only through a pull request
   that the human merges.
6. When a branch is merged, spec and code agree, and `work/` is deleted.
7. Everything on GitHub is in English. The dialog can be in any language.
8. What exists only in the chat is lost. `work/status.md` always states the
   current step. Every session reads it first and keeps it up to date.
9. Every step is a dialog between the human and the AI.
10. The Git diff against `main` shows what has changed in the branch. The human
    and the AI can and should check it at any time. In particular, it tells the
    implementation what is new in the spec. Compare with the point where the
    branch started (`git diff origin/main...HEAD`), so that later changes on
    `main` do not show up.

## Steps

### Step 1: Refine the ticket

1. Read the ticket and the entry document of the spec. If there is no ticket
   yet, create one.
2. Create the branch and `work/status.md`.
3. Clarify goal, reason and scope with the human, but no details yet. Details
   the human mentions anyway go into the ticket as input for step 2.
4. If the ticket is too large, suggest how to split it. Yardstick: the human
   can review the result in one go.
5. Update the ticket.

The step always ends with the human's explicit approval of the ticket, even if
the AI considers the ticket clear and small enough from the start.

### Step 2: Update the spec

The human and the AI develop the spec change together in an open dialog. The
AI does not draft a finished proposal and then ask the human about every
detail. The dialog starts with goals and ideas and becomes more detailed
naturally towards the end. The AI contributes its own thoughts, alternatives
and concerns. It drafts a complete proposal only if the human asks for one.

- As a basis, the AI reads the ticket, the affected spec files, and as much
  code as needed to judge feasibility.
- When coming back from a later step, the AI also reads
  `work/spec-change-requests.md` and works through the open entries. If
  `work/implementation-notes.md` already exists, the AI only adds to it and
  checks whether the existing notes still fit the changed spec.
- If a topic is missing in the spec according to the rule of thumb, the AI
  suggests a new file.
- The results go into the spec. All other information from the ticket and the
  dialog that matters for the implementation is saved in
  `work/implementation-notes.md`. Nothing is dropped silently. If in doubt,
  the AI suggests where it belongs.
- At the end, the AI summarizes the spec changes and the implementation notes.
  If the spec does not change, it says so and gives the reason in one sentence.

The step ends with the human's agreement that everything has been discussed.
This is not yet the approval of the spec (step 4).

### Step 3: Spec review by the AI

- The review always takes place in a new session that knows only the files, not
  the dialog. This gives a fresh view and shows whether the process works.
- It is fine if the review questions decisions whose reason is not written
  down. If this becomes too annoying in practice, we will reconsider it.
- Guiding questions, may be extended later:
  1. **Is it the right solution?** Does it achieve the goal of the ticket and
     fit the goals of the project? Is there a simpler way?
  2. **Is it understandable?** Is it clear from the files alone what is meant
     and why, and how to tell whether it is fulfilled?
  3. **Does it fit the rest?** Are there contradictions, duplicates or
     different terms for the same thing? Are there side effects on existing
     features or stored data?
  4. **Is everything in the right place?** Is everything from the ticket
     covered by the spec or the implementation notes? Is an important decision
     missing in the spec, or is it too detailed?
  5. **Is it secure?** Does it comply with the security requirements, and does
     it open up new risks?

  Missing details are not a finding. "No findings" is a valid result.
- One session reads the diff and the whole spec once, then goes through the
  questions one after the other, in the given order. It briefly records the
  result for each question, even if there are no findings, and reports all
  findings together at the end, with duplicates merged.
- The human is involved in every change, because the human is responsible for
  the spec. The AI does not loop through steps 2 and 3 on its own. (For the
  implementation, which is the AI's responsibility, this can be different.)
- The review session discusses all findings with the human. For each finding,
  the human says how to fix it or to leave it as is.
- If something is left as is, the spec is extended by a short explanation why.
  Otherwise every later review of this part would find it again. If the finding
  is simply wrong, nothing needs to be done, unless the misunderstanding shows
  that the spec is unclear.
- The changes to make, including such explanations, are saved in
  `work/spec-change-requests.md`.
- If there is anything to change, the workflow goes back to step 2 in a new
  session, with this file as input. `work/status.md` states that step 2 was
  entered from the review. Afterwards there is another review.
- If there is nothing to change, step 4 follows.
- The AI starts new sessions itself if the tool supports it. Otherwise it asks
  the human to do so.
- Whether the code review (step 6) works the same way is decided there.

### Step 4: Spec review by the human

- Before the step starts, everything is committed and pushed to the branch.
- The human reads the whole diff in a tool of their choice (GitHub, IDE). They
  also check that nothing else has changed, such as the implementation or
  parts of the spec that were meant to stay the same.
- This step is a dialog as well. Findings are discussed directly with the AI
  rather than written as comments on GitHub.
- The result is either the approval or a list of findings. The list is saved in
  `work/spec-change-requests.md` and goes back to step 2, as in step 3.
- The approval is recorded in `work/status.md` with the commit hash. If the
  spec changes after that, the human only has to review the difference.

### Step 5: Implement

- A new session starts. It reads the spec, the diff of the spec against `main`,
  and `work/implementation-notes.md`.
- The AI always starts by roughly outlining what it is going to do. The human
  can correct the plan, but does not have to ("OK, do it that way").
- The AI also asks about implementation details that are not important enough
  for the spec, but important enough for a question. Example: "I will use green
  for standard buttons, blue for special cases and red for cancel. OK?" The
  answers are saved in `work/implementation-notes.md`.
- The AI then writes code and tests and updates `ARCHITECTURE.md`.
- The AI tells the human if the spec does not work out. It also does so if the
  spec would work, but the implementation suggests a better one. Example: a
  library has its own set of rules that would be awkward to adapt to the spec,
  but may even be better than the rules in the spec.
- If the human agrees, or both have worked out a change together, the change is
  saved in `work/spec-change-requests.md` and the workflow goes back to step 2.
  The file can hold several changes. Code written so far stays committed, and
  `work/status.md` states how far the implementation is.
- `work/implementation-notes.md` is deleted at the end of this step. Before
  that, the AI checks that every note has been implemented. The code review
  then works without bias. If the code only made sense with the notes, later
  reviews for other tickets would stumble over it.
  - Decisions that could equally well go either way are simply implemented. The
    review does not question them.
  - Decisions that go against common expectations and are not in the spec are
    explained at least in a code comment that the reviewer can read. They do
    not have to go into the spec, because the spec is kept short on purpose.

### Step 6: Checks and code review by the AI

- Automated checks run first. Then the review starts in a new session. It does
  not read the implementation notes, which have been deleted by then.
- The code is the AI's responsibility, so the AI goes through the rounds of
  review and correction on its own.
- The review is a dialog between the implementer session and the reviewer
  session. Both stay the same across all rounds.
- The dialog takes place in `work/code-review.md`, so it works with any tool,
  survives the sessions, and the human can read along. The reviewer adds
  findings, the implementer fixes them or objects with a reason, and the
  reviewer checks the fix or responds to the objection.
- Only the reviewer closes a finding. If an objection is convincing but the
  reason is not visible in the code, it is added as a code comment.
- If they do not agree on a finding after two exchanges, the human decides.
- Guiding questions, answered one after the other as in step 3, may be extended
  later:
  1. **Does it do what the spec asks for?** Is everything that is new in the
     spec implemented and are the essentials tested? Has any other behavior
     changed that nobody would expect?
  2. **Is it secure?**
  3. **Is it simple?** Is there anything duplicate or unnecessary? Does it fit
     the style of the existing code?
  4. **Is it understandable without prior knowledge?** Are unusual decisions
     explained in comments? Does `ARCHITECTURE.md` still match?

  Decisions that could equally well go either way are not a finding.
- If the code review finds a problem in the spec itself, the human decides, and
  the workflow goes back to step 2 with `work/spec-change-requests.md`.

### Step 7: Review and test by the human

- The human tries out the result and reads the parts of the code they consider
  critical. They alone decide what to check. There is no fixed list.
- The AI can give hints, such as "the core of the new algorithm is in file X".
- The step is a dialog, like all others. The AI writes down the findings:
  - If a finding affects the spec, it goes into `work/spec-change-requests.md`,
    and the workflow goes back to step 2.
  - Otherwise it goes into `work/implementation-notes.md`, and the workflow
    goes back to step 5.
  - If there are both, the workflow goes back to step 2. The implementation
    notes stay in place until step 5 implements them.
- After a correction, step 6 reviews only what has changed since the last
  review. `work/status.md` states the commit that was reviewed. Then step 7
  follows again.
- If there are no findings, the human must explicitly approve the result
  before the workflow continues. The approval is recorded in `work/status.md`
  with the commit hash.

### Step 8: Merge

- The step starts after the human has approved the result in step 7.
- If `main` has changed in the meantime, the AI merges it into the branch and
  runs all checks again.
  - If the changes do not affect each other, the workflow continues.
  - If both changed the same rule or behavior, the approval may no longer be
    valid, even if Git reports no conflict. The AI shows this to the human, and
    both decide whether to go back to step 2 or 5.
- The AI deletes `work/` and creates the pull request with a short summary.
  There is no pull request before this point.
- The AI tells the human when the pull request is ready. Only the human merges.

## Hint for projects: CI

CI should run the full build with all tests on every push to a branch, not only
for pull requests, because the pull request is created only in step 8. The
scaffold mentions this as a hint; the setup itself depends on the language.

## Documentation and sessions

- Documentation: no separate documentation. The files in `process/` are written
  for humans and the AI alike and give a short reason where a rule is not
  obvious. `process/README.md` is the only addition: a one-page overview for
  humans, including how to use the scaffold in a new project. It is part of
  every project, together with `process/`.
- Sessions: steps 7 and 8 continue in the reviewer session of step 6.
