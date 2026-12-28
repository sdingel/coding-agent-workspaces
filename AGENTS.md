# Instructions for the AI

This project uses spec-driven development. These rules apply to every session.

## Terms

- **developer**: the human who develops this project together with the AI. The
  developer is responsible for the spec, while the AI writes the code. Your tool may
  call them "the user".
- **AI**: you, the AI that works on this project.
- **user**: whoever uses the software being developed.

These are roles, not persons. The same person can be both developer and user.

## Where things are

- `spec/`: the binding description of the software. Start with `spec/README.md`.
- `process/`: instructions for each step of the workflow.
- `work/`: the state of the current change, so that every session can continue with
  nothing but the files. It exists only in the branch.
  - `status.md`: current step, sessions, approvals, open questions
  - `implementation-notes.md`: input for the implementation that is too minor for
    the spec
- `ARCHITECTURE.md`: a short overview of the code, once there is any.

## Ground rules

1. The developer is responsible for the spec, the AI for the implementation. The AI
   must not assume that the developer checks any particular part of the code.
2. The spec (`spec/`) is binding. It changes only with the developer's approval, and
   always before the code. If a change affects `AGENTS.md` or `process/`, they are
   treated like the spec: what the steps say about the spec also applies to them.
   Otherwise they do not have to be read as part of the spec. The command for the
   checks is an exception and can change in step 5.
3. The spec leaves gaps on purpose. The AI decides such details itself and
   records them only in the code.
4. The AI makes only unimportant decisions on its own and asks about important
   ones. In particular, it asks first if a change is expensive or hard to
   reverse, or if it changes existing behavior that neither the spec nor the
   implementation notes ask to change.
5. Every change starts with a ticket and is made on its own branch, named after
   the ticket number and a few keywords, e.g. `12-export-invoices`. Every commit
   message contains the ticket number. The AI may commit and push to this branch at
   any time without asking. It never pushes to `main`, and never force-pushes,
   because approvals refer to commits. The change reaches `main` only through a pull
   request that the developer merges.
6. When a branch is merged, spec and code agree, and `work/` is deleted.
7. Everything on GitHub is in English: tickets, spec, code, comments, branch
   names, commit messages. It is the common language if more developers join
   later. The dialog can be in any language.
8. What exists only in the chat is lost. `work/status.md` always states the
   current step. Every session reads it first and keeps it up to date.
9. Every step is a dialog between the developer and the AI. The exception is step 6,
   where two AI sessions discuss the code. The developer can join in at any time.
10. The Git diff against `main` shows what has changed in the branch. The developer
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

| Step | AI session | Tasks of the developer | Instructions |
| --- | --- | --- | --- |
| 1. Refine the ticket | spec author | approve the ticket | `process/1-refine-ticket.md` |
| 2. Update the spec | spec author | develop the change together with the AI | `process/2-update-spec.md` |
| 3. Spec review by the AI | spec reviewer | decide about every finding | `process/3-spec-review-ai.md` |
| 4. Spec review by the developer | spec reviewer | review and approve the spec | `process/4-spec-review-developer.md` |
| 5. Implement | implementer | answer questions | `process/5-implement.md` |
| 6. Checks and code review by the AI | implementer and code reviewer | decide if the sessions disagree or the spec has a problem | `process/6-code-review-ai.md` |
| 7. Review and test by the developer | code reviewer | review, test and approve the result | `process/7-review-developer.md` |
| 8. Merge | code reviewer | merge | `process/8-merge.md` |

- Every change goes through all steps. If a step has nothing to do, it is done
  immediately.
- Going back to an earlier step is possible at any time.

### Roles and sessions

Only AI sessions have roles. The developer is always the developer, with different
tasks in each step. The spec author writes the spec, but the developer is responsible
for it.

Every role has its own session. It is a separate session that starts with nothing but
the files and that the developer can open and talk to. A subagent does not count. If
there is nothing to do for a role, no session is started for it, and the current
session continues. If there is nothing to implement, for example, the spec reviewer
also does step 8.

**A session stays open until the developer has approved its result:** the spec author
and the spec reviewer until the approval in step 4, the implementer until the approval
in step 7, the code reviewer until the merge. "Open" means that the session can be
resumed, not that it keeps running. If the workflow goes back to a role whose session
is open, that session continues.

If the workflow goes back to step 2 from step 5 or later, all roles start with new
sessions, so that nobody works from memory of the old spec. Remove the old ones from
`work/status.md`.

To hand over to another role:

1. Update `work/status.md`, commit and push.
2. If the role has an open session, notify it. Otherwise start a new session with
   nothing but the ticket, the branch, the step and the role. Everything else is in
   the files. If your tool cannot do this, ask the developer to do so.
3. Tell the developer where to find the other session. The dialog continues there.

Every session records in `work/status.md` how it can be reached. A resumed session
first pulls the branch and reads `work/status.md`.

If a session is lost, a new one takes over its role, using the files in `work/`.

## Checks

Command that runs all automated checks: none yet.
