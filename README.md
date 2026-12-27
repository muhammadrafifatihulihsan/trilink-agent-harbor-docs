# TriLink Agent Harbor

> **Source code is private.** This repository provides a concise public overview. For a demo or technical walkthrough, reach out on [LinkedIn](https://www.linkedin.com/in/muhammad-rafi-fatihul-ihsan-mrfi/) or email `rafifatihulihsanm@gmail.com`.

Local coordination runtime and MCP server for shared tasks, versioned context, and inter-agent messaging across coding agent CLIs and desktop apps.

## Key Outcomes
- Atomic task claiming with lease semantics and conflicting `owned_paths` rejection backed by SQLite WAL.
- Authenticated loopback RPC runtime separating managed CLI sessions from desktop connector inboxes.
- Live terminal dashboard for status and MCP tool events without exposing prompt contents or credentials.

## Stack
<img src="https://skillicons.dev/icons?i=python,sqlite,bash,githubactions&theme=dark" alt="Tech Stack" />

Python 3.10+ · MCP · SQLite WAL · Windows UI Automation · GitHub Actions
