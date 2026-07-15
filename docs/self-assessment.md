# Self-Assessment

Before picking your next project from the [roadmap.md](roadmap.md), figure out where you actually stand. It's tempting to either undersell yourself (and grind through projects that teach you nothing new) or oversell yourself (and pick something so far above your level that you stall out and quit). Neither helps.

The goal is to find the edge of your comfort zone — projects that are *slightly* above what you can already do. That's where learning happens fastest. This rubric gives you a concrete, honest way to find that edge across all six pillars, instead of guessing.

Be strict with yourself. If you're not sure you can do something, you can't. Check a box only if you've actually done that thing, not "could probably figure it out."

## How to use this

For each pillar, go through the three tiers in order: Beginner+, Intermediate, Advanced. Check every "I can..." statement that's true for you right now. Then use the [Scoring](#scoring) section below to turn your checklists into a starting point.

---

## 1. Programming fundamentals & data structures

**Beginner+**
- [ ] I can choose between a list, dict/map, and set based on how I'll access the data.
- [ ] I can write a function that takes and returns the right types without needing trial and error.
- [ ] I can explain why a nested loop over a large list might be slow.
- [ ] I know when to reach for a class vs. just writing plain functions.

**Intermediate**
- [ ] I can pick the right standard-library structure (e.g., `collections.deque`, `set`, `heapq` in Python; `std::unordered_map`, `std::vector` in C++) and justify why.
- [ ] I can reason about time complexity (O(n), O(n log n), O(n²)) for code I write, without looking it up.
- [ ] I can spot and fix an accidentally-quadratic piece of code.
- [ ] I can design a small class hierarchy (2-3 related classes) with sensible responsibilities.

**Advanced**
- [ ] I can choose a non-trivial data structure (graph, trie, priority queue) to fit a real problem, not just because it's clever.
- [ ] I can profile code to find the actual bottleneck instead of guessing.
- [ ] I can explain the memory/performance trade-offs of my design to someone else.
- [ ] I can rework a data model when requirements change without a full rewrite.

## 2. Code quality: testing, debugging, refactoring

**Beginner+**
- [ ] I can write a unit test for a pure function.
- [ ] I can use a debugger to set a breakpoint and step through code, instead of only using print statements.
- [ ] I can read a stack trace and find the line that actually caused the error.
- [ ] I can rename a variable or extract a small function without breaking anything.

**Intermediate**
- [ ] I can write tests before or alongside the code (not just after, as an afterthought).
- [ ] I can write a test that covers an edge case (empty input, zero, negative number, network timeout).
- [ ] I can refactor a working-but-messy 100+ line function into smaller pieces, using tests to confirm nothing broke.
- [ ] I can use a debugger with watch expressions / conditional breakpoints to chase down an intermittent bug.
- [ ] I know the difference between a unit test, an integration test, and mocking a dependency, and can use each appropriately.

**Advanced**
- [ ] I can design a test suite for a module before writing the implementation.
- [ ] I can mock external dependencies (a network call, a serial port, a database) so tests run fast and offline.
- [ ] I can debug a race condition or timing-related bug.
- [ ] I can do a large-scale refactor (touching multiple files) safely because the test suite has my back.

## 3. Tooling

**Beginner+**
- [ ] I can init a git repo, commit with a meaningful message, and push to GitHub.
- [ ] I can create and use a virtual environment (venv) or equivalent isolated build for a project.
- [ ] I'm comfortable navigating and running commands in a terminal without hunting for basics.
- [ ] I know my editor's core shortcuts (multi-cursor, go-to-definition, search-in-project).

**Intermediate**
- [ ] I can resolve a git merge conflict without panicking.
- [ ] I can use branches and pull requests for my own projects, not just `main`.
- [ ] I can manage dependencies with a lockfile or equivalent (`requirements.txt`/`pyproject.toml`, CMake + a package manager) so a project is reproducible on another machine.
- [ ] I can write a basic GitHub Action that runs my test suite on push.

**Advanced**
- [ ] I can bisect a git history to find the commit that introduced a bug.
- [ ] I can set up a CI pipeline with multiple stages (lint, test, build) and make it fast enough to actually use.
- [ ] I can debug a broken build/dependency issue on someone else's machine or in CI, not just my own.
- [ ] I'm comfortable enough with my editor/IDE to configure it for a new language or workflow without following a tutorial.

