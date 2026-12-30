# How we work

This file describes the whole process, for humans and for the AI. It applies to every
session.

**A human writes the spec, an AI writes the code.** The spec is a short, binding
description of the software. Whatever the developer wants to control is in the spec.
The AI decides everything else.

- **developer**: the human who develops this project together with the AI. Your tool may
  call them "the user".
- **AI**: you, the AI that works on this project.
- **user**: whoever uses the software being developed.

| File | Content | Written by |
| --- | --- | --- |
| `spec/` | the spec, starting with `spec/README.md` | developer |
| `ARCHITECTURE.md` | short overview of the code, once there is any; not binding | AI |
| `WORK.md` | everything about the current change; exists only in its branch | AI |
| `process/` | template for `WORK.md`, tips for writing specs and for new projects | AI (rule 8) |

Every session starts as a free dialog about the project, until a ticket or branch to work
on is named. In a free dialog, the AI changes nothing in the repository. If the developer
asks for a change without a ticket, the AI asks for one or offers to create it.

Every change has a ticket and its own branch. As soon as the session is about a change,
switch to its branch and read `WORK.md`. It shows what to do next. If there is no
`WORK.md` yet, begin with phase 1. If a commit that is not on `main` has deleted it, the
change is approved and only has to be merged.

## Phase 1: Specifying

1. The developer writes a short **ticket**: a title and one to three sentences on what
   should change and why. The AI creates the branch, named after the ticket number and a
   few keywords, e.g. `12-export-invoices`, and `WORK.md` from `process/work-template.md`.
   The branch name takes precedence over any default branch naming of the AI's tool. If
   the AI cannot read the ticket, the developer provides the number and the text, and the
   AI copies the text into `WORK.md`.
2. The developer changes the **spec** if needed. They decide whether that is necessary,
   what the spec contains and how detailed it is. They give any other instructions for
   the coding in the dialog, and the AI records them as notes in `WORK.md`. The notes also
   contain everything important from the ticket that is not in the spec.
3. The AI **reviews** the changes to the spec and the notes:
   - Are they understandable and free of contradictions, also with the rest of the spec
     and the existing code?
   - Do they achieve the goal of the ticket? Is there a simpler way?
   - Do they open up security risks?
   - Is the change small enough? The developer should be able to try it out in one go.

   The AI names problems and, where useful, two or three possible approaches with pros
   and cons. It does not supply text for the spec. Only on request does it make
   mechanical changes, such as spelling, translation or renaming. Missing details are
   not a problem, unless the AI would have to ask about them later (rule 3). The
   developer decides what to do about each hint.

**Phase 1 ends with the explicit approval of the spec and the notes by the developer. The
AI never starts coding before that.** The approval means "enough to start": the spec may
still grow during the coding.

## Phase 2: Coding

If there is nothing to code, continue with step 4. A new session gets nothing but the
branch and its task. The AI starts it, or asks the developer to do so.

1. A **new session** reads the spec, its changes, `WORK.md` and `ARCHITECTURE.md`. Before
   coding, it asks about anything unclear or contradictory.
2. It writes **code and tests** in the style of the existing code. The tests cover the
   essentials of the spec. It updates `ARCHITECTURE.md` and runs the checks until they
   all pass.
3. A **subagent reviews** the code. It gets nothing but the branch and its task, so that
   it is unbiased. It changes nothing, but reports its findings to the coding session,
   which records them in `WORK.md`. If your tool has no subagents, a new session does the
   review and writes its findings to `WORK.md` itself.
   - Does the code do everything the spec and the notes ask for, and is that tested? Has
     any other behavior changed?
   - Is it secure?
   - Is it simple and understandable, without duplicates?
   - Are decisions missing from the list in `WORK.md` (rule 2)?

   The coding session fixes the findings. If it disagrees with one, the developer
   decides. One round is normally enough.
4. The AI creates the **pull request** with a short summary and a reference to the
   ticket that, if possible, closes it on merge, e.g. "Closes #12". It explains how to
   try out the result.
5. The developer **tries out the result** and goes through the AI's decisions in
   `WORK.md`. Reading the code is optional. Corrections are discussed in the dialog and
   made in the same pull request. After larger ones, step 3 is repeated.

**Phase 2 ends with the explicit approval of the result by the developer.** Then the AI
deletes `WORK.md`, lists its decisions in the message of that commit, and changes nothing
else. The developer merges.

If `main` has changed in the meantime, the AI merges it into the branch before it deletes
`WORK.md`, and runs the checks again. If this affects the result, the developer has to
approve it again.

## Rules

1. **First the spec, then the code.** If the developer wants something that contradicts
   the spec, or something important is missing in it, the developer changes the spec
   first. This needs no new approval. When a change is merged, spec and code agree.
2. **Gaps in the spec are allowed.** The AI fills them itself. In `WORK.md`, it lists
   the decisions that a user would notice or that affect security. If a decision should
   last, the developer adds it to the spec.
3. **The AI asks only if**
   - the spec is unclear or contradictory,
   - a decision is expensive or hard to reverse,
   - existing behavior would change, although neither the spec nor the notes ask for it,
   - the spec says so, e.g. "Ask before changing the data model".
4. **Problems are solved where they are noticed.** Nobody has to go back to an earlier
   step. If the AI notices a problem that does not belong to the change, it tells the
   developer. It creates a ticket for it only on request, and a short one.
5. **What exists only in the chat is lost.** The AI keeps `WORK.md` up to date, and
   commits and pushes after every step, so that a new session can continue at any time.
6. **Git:** Every commit message contains the ticket number. The AI may commit and push
   to the branch of the change without asking, even if its tool prescribes another branch.
   If the tool technically blocks the branch of the change, the AI tells the developer and
   does not switch to another branch on its own. It never pushes to `main`, never
   force-pushes and never merges a pull request. If it cannot push or create the pull
   request, the developer does, and the AI provides the text.
7. **Language:** Everything in the repository and on GitHub is in English. The dialog can
   be in any language.
8. **Everything except the spec is code**, including `AGENTS.md` and `process/`. The AI
   changes these two only with the developer's approval.

## Checks

Command that runs all automated checks: none yet. If it changes, the AI
updates it here with the developer's approval.
