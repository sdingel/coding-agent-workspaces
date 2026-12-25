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
3. **Prose by default, other forms welcome.** Formulas, tables or pseudocode
   are allowed and encouraged wherever they express something more simply than
   prose. There is no fixed rule about which parts are formal.
4. **Compact and abstract.** The spec explains the most important goals, ideas
   and requirements as compactly as possible. Where needed, it also sets
   important implementation decisions (e.g. programming language, database).
   It deliberately leaves gaps: the implementation determines the details, and
   the spec abstracts from them. A developer or the AI should understand the
   concept from the spec and find the details in the code. The whole spec
   should be much shorter than the code.
5. **Several files, one entry document, no subdirectories.** The spec is split
   into files directly in `spec/`. One document is the entry point.
   Subdirectories are not planned for now, since many would hold only one file.
6. **Each project decides what it specifies.** For example, the data model may
   be specified, left to the implementation, or not exist at all. A project
   starts with one or a few files and adds more when a need shows up. The
   process therefore only gives ideas and examples of what can be specified,
   not a list of what must be.
7. **Rule of thumb for what to specify:** "Specify what a developer needs to
   know to understand the project, and what the AI must not decide on its own.
   Leave everything else to the implementation." It is accompanied by a short
   list of ideas, e.g. data model or interfaces.

## Workflow

1. **Always the full workflow, no short path.** Every ticket is first checked
   against the spec. If the spec needs no change, that is the result of step 2,
   and the spec reviews (steps 3 and 4) are done immediately, because reviews
   look at changes and there are none.

   Example: for "Button X should be red", check whether the spec says anything
   about button colors. If so, it probably has to change. If not, there is
   nothing to update.
2. **Ground rules first, step details on demand.** The AI always reads a few
   ground rules, which include the sequence of steps. Once it knows which step
   is next, it reads the details for that step only.

## Proposals, not agreed yet

Reviews, to be discussed with steps 3, 4, 6 and 7:

- AI spec review (3): clear, consistent and as simple as possible? Fits the
  ticket and the project goals? Too detailed? Important decision missing?
  Missing details are not a finding.
- Human spec review (4): every change to the spec.
- AI code review (6): fulfills ticket and spec, essentials tested? Secure?
  Simple, no duplicates? Behavior changes nobody asked for? Is the list of
  sensitive spots in the pull request complete?
- Human review (7): try out the result; read the code in sensitive areas
  (security, changes to stored data, money; adjustable per project); spot
  checks elsewhere. The AI lists sensitive spots and anything it was unsure
  about in the pull request.
