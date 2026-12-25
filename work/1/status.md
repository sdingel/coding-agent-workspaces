# Ticket 1: Project scaffold for spec-driven development

Ticket: https://github.com/sdingel/coding-agent-workspaces/issues/1

## Steps

- [ ] Agree on the form of the spec, one point at a time (decisions in `notes.md`)
- [ ] Create the scaffold: `AGENTS.md`, `CLAUDE.md`, `spec/`, `process/`, templates for `work/`

## Approvals

None yet.

## Open questions

To be settled one at a time before the scaffold is drafted:

1. When does a topic belong in the spec? Proposed rule of thumb, not agreed
   yet: if the human wants to decide it, if it is needed to understand the
   project, or if a wrong assumption would be expensive or hard to reverse.
2. May changes that do not affect the spec (refactorings, bug fixes) take a
   shorter path?
3. What do the AI reviews check, and what does the human always review?
4. Which files does `work/<ticket>/` really need?

Can wait until a project needs them: describing user interfaces, and creating
a spec for existing software.
