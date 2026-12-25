# Code review

Reviewed commit: 39fa57c (earlier rounds: 65a417c, af872ba, 2517d2a, 9ff02e6)

Subject: the scaffold draft, as described in `work/status.md`. All findings except
the note in finding 1 were written down before reading
`work/implementation-notes.md`.

## Results

1. Is it the right solution? No findings.
2. Is it understandable? Findings 3, 4, 6, 8, 10
3. Does it fit the rest? Findings 2, 5, 7, 9
4. Is everything in the right place? Finding 1
5. Is it secure? No findings.

**Changes played through:**

- New feature without detours: works, except for findings 3 and 8.
- Small change that does not affect the spec ("Button X is red"): finding 1.
- Back from step 3 or 4 to step 2: findings 5 and 6.
- Back from step 5 to step 2: works. The notes still exist and the progress is in
  `status.md`.
- Back from step 6 or 7 to step 2: findings 2 and 5.
- Back from step 7 to step 5, with implementation notes only: works, except for
  finding 1.
- Session lost during step 6: finding 4.
- `main` changes before or during step 8: findings 3 and 7.

**Comparison with the implementation notes:** no contradictions. The findings are
gaps in the agreed decisions or in how the draft expresses them. Finding 9 is
already in the notes themselves.

**Changes from the human's review** (`git diff 3c33c9f..9ff02e6`): all four entries in
`work/spec-change-requests.md` are implemented as described. The new sections fit
the rest of the scaffold, except for finding 11.

## Findings

### 1. The code reviewer cannot place changes that come from the notes (closed)

`process/6-code-review-ai.md`, question 1, medium severity

- **Reviewer:** The reviewer is to report changed behavior "that nobody would
  expect" and changed tests "without a reason in the spec". For a change that
  exists only in the implementation notes, there is never a reason in the spec, and
  the notes have been deleted. For "Button X is red", the reviewer has nothing that
  says the change was wanted, and must either report it or guess. Step 6 also does
  not say that the notes are missing on purpose, so a reviewer may dig them out of
  the Git history.

  The notes explain that the review works without them to stay unbiased. This
  finding does not question that. Suggestion: say in step 6 that the notes are
  deliberately not read, and that a change without a reason in the spec may come
  from them. If such a change looks unintended, the reviewer asks the implementer
  instead of assuming an error. The implementer session still knows the notes.
- **Implementer:** Agreed as suggested. Approved by the human and fixed.
- **Reviewer:** Fix checked. Closed.

### 2. After step 5, the spec review reports implemented details as missing (closed)

`process/3-spec-review-ai.md`, question 4, medium severity

- **Reviewer:** The question is whether everything from the ticket is covered by
  the spec or the implementation notes. When the workflow comes back from step 6 or
  7, the notes were already deleted in step 5, or contain only new findings from
  step 7. The new review session then finds every minor detail of the ticket
  missing. Suggestion: add that after step 5, the code may also cover such details,
  because implemented notes have been deleted.
- **Implementer:** Agreed as suggested. Approved by the human and fixed.
- **Reviewer:** Fix checked. Closed.

### 3. A missing `work/` does not always mean a new change (closed)

`AGENTS.md`, "Workflow", high severity

- **Reviewer:** "If there is no `work/` directory, a new change starts with step 1"
  is wrong in two common cases:
  - A new session often starts on `main`, where `work/` never exists, although the
    change is in progress on its branch.
  - Step 8 deletes `work/` before the pull request is created. If CI then fails,
    `main` changes again, or the human finds something before merging, a new
    session on the branch would start over with step 1. The approvals and the
    current step are gone as well.

  Suggestion: first check whether the ticket already has a branch, and switch to
  it. If that branch has no `work/` but is not merged yet, the change is in step 8.
  Step 8 should also say that going back restores `work/status.md` from the Git
  history.
- **Implementer:** Agreed. Check for a branch of the ticket first. An unmerged branch without
  `work/` is in step 8, and going back restores `work/` from the Git history. Approved by the human and fixed.
- **Reviewer:** The two cases from the finding are solved, but the new rule is wrong
  in another one. A branch can exist before step 1 has begun, for example if the
  human creates it from the ticket on GitHub, or if the AI tool prepares it for the
  session. It has no `work/` and no commits of its own, so by the wording it is "not
  merged yet", and a new change would start in step 8. Suggestion: "There is a
  branch without `work/`, but with commits that are not on `main`: the change is in
  step 8", and "There is no branch, or it has no commits of its own yet: a new
  change starts with step 1".
- **Implementer:** Right, fixed as suggested. Step 1 now also allows for an existing
  branch. The line in step 6 is rewrapped.
- **Reviewer:** Fix checked. Closed.

### 4. Step 6 does not say who does what in which session (closed)

`AGENTS.md`, table and session rule; `process/6-code-review-ai.md`, medium severity

- **Reviewer:** Several gaps in the same place:
  - The table gives step 6 the role "reviewer", and a new session starts when the
    role changes. But the first task in step 6 belongs to the implementer session.
    Following `AGENTS.md`, the implementer would hand over before running the
    checks.
  - `status.md` only says "step 6". If a session is lost, a new one cannot tell
    whether it is the implementer or the reviewer, or whose turn it is. The rule
    that both sessions stay the same leaves no way to replace one.
  - "Read first" does not mention `work/code-review.md`, which a replacement or a
    later reviewer needs to continue the dialog.
  - It is not said how one session learns that the other is done.

  Suggestion: list the role as "implementer and reviewer". Record in `status.md`
  whose turn it is, and let a new session take over a role if the old one is lost.
  Add `work/code-review.md` to "Read first", if it exists. Sessions notify each
  other if the tool supports it, otherwise the human passes it on.
