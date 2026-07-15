# The Roadmap

This roadmap is organized around **six skill pillars** and **three progression tiers**. You advance a pillar by finishing projects that exercise it, not by reading about it. Languages don't matter much: everything here applies whether you write Python, C++, or anything you pick up later.

## The six pillars

### 1. Programming fundamentals & data structures
Variables, control flow, functions — you have these. The growth area is *choosing the right structure*: when a dict/map beats a list, when to define a class vs. plain functions, understanding complexity well enough to know why a loop-in-a-loop over big data hurts. You don't need to implement red-black trees; you need to use the standard library's structures deliberately.

### 2. Code quality: testing, debugging, refactoring
The single biggest gap between hobby coders and professionals. Learn to: write automated tests (start with plain unit tests), use a real debugger instead of print statements, and refactor working-but-ugly code without breaking it (tests make this safe).

### 3. Tooling
Git fluency (see your companion repo `git-github-learning-path`), comfort in the terminal, one editor known deeply, dependency management (pip/venv, CMake or similar for C++), and basic CI (a GitHub Action that runs your tests).

### 4. Networking, APIs & protocols
How programs talk to each other — over the internet and over wires. HTTP request/response, REST APIs (consuming and building), JSON, and protocol literacy: TCP vs UDP, WebSockets, MQTT, and the serial/industrial protocols (Modbus, CAN) that connect directly to your automation background. Full detail in [networking-and-apis.md](networking-and-apis.md).

### 5. Software design & architecture
Splitting code into modules with clear responsibilities, separating logic from I/O, designing interfaces before implementations, and knowing common patterns well enough to recognize them. Grows naturally with project size — this is why the tiers push projects that are progressively larger.

### 6. Reading & collaborating on code
Reading unfamiliar codebases, understanding open source projects, writing code others can read, and eventually contributing to projects you didn't start. Most self-taught coders never practice this; it's a superpower.

## The three tiers

### Tier 1 — Beginner+ (where you likely are now)
**You can:** write scripts that work, use basic control flow, functions, some classes.
**Goal of this tier:** finish small *complete* programs — with git history, a README, error handling, and at least a few tests.
**Projects:** [projects-beginner-plus.md](projects-beginner-plus.md)
**You're ready for Tier 2 when:** you've finished 2–3 Tier 1 projects, each committed to git, and writing a unit test no longer feels exotic.

### Tier 2 — Intermediate
**Goal of this tier:** build programs that interact with the outside world — files, networks, APIs, hardware — and are structured into modules with tests. This is where the networking/APIs pillar comes alive.
**Projects:** [projects-intermediate.md](projects-intermediate.md)
**You're ready for Tier 3 when:** you've built and consumed a REST API, you reach for the debugger naturally, and you can restructure a 500+ line project without fear.

### Tier 3 — Advanced
**Goal of this tier:** build systems with multiple communicating components, contribute to open source, and design before coding. Capstone projects that combine your EE background with software: data acquisition systems, device dashboards, protocol bridges.
**Projects:** [projects-advanced.md](projects-advanced.md)

## Rules of engagement

1. **One project at a time.** Finish it or consciously kill it — never silently abandon.
2. **Every project lives in git** with meaningful commits (this doubles as practice for your git roadmap).
3. **Definition of done is sacred:** each project file defines what "done" means. Done includes a README.
4. **Time-box learning detours:** if a project needs a concept you don't know, learn just enough to continue, note it in [progress-log.md](progress-log.md), and go deeper later.
5. **Prefer boring technology:** standard library first, one well-chosen framework second, exotic stacks never (for now).
