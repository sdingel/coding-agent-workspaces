# Step 2: Update the spec

Develop the change together with the human in an open dialog. Start with goals and
ideas; details follow naturally towards the end. Contribute your own thoughts,
alternatives and concerns. Do not draft a finished proposal and then ask about
every detail. Draft a complete proposal only if the human asks for one.

**Read first:** the ticket, the affected spec files, `process/writing-specs.md`,
and as much code as needed to judge feasibility.

**When coming back from a later step,** also read `work/spec-change-requests.md`.
Work through the open entries and mark them as done. If
`work/implementation-notes.md` already exists, only add to it, and check whether
the existing notes still fit the changed spec.

## Results

- **Spec changes.** First check what the spec already says about the topic.
  Example: for "Button X should be red", does it say anything about button
  colors? If so, it probably has to change. If not, there is nothing to update.
  Suggest a new spec file if an important topic is missing.
- **`work/implementation-notes.md`** for everything else from the ticket and the
  dialog that matters for the implementation, e.g. "Button X is red". The
  implementation does not read the ticket again, so do not drop anything
  silently. If in doubt, suggest where it belongs.

At the end, summarize the spec changes and the notes. If the spec does not change,
say so and give the reason in one sentence.

**Done when** the human agrees that everything has been discussed. This is not yet
the approval of the spec.

**Next:** step 3, in a new session. If the spec is the same as on `main` or as last
approved by the human, steps 3 and 4 are done immediately, and step 5 follows in a
new session.
