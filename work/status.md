# Status

- **Ticket:** https://github.com/sdingel/coding-agent-workspaces/issues/1
- **Current step:** AI review of the scaffold draft, in a new session
- **Whose turn it is:** reviewer, to check the corrections
- **Next:** review by the human

This ticket defines the workflow, so it could not follow it from the start. The
change consists only of documents, so steps 3 and 6 are combined into one review.

## How this review works

- **Subject:** `AGENTS.md`, `CLAUDE.md`, `spec/` and `process/`. The scaffold must
  be neutral in content and as simple as possible.
- **Order:** First read these files on their own, as an AI or a human would who
  joins a new project, and write down the findings. Only then read
  `work/implementation-notes.md`, which holds the agreed decisions, and check
  whether the draft matches them. The concept in the ticket is outdated where the
  notes differ from it.
- **Questions:** the five questions in `process/3-spec-review-ai.md`. In addition,
  play through a few changes from step 1 to 8, including ways back. Does a session
  always know what to do next, using only the files?
- **Dialog:** in `work/code-review.md`, as described in
  `process/6-code-review-ai.md`. The reviewer does not change any other files.
- **Decisions:** `AGENTS.md` and `process/` change only with the human's approval.
  The implementer therefore fixes only clear errors such as contradictions with
  the notes, typos and broken references. The human decides on everything else.

## Approvals and reviews

| What | Commit |
| --- | --- |
| Draft reviewed by the AI | - |
| Draft approved by the human | - |

## Open questions

- `work/implementation-notes.md` is deleted after the review, before the merge.

Can wait until a project needs them: describing user interfaces, and creating
a spec for existing software.
