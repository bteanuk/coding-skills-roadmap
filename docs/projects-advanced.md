# Tier 3 — Advanced Projects

Tier 3 is about systems, not scripts: multiple components that run at the same time and talk to each other over a wire or a network — a device feeding a server, a server feeding a database, a database feeding a dashboard. The jump from Tier 2 is that you now **design before you code**. Sketch the architecture, decide the data model and the protocol, write down the interfaces between components — then build. You'll also do something most self-taught engineers skip entirely: **read and contribute to code you didn't write**. That's pillar 6, and it only grows by doing it for real, on someone else's codebase, under someone else's review.

Each project below leans on your electronics and automatics background. Treat "Design first" as a real step — a 30-minute sketch on paper or in a `design.md` before opening an editor. It will save you days of rework.

## Capstone projects

### Data Acquisition System

- **Goal:** Stream readings from a device (real microcontroller or simulated) through a message layer into a database and out to a live web dashboard.
- **Skills exercised:** Networking, APIs & protocols; Software design & architecture; Tooling; Code quality.
- **Effort:** 3–4 weeks, part-time.
- **Design first:**
  - Draw the data flow: device → transport (serial or MQTT) → ingest service → database → API → dashboard. Mark where buffering/backpressure could happen.
  - Define the data model: what's a "reading" (timestamp, sensor id, value, units), and the DB schema for it.
  - Decide the transport and payload format (raw serial framing vs. MQTT topics/JSON) and write it down before touching code.
- **Definition of done:**
  - [ ] Device (or simulator) publishes readings at a steady rate for at least an hour without crashing or leaking memory.
  - [ ] Readings land in the database with correct timestamps; ingestion survives a dropped connection and reconnects.
  - [ ] Dashboard shows live values and a historical chart, refreshed without a full page reload.
  - [ ] Automated tests cover the ingest parser and the API layer (not just manual clicking).
  - [ ] `git` history shows incremental commits, a README with a setup guide and an architecture diagram.
- **Stretch goals:**
  - Add alerting (email/webhook) when a reading crosses a threshold.
  - Containerize the whole stack with Docker Compose so it runs with one command.

### Protocol Bridge / Gateway

- **Goal:** Build a gateway that translates one protocol into another — e.g. Modbus (or serial) on one side, MQTT or REST on the other — so legacy/industrial devices can talk to modern systems.
- **Skills exercised:** Networking, APIs & protocols; Software design & architecture; Code quality.
- **Effort:** 2–3 weeks, part-time.
- **Design first:**
  - Sketch the two protocol boundaries and the translation layer between them; decide what state (if any) the bridge needs to hold.
  - Choose polling vs. event-driven behavior on the source side, and map source registers/fields to destination topics/endpoints explicitly (a table works well).
  - Decide the error/timeout policy: what happens when the source device doesn't answer.
- **Definition of done:**
  - [ ] Bridge correctly translates a representative set of messages/registers in both directions (or one direction if the protocol is inherently one-way).
  - [ ] Handles a disconnected or misbehaving source device without crashing.
  - [ ] Config-driven mapping (no hardcoded addresses in the logic) — a text/YAML file defines the register-to-topic map.
  - [ ] Unit tests for the translation logic, independent of any real hardware (use a mock/simulated source).
  - [ ] README explains the protocol mapping and how to point the bridge at a different device; git history is incremental.
- **Stretch goals:**
  - Support multiple simultaneous source devices.
  - Add a small web UI to view current mappings and live values.

### Home/Lab Automation Controller

- **Goal:** A controller that runs scheduled tasks and reactive rules (if condition, then action) against a set of devices or simulated inputs.
- **Skills exercised:** Software design & architecture; Programming fundamentals & data structures; Networking, APIs & protocols.
- **Effort:** 3–4 weeks, part-time.
- **Design first:**
  - Design the rule model: what a "rule" is made of (trigger, condition, action) and how rules are stored/loaded.
  - Decide how scheduling and event-driven rules coexist — one engine or two, and how they avoid racing each other.
  - Sketch the plugin boundary for devices (how a new device type gets added without touching the core engine).
- **Definition of done:**
  - [ ] At least one time-based rule (schedule) and one event-based rule (reacts to a device state change) both work correctly.
  - [ ] Rules are defined in data (config file/DB), not hardcoded in `if` statements scattered through the app.
  - [ ] Conflicting or overlapping rules are handled predictably (documented, even if the resolution is "last one wins").
  - [ ] Tests cover the rule engine's decision logic using fake devices/clocks, not real time.sleep() waits.
  - [ ] README documents the rule format with examples; git history is incremental.
- **Stretch goals:**
  - Web UI or CLI to add/edit rules without editing the config file by hand.
  - Persist and expose a rule execution history/log.

### Device Simulator + Test Harness