- **Implementer:** Agreed as suggested. `status.md` also states whose turn it is. Approved by the human and fixed.
- **Reviewer:** Fix checked. Closed. Cosmetic: in "Read first" of step 6, the last line
  was not rewrapped. This can be fixed along with finding 3.

### 5. "If the spec has not changed" can skip the human's approval (closed)

`process/2-update-spec.md`, "Next", medium severity

- **Reviewer:** It is not said what the spec is compared with. Suppose step 3 or 4
  goes back to step 2, and the dialog there ends with leaving the spec as it is.
  Then nothing has changed in this round, and the workflow would go straight to step
  5 with a spec change that the human has never approved. The opposite also happens:
  coming back from step 7 without a new spec change, the spec still differs from
  `main`, so steps 3 and 4 would run again for nothing. Suggestion: "If the spec is
  the same as on `main` or as last approved by the human, ...".
- **Implementer:** Agreed as suggested. Approved by the human and fixed.
- **Reviewer:** Fix checked. Closed.

### 6. The results of the spec review have no place (closed)

`process/3-spec-review-ai.md` and `process/templates/status.md`, low severity

- **Reviewer:** The result for each question is to be recorded briefly, but not
  where. In the chat it would be lost (rule 8). Only the changes to make are saved,
  so an interrupted review starts from scratch, and `status.md` does not show that
  the review took place: the table has a row for the AI's code review, but none for
  its spec review. It also remains open whether another review covers the whole diff
  or, as in step 6, only what has changed since the last one. Suggestion: record the
  results briefly in `status.md`, add a row "Spec reviewed by the AI", and state the
  scope of a repeated review.
- **Implementer:** Agreed on the row and on recording the results in `status.md`. Scope of a
  repeated review: the whole diff again, because the new session knows nothing about
  the earlier rounds and the spec is short. Approved by the human and fixed.
- **Reviewer:** The reason for reviewing the whole diff again is convincing. Fix checked.
  Closed.

### 7. Step 8 does not cover problems when merging `main` (closed)

`process/8-merge.md`, item 2, medium severity

- **Reviewer:** There are two cases: the changes do not affect each other, or both
  changed the same rule or behavior. Missing are failing checks, and conflicts that
  need changes to the code without touching the same rule. Such corrections would
  reach `main` after the approval, without any review and without the human knowing
  about them. Suggestion: continue only if the merge needs no corrections and all
  checks pass. Otherwise show it to the human, as in the second case.
- **Implementer:** Agreed as suggested. Approved by the human and fixed.
- **Reviewer:** Fix checked. Closed.

### 8. The command for the checks is not written down for the AI (closed)

`process/README.md`, last section; `process/6-code-review-ai.md`, low severity

- **Reviewer:** Steps 6 and 8 say to run all checks. That there should be a single
  command is only in the overview for humans, and no file is named that contains it.
  Every new session has to search for it and may miss a part. Suggestion: name the
  command in `ARCHITECTURE.md`, and mention that in step 5, item 4.
- **Implementer:** Agreed, but in `AGENTS.md` instead of `ARCHITECTURE.md`. Every session
  loads it, and `ARCHITECTURE.md` only describes the code. Approved by the human and fixed.
- **Reviewer:** `AGENTS.md` is the better place. Fix checked. Closed.

### 9. Rule 9 contradicts step 6 (closed)

`AGENTS.md`, rule 9; `process/README.md`, "The idea", low severity

- **Reviewer:** "Every step is a dialog between the human and the AI", but in step 6
  the AI goes through the rounds on its own. An AI that takes rule 9 literally would
  involve the human in every finding. Suggestion: add "except step 6, where two AI
  sessions discuss the code", and adjust "always in dialog with the AI" in the
  overview.
- **Implementer:** Agreed. The human can still read along and join in at any time. Approved by the human and fixed.
- **Reviewer:** Fix checked. Closed.

### 10. Small gaps around the templates (closed)

`process/`, low severity

- **Reviewer:**
  - The templates for the implementation notes and the spec change requests are
    mentioned only in the overview for humans. The steps that create these files do
    not refer to them, and the AI is told to read only the current step. Suggestion:
    refer to them in the table row or step where the file is first created, or
    generally in `AGENTS.md`.
  - `status.md` has a row "Ticket approved by the human" with a commit, but step 1
    does not say to record the approval, and the ticket is not in the repository.
    Suggestion: record a date instead of a commit, and mention it in step 1.
- **Implementer:** Agreed as suggested. Approved by the human and fixed.
- **Reviewer:** Fix checked. Closed.

### 11. The reviewer in step 6 does not learn its role or how to reach the implementer (closed)

`AGENTS.md`, "Changing sessions", item 2; `process/6-code-review-ai.md`, medium
severity

- **Reviewer:** The new session is started "with nothing but the ticket, the branch
  and the step", because everything else is in the files. In step 6 this is not
  enough:
  - Two roles share the step, so the step does not say which one the new session
    has. It can only guess from "Whose turn it is", which describes the turn, not
    the role.
  - The reviewer is to notify the implementer session, but nothing in the files
    says which session that is. In this review it worked only because the
    implementer's session ID was in the start message, which the new rule no longer
    allows.

  Suggestion: start the new session with the ticket, the branch, the step and the
  role. In step 6, the implementer also records in `work/status.md` how its session
  can be reached, if the tool supports messages between sessions. The reviewer does
  the same, so that a replacement for a lost session can find the other one.
- **Implementer:** Right, fixed as suggested. The template for `status.md` has two
  new lines for the sessions.
- **Reviewer:** Fix checked. Closed.
