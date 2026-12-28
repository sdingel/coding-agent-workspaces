# Step 5: Implement

**Read first:** the spec, its diff against `main`, `work/implementation-notes.md`
and `ARCHITECTURE.md`, if they exist. The ticket is not needed.

1. **Outline roughly what you are going to do.** The developer can correct the plan,
   but does not have to.
2. **Ask about details** that are too minor for the spec, but important enough for
   a question. Example: "I will use green for standard buttons, blue for special
   cases and red for cancel. OK?" Save the answers in
   `work/implementation-notes.md`.
3. **Write code and tests.** Cover the essentials of the spec with tests. Follow
   the style of the existing code.
4. **Update `ARCHITECTURE.md`**, or create it with the first code. It explains on
   one or two pages what is implemented where. It only describes and is not
   binding. If the command for the automated checks changes, update it in
   `AGENTS.md` with the developer's approval.
5. **Clean up the notes.** Check that every implementation note has been
   implemented, then delete `work/implementation-notes.md`. The code must be
   understandable without it: explain decisions that go against common
   expectations in a code comment, unless the spec already does.

## If the spec does not work out

Tell the developer if the spec cannot be implemented as written. Do the same if it
would work, but the implementation suggests a better one. Example: a library has
its own set of rules that would be awkward to adapt to the spec, but may even be
better.

If you agree on a change, save it in `work/spec-change-requests.md` and go back to
step 2 in a new session. Code written so far stays committed. Record in
`work/status.md` how far the implementation is.

**Done when** the spec and all notes are implemented and the notes are deleted.

**Next:** step 6. This session stays open until the developer has approved the result
in step 7.
