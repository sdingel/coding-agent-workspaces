# How we work

This is an overview for humans. The rules for the AI are in
[`AGENTS.md`](../AGENTS.md) and in the files for the individual steps.

## The idea

You, the developer, are responsible for the **spec**, the AI for the
**implementation**. The spec is short. It explains the goals, ideas and decisions that
matter, and leaves the details to the code. Reading it should be enough to understand
the concept; the details are in the code.

Every change goes through the same steps, in dialog with the AI:

| Step | What happens | Ends with |
| --- | --- | --- |
| [1. Refine the ticket](1-refine-ticket.md) | clarify goal, reason and scope | your approval of the ticket |
| [2. Update the spec](2-update-spec.md) | develop the change together | your agreement that everything has been discussed |
| [3. Spec review by the AI](3-spec-review-ai.md) | a fresh session questions the spec | your decision on every finding |
| [4. Spec review by the developer](4-spec-review-developer.md) | you read the whole diff | your approval of the spec |
| [5. Implement](5-implement.md) | the AI outlines its plan, then writes code and tests | everything implemented |
| [6. Checks and code review by the AI](6-code-review-ai.md) | implementer and code reviewer discuss the code | no open findings |
| [7. Review and test by the developer](7-review-developer.md) | you try it out and check what you consider critical | your approval of the result |
| [8. Merge](8-merge.md) | the AI prepares the pull request | your merge |

Whenever something turns out to be wrong, the workflow goes back: to step 2 if it
affects the spec, otherwise to step 5. Steps without anything to do are done
immediately. If a change does not affect the spec, for example, there is nothing
to review in steps 3 and 4.

The AI works in four roles, each in its own session: spec author (steps 1 and 2),
spec reviewer (3 and 4), implementer (5 and 6) and code reviewer (6 to 8). A new
session knows only the files, which gives it a fresh view. It stays open for
corrections until you have approved its result. The AI tells you where to continue the
dialog.

## Where things are

| Path | Content |
| --- | --- |
| `spec/` | the binding description of the software, starting with `spec/README.md` |
| `process/` | this workflow, and [how to write specs](writing-specs.md) |
| `work/` | the state of the current change; exists only in the branch |
| `ARCHITECTURE.md` | a short overview of the code, maintained by the AI |

`work/` allows every session to continue with nothing but the files in the
repository. It can contain:

| File | Content |
| --- | --- |
| `status.md` | current step, sessions, approvals, open questions |
| `implementation-notes.md` | input for step 5 that is too minor for the spec |
| `spec-change-requests.md` | input for step 2 when coming back from a later step |
| `code-review.md` | the dialog between implementer and code reviewer in step 6 |

Templates with example entries are in [`templates/`](templates).

## Using this in a new project

1. Copy `AGENTS.md`, `CLAUDE.md`, `process/` and `spec/` into the repository.
2. Protect `main` so that only humans can merge into it.
3. Create the first ticket and start a session with the AI. The first change
   usually fills in `spec/README.md`.
4. Once there is code, add automated checks (build, tests, linter, formatter)
   that run with a single command, and enter it in `AGENTS.md`. Set up CI to run
   the full build with all tests on every push to a branch, because the pull
   request is created only in step 8.
