# React Basics

A hands-on project for learning the React concepts you need to build real apps, written for **developers who know another language (such as C#) but are new to JavaScript, TypeScript and React**.

There is no finished app to copy. You build **one React + TypeScript app** step by step: every concept becomes a lesson page, and you write the code yourself, guided by an AI agent (Claude Code, GitHub Copilot or any agent that reads `AGENTS.md`).

## How learning works

For each concept the agent will:

1. Explain it briefly, with a C# comparison where it helps.
2. Show a small example.
3. Give you an exercise.
4. Review the code **you** write and give hints instead of answers.
5. Check that you understood before moving on.

To start or continue, open the project with your agent and say, for example: *"Let's continue with the next lesson."*

## Prerequisites

- [Node.js](https://nodejs.org/) LTS (includes npm)
- [Visual Studio Code](https://code.visualstudio.com/) with the **ESLint** extension
- An AI coding agent (Claude Code or GitHub Copilot)

## Getting started

The app is scaffolded together with the agent in **Lesson 0** (with Vite). After that:

```bash
npm install     # install dependencies
npm run dev     # start the dev server
npm run build   # type-check and build
npm run lint    # check code style
```

## Progress

The agent uses this checklist to know where you are. A lesson is checked when it builds, lints, and you can explain the concept.

- [ ] 0. Setup: Node, npm, Vite React + TS scaffold, project tour
- [ ] 1. JS/TS essentials for C# developers
- [ ] 2. JSX & rendering
- [ ] 3. Components
- [ ] 4. Props
- [ ] 5. State (`useState`)
- [ ] 6. Events
- [ ] 7. Conditional rendering
- [ ] 8. Lists & keys
- [ ] 9. Forms & controlled inputs
- [ ] 10. Effects (`useEffect`)
- [ ] 11. Fetching data
- [ ] 12. Lifting state up & composition
- [ ] 13. Refs (`useRef`)
- [ ] 14. Context (`useContext`)
- [ ] 15. Reducer (`useReducer`)
- [ ] 16. Custom hooks
- [ ] 17. Performance (`useMemo`, `useCallback`, `React.memo`)
- [ ] 18. Routing (React Router)
- [ ] 19. Styling (CSS, CSS Modules)
- [ ] 20. Testing (Vitest, React Testing Library)
- [ ] 21. Build & deploy

## Project documents

- [AGENTS.md](AGENTS.md): conventions and rules for AI agents (single source of truth)
- [docs/requirements.md](docs/requirements.md): project requirements (Romanian)
- [CLAUDE.md](CLAUDE.md) and [.github/copilot-instructions.md](.github/copilot-instructions.md): pointers to `AGENTS.md`
