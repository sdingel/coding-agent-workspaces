# Purpose of this document
This document describes the vision for the project and gives a direction. The content is not binding as the other parts of the spec. This file describes a state that is not yet reached, not even at the end of a ticket.

The intention is that the vision is realized in multiple tickets, and each ticket removes a little part of this file when this part is implemented. When the tool reaches a stable state, this file can probably be removed. During the implementation of the tickets, the plan described here might be changed.

# Description of the tool to develop
The tool makes it easy to create, manage (and delete) workspaces for AI-based development. The workspaces are isolated from each other to a certain degree. Inside each workspace, a coding agent can operate freely (with some limitations). The tool shall support different agents, at least [Pi](https://pi.dev/) and Claude Code.

The isolation between the workspaces is container-based und does not implement a complete separation. It provides protection against accidental change of another workspace by an agent, but does not securely guard against infected agents or other malware. Thefore, the developer and/or the owner of the protected data or code must decide whether the level of protection is sufficient. (At least it is better than letting all agents on the local file systen directly.)

A workspace is connected to a Git repository (GitHub or a different git server).

A workspace is created from a template or image defined for a project/repository. This image contains the required development tools (like a JDK and Maven for a Java project) and also tools required by the AI (like ripgrep).

The tool can be controlled from the command line or through a web-based interface. In spite of the web interface, it is intended for local use only (this might change in the future).

The tool restricts the access of the AI agent to anything outside the container. This means the file system access is limited to the checked-out repository and other local work files. Access to the host file system is forbidden. Free access to the internet might be granted or not, depending on the configuration. It is possible to grant network access only for certain hosts (e.g. a Nexus server).

The tool should support environments with secret code and documentation. To handle this, it has the concept of *zones*: A private zone may have access to internal repositories (containing secret source code), internal documentation and internal systems or servers, but it is not allowed to access the internet. A public zone has free internet access (e.g. for doing research), but it is not allowed to access private data or source code.

Each workspace belongs to a single zone. Interaction between zones is possible in a controlled way: If an agent running in a private zone needs internet research, it can give instructions to an agent in a public zone. The instructions are reviewed by a human developer. Then the public agent does the research and sends back the result to the private agent. The result is reviewed by a developer, too. This process is intended to be more efficient than controlling each internet access of a private agent or controlling each access to private data of a public agent.

The tool should support the free definition of zones like "private" or "public".

The tool should also support the use of different AI agents for different zones. E.g. a private zone may only allow a local AI model or a model provider with strong data protection rules. Because local AI often provides weaker tooling for workspace management (or no tooling at all), this tool is intended to fill the gap.

# Implementation hints
The tool itself shall be written in Rust. It should be fast and small and run on different systems, at least Windows and Linux.

The web interface is written in TypeScript. A framework (like React) is still to be discussed. The interface between the frontend and the backend should be JSON web services, ideally with a REST-like structure.

The workspaces are Podman containers. On Windows, WSL is used to run Linux, and the containers run inside WSL.
