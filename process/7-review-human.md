# Step 7: Review and test by the human

The human tries out the result and reads the parts of the code they consider
critical. They alone decide what to check.

1. Make sure that everything is committed and pushed, and explain how to try out
   the change.
2. Give hints where useful, such as "the core of the new algorithm is in file X".
3. Discuss the findings in the dialog and write them down:
   - If a finding affects the spec, save it in `work/spec-change-requests.md`.
   - Otherwise save it in `work/implementation-notes.md`.

**Done when** the human has explicitly approved the result or listed their
findings. Record the approval in `work/status.md` with the hash of the approved
commit.

**Next:** without findings, step 8 in the same session. Otherwise go back in a new
session: to step 2 if there are spec change requests, even if there are also
implementation notes, which then wait for step 5. To step 5 if there are only
implementation notes.
