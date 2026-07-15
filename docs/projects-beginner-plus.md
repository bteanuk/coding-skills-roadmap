# Tier 1 — Beginner+ Projects

The goal here isn't breadth — it's *finishing*. Pick 2-3 of these, take them from a blank folder to a tagged `v1.0` with a README, error handling, and a handful of tests. Resist the urge to start a fourth project before one of the first three is actually done. Every project below is deliberately small enough to finish in a week or two of evenings, and every one works equally well in Python or C++ — pick whichever language you want more reps in, or do one in each.

---

### CLI unit-converter / engineering-calculator
- **Goal:** Build a command-line tool that converts between engineering units (length, torque, pressure, temperature) and evaluates simple expressions.
- **Skills exercised:** Programming fundamentals & data structures, Code quality: testing, debugging, refactoring
- **Effort:** 2-4 evenings
- **Definition of done:**
  - [ ] Handles at least 3 unit categories with correct conversion factors
  - [ ] Rejects invalid input (unknown unit, malformed number) with a clear error message instead of crashing
  - [ ] At least 8 unit tests covering conversions and error cases
  - [ ] Code lives in a git repo with incremental commits (not one giant commit)
  - [ ] README explains usage with example commands and sample output
- **Stretch goals:**
  - Add a `--from`/`--to` chained conversion pipeline (e.g. inches → mm → m)
  - Support expressions like `3 ft + 2 in`

---

### File organizer / batch renamer
- **Goal:** Write a script that scans a directory and organizes or renames files based on rules (extension, date, regex pattern).
- **Skills exercised:** Programming fundamentals & data structures, Tooling
- **Effort:** 2-3 evenings
- **Definition of done:**
  - [ ] Supports a dry-run mode that prints planned changes without touching files
  - [ ] Handles name collisions without silently overwriting files
  - [ ] Includes tests that run against a temporary directory fixture, not your real filesystem
  - [ ] Git repo with a `.gitignore` and meaningful commit messages
  - [ ] README documents the rule syntax and shows a before/after example
- **Stretch goals:**
  - Add an undo log so a run can be reversed
  - Make rules configurable via a small JSON/YAML/INI config file

---

### CSV data cleaner + summary-stats tool
- **Goal:** Ingest messy CSV data (from a lab instrument or a manual log) and output a cleaned file plus summary statistics.
- **Skills exercised:** Programming fundamentals & data structures, Code quality: testing, debugging, refactoring
- **Effort:** 3-5 evenings
- **Definition of done:**
  - [ ] Handles missing values, inconsistent delimiters, and malformed rows without crashing
  - [ ] Outputs min/max/mean/stddev per numeric column
  - [ ] Unit tests cover at least one deliberately messy sample file
  - [ ] Git repo with README explaining the expected input format and what "cleaning" does
  - [ ] Separate function/module for parsing vs. one for statistics (not all in `main`)
- **Stretch goals:**
  - Detect and flag outliers (e.g. values beyond 3 standard deviations)
  - Add a `--plot` flag that renders a quick histogram per column

---

### Serial-port logger for a sensor or Arduino
- **Goal:** Read live data from an Arduino or USB sensor over serial and write timestamped readings to CSV.
- **Skills exercised:** Programming fundamentals & data structures, Tooling, Networking, APIs & protocols
- **Effort:** 3-6 evenings (more if you need to write the Arduino sketch too)
- **Definition of done:**
  - [ ] Reconnects gracefully or exits cleanly if the serial port is unplugged mid-run
  - [ ] Every logged row has an accurate timestamp and passes a basic sanity check (e.g. value in expected range)
  - [ ] Tests cover the parsing logic using recorded/fake serial lines (no real hardware required to run tests)
  - [ ] Git repo including both the host script and the Arduino sketch, with a README covering wiring and baud rate
  - [ ] Ctrl+C stops logging without corrupting the CSV
- **Stretch goals:**
  - Add a live terminal readout (rolling last-N-readings display)
  - Auto-detect the serial port instead of hardcoding it

---

### Text-based game with state (hangman or tic-tac-toe with AI)
- **Goal:** Build a playable terminal game that tracks game state cleanly and includes a simple computer opponent.
- **Skills exercised:** Programming fundamentals & data structures, Software design & architecture
- **Effort:** 3-5 evenings
- **Definition of done:**
  - [ ] Game state is a distinct data structure/class, not scattered global variables
  - [ ] Handles invalid moves/guesses without crashing the game loop
  - [ ] Unit tests cover the win/lose/draw logic independent of the input/output layer
  - [ ] Git repo with README including how to play and a sample session
  - [ ] Game logic is separated from the code that prints to the terminal
- **Stretch goals:**
  - Implement the AI opponent with minimax (tic-tac-toe) for an unbeatable mode
  - Add a difficulty setting or a simple scoreboard persisted between runs

---

### Markdown-to-HTML converter
- **Goal:** Parse a useful subset of Markdown (headers, bold/italic, lists, links, code blocks) and emit valid HTML.
- **Skills exercised:** Programming fundamentals & data structures, Code quality: testing, debugging, refactoring
- **Effort:** 3-5 evenings
- **Definition of done:**
  - [ ] Correctly handles at least 5 Markdown constructs (headers, emphasis, lists, links, code blocks)
  - [ ] Malformed/edge-case input (unclosed bold, nested lists) doesn't crash the converter
  - [ ] Tests compare generated HTML against expected output for a set of sample `.md` files
  - [ ] Git repo with README showing a before/after example
  - [ ] Parsing logic is separated into distinct functions per construct, not one giant regex blob
- **Stretch goals:**
  - Add tables and blockquotes
  - Package it as a CLI that reads a file and writes `.html` next to it

---

### Personal expense tracker with persistence
- **Goal:** Build a CLI app to log expenses by category and date, with totals and reports, persisted to a file between runs.
- **Skills exercised:** Programming fundamentals & data structures, Code quality: testing, debugging, refactoring, Software design & architecture
- **Effort:** 3-5 evenings
- **Definition of done:**
  - [ ] Data survives program restarts (JSON, CSV, or SQLite — your choice)
  - [ ] Validates input (no negative amounts, valid dates) with clear error messages
  - [ ] Unit tests cover the storage layer and the reporting/aggregation logic separately
  - [ ] Git repo with README documenting commands and the storage format
  - [ ] Storage logic is isolated behind functions/a class so the format could be swapped later
- **Stretch goals:**
  - Add a monthly summary report with per-category breakdowns
  - Add a simple budget-limit warning when a category exceeds a threshold

---

## Wrapping up Tier 1

Don't chase all seven. Two or three finished projects — each with git history, a README, error handling, and real tests — will teach you more than five abandoned ones. Once that's true for you, and writing a unit test feels routine rather than exotic, move on to [projects-intermediate.md](projects-intermediate.md).
