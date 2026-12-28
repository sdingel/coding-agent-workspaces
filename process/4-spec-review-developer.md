# Step 4: Spec review by the developer

The developer sees the whole change in one piece for the first time and approves
exactly this state.

1. Make sure that everything is committed and pushed.
2. The developer reads the whole diff in a tool of their choice. They also check that
   nothing else has changed, such as the implementation or parts of the spec that
   were meant to stay the same. If they approved an earlier state in this branch,
   the diff since that commit is enough.
3. Answer questions and discuss findings directly in the dialog. Save findings in
   `work/spec-change-requests.md`.

**Done when** the developer has explicitly approved the spec or listed their findings.
Record the approval in `work/status.md` with the hash of the approved commit.

**Next:** with findings, back to step 2 with the spec author. Otherwise step 5, with
the implementer.
