# 11: Describe the goals and the vision

https://github.com/sdingel/coding-agent-workspaces/issues/11

## Progress

- [ ] Spec and notes approved by the developer
- [ ] Pull request created
- [ ] Result approved by the developer

There is nothing to code, so the steps for coding and code review do not apply.

## Notes

Agreed in the dialog:

- The developer writes the spec. The AI only reviews it.
- `spec/README.md` is binding: purpose, permanent non-goals, terms, and fundamental
  decisions that have already been made. The behavior of the minimal version follows in
  the next ticket.
- `spec/vision.md` is not binding: planned capabilities, their rough order, and likely
  but still open decisions. It has about one page and says at the top that nothing in it
  is implemented or built in advance.
- To decide where something belongs: if it would be a mistake for the code to contradict
  it today, it belongs in the README, otherwise in the vision.
- When a later ticket implements something from the vision, the developer moves it to the
  binding spec, so that nothing is described twice.

## Decided by the AI

## Questions and findings

Review of the first draft (0ee77e9). The developer decides about each point.

Important:

- [ ] Vision, zones: a private zone has no internet access, but may use an external model
      provider. The agent has to reach the provider, and some providers offer web search
      on their own servers, which no network rule for the container can block.
- [ ] Vision: it is open where credentials (Git, model provider) are kept and who pushes.
      If the agent can use them and reach e.g. github.com, it can also send secret code to
      other repositories there.
- [ ] README and vision: "isolated to a certain degree" does not say what the isolation
      protects against: mistakes of the agent, or also malicious code and manipulated
      agents?
- [ ] Vision: it is open how the user works with a workspace: how they talk to the agent,
      how they see and edit the code, and whether the repository is cloned into the
      container or mounted from the host.

README and vision:

- [ ] Are Rust, Podman and "local use only" decided? Then they belong in the README.
- [ ] The reason for the tool (local AI often lacks workspace management) is only in the
      vision, although it is part of the purpose.
- [ ] README: non-goals, terms and a link to `vision.md` are missing, and placeholders of
      the template are left.
- [ ] Vision: "human developer" means the person who uses the tool, so "user" (#3).
- [ ] Vision, introduction: it does not say that nothing is built in advance, or that
      implemented parts move to the binding spec. "not binding as the other parts" can be
      read the wrong way round.
- [ ] Vision: a rough order is missing. What does the minimal version need?

Minor:

- [ ] Vision: what is the difference between "template" and "image"? Would the existing
      Dev Container format (`devcontainer.json`) be enough?
- [ ] Vision: agents must not be able to reach the web interface, or they could approve
      their own requests to other zones.
- [ ] Vision: REST alone does not fit live output or a terminal in the web interface.
- [x] Spelling mistakes in both files. Corrected by the AI on request, without changing
      the content.
