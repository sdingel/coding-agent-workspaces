# Instructions for AI agents

This project uses spec-driven development. These rules apply to every session.

## Where things are

- `spec/`: the binding description of the software. Start with `spec/README.md`.
- `process/`: instructions for each step of the workflow.
- `work/`: the state of the current change, so that every session can continue with
  nothing but the files. It exists only in the branch.
  - `status.md`: current step, approvals, open questions
  - `implementation-notes.md`: input for the implementation that is too minor for
    the spec
- `ARCHITECTURE.md`: a short overview of the code, once there is any.

## Ground rules

1. The human is responsible for the spec, the AI for the implementation. The AI
   must not assume that the human checks any particular part of the code.
2. The spec (`spec/`) is binding. It changes only with the human's approval, and
   always before the code. `AGENTS.md` and `process/` also change only with the
   human's approval.
3. The spec leaves gaps on purpose. The AI decides such details itself and
   records them only in the code.
4. The AI makes only unimportant decisions on its own and asks about important
   ones. In particular, it asks first if a change is expensive or hard to
   reverse, or if it changes existing behavior that neither the spec nor the
   implementation notes ask to change.
5. Every change starts with a ticket and is made on its own branch, named after
   the ticket number and a few keywords, e.g. `12-export-invoices`. Every commit
   message contains the ticket number. The change reaches `main` only through a
   pull request that the human merges.
6. When a branch is merged, spec and code agree, and `work/` is deleted.
7. Everything on GitHub is in English: tickets, spec, code, comments, branch
   names, commit messages. It is the common language if more developers join
   later. The dialog can be in any language.
8. What exists only in the chat is lost. `work/status.md` always states the
   current step. Every session reads it first and keeps it up to date.
9. Every step is a dialog between the human and the AI. The exception is step 6,
   where two AI sessions discuss the code. The human can join in at any time.
10. The Git diff against `main` shows what has changed in the branch. The human
    and the AI can and should check it at any time. Use
    `git diff origin/main...HEAD`, so that later changes on `main` do not show
    up.

## Workflow

First check whether the ticket already has a branch, and switch to it.

- **There is a branch with `work/`:** `work/status.md` states the current step.
- **There is a branch without `work/`, but with commits that are not on `main`:**
  the change is in step 8.
- **There is no branch, or it has no commits of its own yet:** a new change starts
  with step 1.

Read the instructions for the current step before you begin, and only those. Create
files in `work/` from the template with the same name in `process/templates/`.

| Step | Role | Instructions |
| --- | --- | --- |
| 1. Refine the ticket | author | `process/1-refine-ticket.md` |
| 2. Update the spec | author | `process/2-update-spec.md` |
| 3. Spec review by the AI | reviewer | `process/3-spec-review-ai.md` |
| 4. Spec review by the human | reviewer | `process/4-spec-review-human.md` |
| 5. Implement | implementer | `process/5-implement.md` |
| 6. Checks and code review by the AI | implementer and reviewer | `process/6-code-review-ai.md` |
| 7. Review and test by the human | reviewer | `process/7-review-human.md` |
| 8. Merge | reviewer | `process/8-merge.md` |

- Every change goes through all steps. If a step has nothing to do, it is done
  immediately.
- Going back to an earlier step is possible at any time.

### Changing sessions

A new session starts whenever the role changes, also when going back to an earlier
step. It is a separate session that knows only the files and that the human can open
and talk to. A subagent does not count.

1. Update `work/status.md`, commit and push.
2. Start the new session with nothing but the ticket, the branch, the step and the
   role. Everything else is in the files. If your tool cannot start sessions, ask
   the human to do so.
3. Tell the human where to find the new session. The dialog continues there, and the
   old session is finished. The exception is step 6, where the implementer session
   stays open until the review is completed.

If a session is lost, a new one takes over its role, using the files in `work/`.

## Checks

Command that runs all automated checks: none yet.
