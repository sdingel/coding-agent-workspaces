# Purpose of this document
This document describes the vision for the project and gives a direction. The content is not binding as the other parts of the spec. This file describes a state that is not yet reached, not even at the end of a ticket.

The intention is that the vision is realized in multiple tickets, and each ticket removes a little part of this file when this part is implemented. When the tool reaches a stable state, this file can probably be removed. During the implementation of the Tickets, plan described here might be changed.

# Description of the tool to develop
The tool makes it easy to create, manage (and delete) workspaces for AI-based development. The workspaces are isolated agains each other to a certain degree. Inside each workspace, a coding agent can operate freely (with some limitations). The tool shall support different agents, at least [Pi](https://pi.dev/) and Claude Code.

A workspace is connected to a Git repository (Github or a different git server).

A workspace is created from a template or image defined for a project/repository. This image contains the required development tools (like a JDK and Maven for a Java Projekt) and also Tools required by the AI (like ripgrep).

The tool can be controlled from the command line or through a web based interface. In spite of the web interface, it is intended for local use only (this might change in the future).

The tool restricts the access of the AI agent to anything outside the container. This means the file system access is limited to the checked out repository and other lokal work files. Access to the host file system is forbidden. Free access to the internet might be granted or not, depending on the configuration. It it possible to grant network access only for certain hosts (e.g. a Nexus server).

The tool should support environments with secret code and documentation. To handle this, it has the concept of *Zones*: A private Zone may have access to internal repositories (containing secret source code), internal documentation and internal systems or servers, but it is not allowed to access the internet. A public Zone has free internet access (e.g. for doing research), but is is not allowed to access private data or source code.

Each workspace belongs to a single zone. Interaction beetween zones is possiblte in a controlled way: If an agent running in a private zone needs an internet reasearch, it can give instructions to an agent in a public zone. The instructions are reviewed by a human developer. Then the public agent does the research and sents back the result to the private agent. The result is reviewed by a developer, too. This process is intended to be more efficient than controlling each internet access of a private agent or to control each access to private data of a public agent.

The tool should support the free definition of zones like "private" or "public".

The tool should also support the use of different AI agents for different zones. E.g. a private Zone may only allow a local AI model or a model provider with strong data protection rules. Because local AI often provides weaker tooling for workspace management (or no tooling at all), this tool is intended to fill the gap.
# Implementation hints
The tool itself shall be written in Rust. It should be fast and small and run on different systems, at least Windows and Linux.

The web Interface of is written in Typescript. A framework (like react) is still to be discussed. The interface between the frontend and the backend should be JSON-Webservices, ideally with a Rest-like structure.

The workspaces are Podman containers. On windows, WSL is used to run Linux, and the containers run inside WSL.
