# Step 3: Spec review by the AI

Review the spec change with fresh eyes. This session knows only the files, not the
dialog that led to them. If something is unclear to you, it is unclear in the spec. Do
not ask the spec author, who could explain away what is unclear in the text.

**Read first:** the ticket, the diff of the spec against `main`, the whole spec,
`process/writing-specs.md` and `work/implementation-notes.md`. The subject of the
review is the diff; the rest is context. If you notice problems in unchanged
parts, mention them to the developer, who can create a ticket for them.

**When coming back after corrections,** review only what has changed since the last
review, and compare it with the entries in `work/spec-change-requests.md`. Check that
the text is understandable on its own, without what you know from the dialog about the
findings.

The same spec reviewer continues, although it is no longer completely unbiased,
because a new one would reopen everything each time. After larger changes, the
developer can ask for a new one, which then reviews the whole diff.

## Questions

Go through the questions one after the other, in this order. Record the result
for each one briefly in `work/status.md`, even if there are no findings.

1. **Is it the right solution?** Does it achieve the goal of the ticket and fit
   the goals of the project? Is there a simpler way?
2. **Is it understandable?** Is it clear from the files alone what is meant and
   why, and how to tell whether it is fulfilled?
3. **Does it fit the rest?** Are there contradictions, duplicates or different
   terms for the same thing? Are there side effects on existing features or
   stored data?
4. **Is everything in the right place?** Is everything from the ticket covered by
   the spec or the implementation notes? If step 5 has already been completed
   once, details may also be covered by the code, because implemented notes are
   deleted. Is an important decision missing in the spec, or is it too detailed?
5. **Is it secure?** Does it comply with the security requirements, and does it
   open up new risks?

Missing details are not a finding. "No findings" is a valid result.

## Findings

Report all findings together, with duplicates merged. For each one, name the
place, the problem, its severity and a suggestion. Then discuss them with the
developer, who decides about every one, because the developer is responsible for the
spec:

- **Fix it:** the developer says how.
- **Leave it as is:** the spec gets a short explanation why. Otherwise every later
  review would find it again.
- **The finding is wrong:** nothing to do, unless the misunderstanding shows that
  the spec is unclear.

Save all changes to make, including the explanations, in
`work/spec-change-requests.md`. Do not change the spec in this step.

**Done when** the developer has decided about every finding. Record the reviewed commit
in `work/status.md`.

**Next:** if there is anything to change, back to step 2 with the spec author, followed
by another review. Otherwise step 4, in the same session.
