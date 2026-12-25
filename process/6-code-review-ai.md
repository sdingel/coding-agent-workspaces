# Step 6: Checks and code review by the AI

The AI is responsible for the code, so it goes through the rounds of review and
correction on its own. The human can read along at any time.

1. The implementer session runs all automated checks of the project and fixes
   errors until everything passes.
2. A new session reviews the code. Implementer and reviewer then discuss the
   findings. Both sessions stay the same across all rounds.
3. After corrections, the checks run again.

`work/status.md` always states whose turn it is. Commit and push before handing
over, and notify the other session if your tool supports it. For this, both sessions
record in `work/status.md` how they can be reached. Otherwise ask the human to pass
it on. The command for the checks is in `AGENTS.md`.

## Review

**Read first:** the diff against `main`, the spec, the related code, found with the
help of `ARCHITECTURE.md`, and `work/code-review.md`, if it exists. The subject of
the review is the diff; the rest is context. After a later correction, only what
has changed since the last review is reviewed. If you notice problems in unchanged
parts, mention them to the human.

Go through the questions one after the other, in this order. Record the result for
each one briefly in `work/code-review.md`, even if there are no findings.

1. **Does it do what the spec asks for?** Is everything that is new in the spec
   implemented and are the essentials tested? Has any other behavior changed that
   nobody would expect, or any existing test without a reason in the spec?
2. **Is it secure?**
3. **Is it simple?** Is there anything duplicate or unnecessary? Does it fit the
   style of the existing code?
4. **Is it understandable without prior knowledge?** Are unusual decisions
   explained in comments? Does `ARCHITECTURE.md` still match?

The implementation notes have been deleted on purpose, so that the review is
unbiased. Do not look them up in the Git history. A change without a reason in the
spec may come from them. If it looks unintended, ask the implementer instead of
assuming an error.

Decisions that could equally well go either way are not a finding. "No findings"
is a valid result.

## Dialog

The dialog takes place in `work/code-review.md`, see
`process/templates/code-review.md`.

- The reviewer adds findings with place, problem, severity and suggestion, but
  does not change the code.
- The implementer fixes a finding or objects with a reason.
- The reviewer checks the fix or responds to the objection. Only the reviewer
  closes a finding, and only if the fix or the reason is really convincing.
- If an objection is convincing but the reason is not visible in the code, the
  implementer adds it as a code comment.
- If they do not agree on a finding after two exchanges, the human decides.
- If there is a problem in the spec itself, the human decides. Agreed changes go
  into `work/spec-change-requests.md`, and the workflow goes back to step 2.

**Done when** all findings are closed and all checks pass. Record the reviewed
commit in `work/status.md`.

**Next:** step 7, in the reviewer session.
