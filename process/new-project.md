# Using this process in a new project

1. Copy `AGENTS.md`, `CLAUDE.md`, `process/` and `spec/` into the repository.
2. Protect `main` so that only humans can merge into it.
3. Write the first ticket and start a session with the AI. The first change usually
   fills in `spec/README.md`.
4. Once there is code, add automated checks (build, tests, linter, formatter) that run
   with a single command, and enter it in `AGENTS.md`. Set up CI to run them for every
   pull request.
5. Recommended: let CI block the merge as long as `WORK.md` exists. This check stays red
   until the developer has approved the result.

If you merge with "squash", keep the message of the commit that deletes `WORK.md`,
because it lists the decisions of the AI.
