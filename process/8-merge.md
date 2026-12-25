# Step 8: Merge

1. Check that the human's approval of the result is recorded in `work/status.md`.
2. If `main` has changed in the meantime, merge it into the branch and run all
   checks again.
   - If the changes do not affect each other, continue.
   - If both changed the same rule or behavior, the approval may no longer be
     valid, even if Git reports no conflict. Show this to the human and decide
     together whether to go back to step 2 or 5.
3. Delete `work/`, commit and push.
4. Create the pull request with a short summary and a link to the ticket. There is
   no pull request before this point, because findings are discussed in the dialog.
5. Tell the human when the pull request is ready.

**Done when** the human has merged. The AI never merges.
