# Step 7: Review and test by the developer

The developer tries out the result and reads the parts of the code they consider
critical. They alone decide what to check.

1. Make sure that everything is committed and pushed, and explain how to try out
   the change.
2. Give hints where useful, such as "the core of the new algorithm is in file X".
3. Discuss the findings in the dialog and write them down:
   - If a finding affects the spec, save it in `work/spec-change-requests.md`.
   - Otherwise save it in `work/implementation-notes.md`.

**Done when** the developer has explicitly approved the result or listed their
findings. Record the approval in `work/status.md` with the hash of the approved
commit.

**Next:** without findings, step 8 in the same session. Otherwise go back:

- to step 2, with a new spec author, if there are spec change requests. If there are
  also implementation notes, they wait for step 5.
- to step 5, with the same implementer, if there are only implementation notes. Step 6
  then follows with the same code reviewer.
