# Step 8: Merge

1. Check that the developer's approval of the result is recorded in `work/status.md`.
   If there was nothing to implement, the approval of the spec is enough, and the spec
   reviewer does this step.
2. If `main` has changed in the meantime, merge it into the branch and run all
   checks again.
   - Continue if the changes do not affect each other, the merge needs no
     corrections, and all checks pass.
   - Otherwise the approval may no longer be valid. This also applies if both
     changed the same rule or behavior and Git reports no conflict. Show it to the
     developer and decide together whether to go back to step 2 or 5.
3. Delete `work/`, commit and push.
4. Create the pull request with a short summary and a link to the ticket. There is
   no pull request before this point, because findings are discussed in the dialog.
5. Tell the developer when the pull request is ready.

If a problem shows up after `work/` has been deleted, tell the developer. When going
back to an earlier step, restore `work/` from the Git history.

**Done when** the developer has merged. The AI never merges.
