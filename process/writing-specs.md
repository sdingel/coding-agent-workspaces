# Writing specs

Tips for the developer, who writes the spec.

## What belongs in the spec

> Specify what someone needs to know to understand the project, and what you want to
> control. Leave everything else to the AI.

You decide what that is. A new project starts with one or a few files and adds more
when a need shows up. For example, once data is stored permanently, it may be time to
specify the data model.

These are ideas, not requirements:

| Topic | Worth specifying when, for example |
| --- | --- |
| Domain terms | terms are ambiguous or need explaining |
| Features and rules | behavior matters to users |
| Data model | data is stored permanently |
| Interfaces | other systems depend on them |
| User interface | layout or interaction follows a specific idea |
| Security | there are users, permissions or sensitive data |
| Technical decisions | a choice should not change freely, e.g. language or database |
| Libraries | the developer wants to decide which ones are used |

If you want to have a say in something without specifying it, write that down as well,
e.g. "Ask before changing the data model".

If the spec lists libraries, it says whether the list is complete or names only
the important ones. A library that does not fit the list is a spec change.

Preferences on code style belong here only if the developer really wants to
prescribe something. Otherwise a formatter and the existing code set the style.

## How to write it

- **Compact and abstract.** Explain the most important goals, ideas and
  requirements. Leave gaps where details do not matter. The whole spec should be
  much shorter than the code.
- **Free text by default.** Use formulas, tables or pseudocode wherever they
  express something more simply. Examples and cases are welcome, but not
  required.
- **Give a short reason** for important or unusual decisions. Otherwise every
  later review will question them again.
- **Meaningful headings**, unique within a file. Code and tests refer to the spec
  by file and heading where that is useful. The spec does not refer to the code.
- **Several files, no subdirectories.** `spec/README.md` is the entry point and
  links to the others.
