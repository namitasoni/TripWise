# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## Project status: greenfield / empty

As of this writing, **TripWise has no source code yet.** The repository contains
only:

```
.
├── LICENSE      # MIT License, Copyright (c) 2026 namitasoni
└── CLAUDE.md    # this file
```

There is no application code, build configuration, dependency manifest, test
suite, or CI pipeline in the repo. Everything below is therefore either (a) a
factual statement about the current state, or (b) guidance for how to scaffold
the project when the first code lands. **Do not assume any framework, language,
or directory layout exists until you have verified it with `git ls-files` or by
reading the actual files.**

The project name ("TripWise") suggests a trip / travel-planning application, but
the technology stack has not been chosen. Treat the stack as undecided.

## Before you start any task

1. **Re-check the actual state of the repo.** This file may be stale. Run:
   ```bash
   git ls-files          # what's actually tracked
   git log --oneline -10 # recent history
   ```
2. **If the repo is still empty** and you're asked to build a feature, confirm
   the intended technology stack with the user before scaffolding. Don't pick a
   stack silently.
3. **Once real code exists, update this file** to describe the actual structure,
   commands, and conventions — and delete the "greenfield" framing above.

## Git workflow

- Default branch: `main`.
- Active development branch for AI-assisted work: `claude/claude-md-docs-uw8mwe`
  (create it locally if it doesn't exist; never push to `main` without explicit
  permission).
- Push with `git push -u origin <branch-name>`.
- Do **not** open a pull request unless the user explicitly asks for one.
- Write clear, descriptive commit messages.

## Conventions for AI assistants

- **Verify before asserting.** This is an early-stage repo; the fastest way to be
  wrong is to assume structure that isn't there. Read files before describing
  them.
- **Keep this file current.** When you add a build system, dependency manifest,
  test runner, or directory structure, document the exact commands here:
  - how to install dependencies
  - how to run the app locally
  - how to run tests and linters
  - how to build for production
- **Match the surrounding code** once it exists — its formatting, naming, and
  idioms take precedence over any defaults.
- **License:** MIT. Keep new files compatible with it.

## Suggested structure to fill in once code exists

When the project takes shape, expand the sections below with concrete details:

- **Architecture** — high-level components and how they interact.
- **Key directories** — what lives where and why.
- **Development commands** — install / run / test / build / lint.
- **Testing** — framework, where tests live, how to run a single test.
- **Environment** — required env vars and how to configure them locally.
