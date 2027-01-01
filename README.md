# GridFlow

A visual workspace where you control what the AI knows.

> **Status:** planning. Development started on 1 January 2027. Nothing is ready to use yet.

## The problem

Notes live in one app, tasks in another, and AI chats in several more. Each new chat starts from zero, so you paste the same background in again. It is also hard to see what a chat does and does not know.

## The idea

Notes, tasks and AI chats are blocks on one grid. Draw a line from a block to a chat, and that block becomes part of the chat's context. Remove the line, and the chat stops using it.

```mermaid
flowchart LR
    A[Note: project brief] --> C[AI chat]
    B[Tasks: this week] --> C
    D[Note: private journal]
```

In this example the chat can use the brief and the tasks. It cannot see the journal, because nothing connects them.

## Version 1

- [ ] Sign in with Google or GitHub
- [ ] Grid with blocks you can drag and resize
- [ ] Note blocks
- [ ] Task blocks
- [ ] AI chat blocks with streaming replies
- [ ] Connections that set a chat's context
- [ ] Bring your own API key, encrypted at rest
- [ ] Public demo that needs no API key

### Later

- Import of exported AI chat history
- Search across notes and chats
- Side-by-side model comparison
- Japanese interface

### Not planned for version 1

Native mobile apps, team workspaces and real-time collaboration.

## Planned stack

| Layer | Choice | Reason |
| --- | --- | --- |
| Frontend | React, TypeScript | Suits a highly interactive grid, with typed block data |
| Backend | Python, FastAPI | Supports streaming and has strong AI libraries |
| Database | PostgreSQL | Blocks and their connections are relational data |
| Packaging | Docker | Same setup in development and production |

## Design principles

1. **Visible context.** You can always see which blocks a chat is using.
2. **Keys stay on the server.** A saved API key is never sent back to the browser.
3. **Useful without AI.** Notes and tasks work without an API key.

## Roadmap

| Target | Milestone |
| --- | --- |
| January 2027 | Design, sign-in, database |
| February 2027 | Grid with saved notes and tasks, first deployment |
| March 2027 | AI chat blocks and encrypted keys |
| April 2027 | Connections, chat import, tests |
| May 2027 | Search and feedback from first users |
| June 2027 | Polish, demo video, case study |

## Background

GridFlow grew out of an earlier product I built as a founder: a Pomodoro-style focus and note-taking app. I never released it, because it gave people no clear reason to switch from tools they already used. GridFlow is a new codebase built around one specific difference, visible AI context, and it will be tested with real people early.