## 4. Networking, APIs & protocols

**Beginner+**
- [ ] I can make an HTTP GET request from code and parse the JSON response.
- [ ] I understand the difference between a request and a response, and what a status code means.
- [ ] I can read API documentation and figure out what endpoint to call.
- [ ] I know roughly what TCP and UDP are for and how they differ.

**Intermediate**
- [ ] I can build a small REST API (a few endpoints, JSON in/out) with a lightweight framework.
- [ ] I can consume an API that needs authentication (API key, token) correctly and without hardcoding secrets.
- [ ] I can use a WebSocket for a two-way, persistent connection.
- [ ] I can talk to a serial device or read/write Modbus registers from code.

**Advanced**
- [ ] I can design an API (endpoints, payloads, error handling) before writing the implementation.
- [ ] I can bridge two different protocols (e.g., MQTT to REST, Modbus to a web dashboard).
- [ ] I can reason about reliability: retries, timeouts, backoff, what happens when the network drops mid-transaction.
- [ ] I can debug a networking issue using packet capture or protocol-level logging, not just guesswork.

## 5. Software design & architecture

**Beginner+**
- [ ] I can split a script into more than one file with a clear reason for the split.
- [ ] I can separate "logic" from "printing/input" in a small program.
- [ ] I can write a function/module with a single clear responsibility.
- [ ] I can explain in one sentence what each file in my project is for.

**Intermediate**
- [ ] I can design an interface (function signatures, class API) before implementing it, and stick to it.
- [ ] I can separate I/O (files, network, hardware) from core logic so the logic is testable without the I/O.
- [ ] I can organize a 500+ line project into modules/packages without it feeling tangled.
- [ ] I can recognize when I'm duplicating logic and extract a shared abstraction.

**Advanced**
- [ ] I can recognize and apply a design pattern (observer, strategy, factory, etc.) where it actually fits, not just because it's "proper."
- [ ] I can design a system with multiple communicating components (e.g., a data-acquisition service + a dashboard) and define the boundaries between them up front.
- [ ] I can restructure a 500+ line project without fear, because the module boundaries are clear and tests cover the seams.
- [ ] I can justify an architectural decision by trade-offs, not just habit or preference.

## 6. Reading & collaborating on code

**Beginner+**
- [ ] I can read someone else's small script and explain what it does.
- [ ] I write code with names and structure clear enough that I understand it myself a week later.
- [ ] I can follow a README to set up and run someone else's project.
- [ ] I can leave a clear comment explaining *why*, not just *what*, when logic isn't obvious.

**Intermediate**
- [ ] I can navigate an unfamiliar codebase (multiple files/modules) to find where a specific behavior is implemented.
- [ ] I can read an open-source project's contribution guidelines and follow them.
- [ ] I can write a clear pull request description: what changed, why, how it was tested.
- [ ] I can give and receive code review feedback without taking it personally.

**Advanced**
- [ ] I can read a large, unfamiliar codebase and form a mental model of its architecture within a few hours.
- [ ] I've had a pull request merged into a project I didn't start.
- [ ] I can review someone else's PR and catch real issues (not just style nits).
- [ ] I can onboard someone else onto a codebase I know well, pointing them to the right entry points.

---

## Scoring

For each pillar, your tier is **the highest level where you checked every box**. If you missed even one box in Intermediate, you're still Beginner+ for that pillar — don't round up.

Your **overall starting tier** is your *lowest* tier among **pillars 1–3** (Programming fundamentals, Code quality, Tooling). These three are the foundation the other three build on, so they set the floor. A strong pillar 4 doesn't compensate for a weak pillar 2.

Example: if you're Advanced in fundamentals, Beginner+ in code quality, and Intermediate in tooling, your overall starting tier is **Beginner+** — go finish some [projects-beginner-plus.md](projects-beginner-plus.md), specifically ones that push testing and debugging.

Don't worry about pillars 4-6 for your starting tier — they matter for picking *which* project within a tier, since some projects lean more on networking or design than others.

## Re-assess regularly

Skills move faster than you'd expect once you're actually finishing projects. Re-run this self-assessment every **2-3 months**, or any time you finish a tier's project set and are deciding what's next.

Log the result in [progress-log.md](progress-log.md): date, tier per pillar, and overall starting tier. Watching the checkboxes fill in over time is good motivation, and it keeps you honest about where the real gaps are instead of the ones you feel like working on.
