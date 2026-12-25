# Decisions

## Language

Everything visible on GitHub is in English: tickets, specs, branch names,
commit messages, code comments, class and method names, and so on. Only the
dialog with the AI can be in any language.

Reason: English is the common language if more developers join later, while
everyone can still talk to the AI in their own language.

## Form of the spec

1. **Requirements are free text.** A requirement may list cases, but does not
   have to. There is no fixed format such as Given/When/Then.
2. **No IDs.** Neither requirements nor cases get an ID. Every requirement has
   a meaningful heading that is unique within its file. Code and tests refer to
   the spec by file and heading where a reference is useful.

   Reason: keep the concept as simple as possible. IDs would mainly allow the
   build to report missing tests, but not whether a test checks the right
   thing. They can be added later if missing tests turn out to be a problem.

   Consequences for the concept:
   - `./check` does not match spec IDs, and CI does not point out changed tests
     with a spec ID.
   - The code review checks instead whether everything essential in the spec is
     tested, and whether tests changed without the spec requiring it.