- **Goal:** Simulate one or more real instruments/devices over TCP (or serial) so that other software — including other people's — can be developed and tested without the physical hardware.
- **Skills exercised:** Networking, APIs & protocols; Code quality: testing, debugging, refactoring; Software design & architecture.
- **Effort:** 2 weeks, part-time.
- **Design first:**
  - Pick a real or realistic instrument protocol to imitate (a SCPI-like instrument, a Modbus sensor, a serial GPS) and document its command/response set.
  - Decide how much fidelity you need: exact timing/noise/error injection, or just correct responses.
  - Plan the harness API: how a test suite starts, configures, and tears down a simulated device.
- **Definition of done:**
  - [ ] Simulator accepts connections and responds correctly to the documented command set.
  - [ ] Can simulate at least one failure mode on purpose (timeout, malformed response, disconnect) for testing error handling elsewhere.
  - [ ] Ships with its own test suite proving the simulator itself behaves correctly.
  - [ ] Used to test a second piece of software end-to-end (even a small script) — prove it's actually useful as a harness, not just a toy.
  - [ ] README explains the protocol subset implemented and how to plug the simulator into a test suite; git history is incremental.
- **Stretch goals:**
  - Support scripted scenarios (a sequence of values/faults over time) loaded from a file.
  - Publish it as an installable package so others can `pip install` it as a test dependency.

### First Open-Source Contribution

- **Goal:** Get a real, non-trivial pull request merged into a Python or C++ tool you actually use.
- **Skills exercised:** Reading & collaborating on code; Code quality: testing, debugging, refactoring; Tooling.
- **Effort:** 1–3 weeks, part-time (mostly reading, not writing).
- **Design first:**
  - Pick a project you already use and whose codebase is small-to-medium (not a mega-framework for your first attempt). Read its `CONTRIBUTING.md` and issue tracker before touching code.
  - Find a real issue: a reproducible bug, a missing test, or a "good first issue" label — not an invented one. Confirm with a maintainer comment before starting large work.
  - Sketch the minimal fix and where it touches the existing architecture; identify the tests you'll need to add or update.
- **Definition of done:**
  - [ ] Local dev environment for the project is set up and its existing test suite passes on your machine before you change anything.
  - [ ] Fix/feature is implemented following the project's existing style and conventions, not your own.
  - [ ] New or updated tests cover the change; full suite still passes.
  - [ ] Pull request opened with a clear description, linked to the issue, and you've responded to at least one round of review feedback.
  - [ ] PR is merged (or, if the maintainers decline it, you've documented why in your progress log — a good-faith closed PR still counts as the exercise done).
- **Stretch goals:**
  - Follow up with a second, harder contribution to the same project now that you know the codebase.
  - Get added as a recognized contributor / show up in the project's release notes.

### Compiled CLI Tool with CI and Releases (C++)

- **Goal:** Build a small, useful command-line tool in C++ with an automated build, test, and release pipeline.
- **Skills exercised:** Tooling; Code quality: testing, debugging, refactoring; Programming fundamentals & data structures.
- **Effort:** 2–3 weeks, part-time.
- **Design first:**
  - Scope the tool tightly (a log parser, a unit converter, a Modbus register dumper) — pick something with a clear input/output contract.
  - Decide the CLI interface (arguments, flags, exit codes) and the build system (CMake) before writing logic.
  - Plan the CI matrix: which platforms/compilers you'll actually support and test.
- **Definition of done:**
  - [ ] Tool builds cleanly with CMake from a fresh clone with documented dependencies.
  - [ ] Unit tests (e.g. Catch2/GoogleTest) cover the core logic, run automatically in CI on every push.
  - [ ] GitHub Actions pipeline builds and runs tests on at least two platforms or compiler configs.
  - [ ] Tagged release produces a downloadable binary artifact via CI.
  - [ ] README with usage examples and install instructions; git history is incremental.
- **Stretch goals:**
  - Add package manager support (vcpkg/Conan) for dependencies.
  - Cross-compile for an embedded/ARM target relevant to your EE work.

## After Tier 3

Once you've shipped a few of these, the roadmap stops being linear — you specialize. Three natural directions:

- **Embedded/hardware-facing:** go deeper into firmware, RTOS concepts, and the protocols you touched here (Modbus, CAN, MQTT) from the device side rather than the server side.
- **Backend/systems:** push further into distributed systems, message queues, and scaling the kind of API/database work you did in the data acquisition and bridge projects.
- **Data:** lean into the database and dashboard side — time-series databases, data pipelines, and visualization at a scale beyond a single dashboard.

Or don't specialize yet — go deeper into open-source maintenance instead. Maintaining a project (triaging issues, reviewing others' PRs, making releases) teaches lessons no solo project can, and it's the natural continuation of pillar 6.
