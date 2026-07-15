# Tier 2 — Intermediate Projects

Tier 1 was about finishing small, self-contained programs. Tier 2 is about making programs talk — to APIs, to hardware, to each other, to a database — while keeping the code structured enough that adding a feature doesn't mean rewriting everything. This is where the [networking-and-apis.md](networking-and-apis.md) pillar stops being theory and starts being the thing you use every project. As in Tier 1, everything here is language-agnostic in concept: Python will get you there faster thanks to `requests`/`FastAPI`/`pyserial`, but every project is equally doable in C++ with `libcurl`/`cpp-httplib`/Boost.Asio if that's the muscle you want to build.

---

### Consume a public REST API into a CLI or dashboard
- **Goal:** Build a tool that pulls live data from a public REST API (weather, exchange rates, ISS/space data) and presents it usefully.
- **Skills exercised:** Networking, APIs & protocols, Code quality: testing, debugging, refactoring
- **Effort:** 3-5 evenings
- **Definition of done:**
  - [ ] Handles network failures and non-200 responses without crashing
  - [ ] Never commits an API key to git (uses env vars or a config file listed in `.gitignore`)
  - [ ] Tests mock the HTTP layer so the test suite runs without network access
  - [ ] Git repo with README covering setup, required API key, and example output
  - [ ] Response parsing is a separate function/module from the display logic
- **Stretch goals:**
  - Add local caching so repeated runs don't hit rate limits
  - Turn the CLI output into a simple terminal dashboard that auto-refreshes

---

### Build a small REST API serving sensor data
- **Goal:** Build a Flask/FastAPI (or C++ equivalent) service exposing CRUD endpoints for sensor readings.
- **Skills exercised:** Networking, APIs & protocols, Software design & architecture, Code quality: testing, debugging, refactoring
- **Effort:** 5-8 evenings
- **Definition of done:**
  - [ ] Implements Create/Read/Update/Delete for at least one resource (e.g. `/readings`)
  - [ ] Returns correct HTTP status codes for success, bad input, and not-found cases
  - [ ] Automated tests hit the API layer (e.g. `pytest` + test client) covering happy path and at least 2 error paths
  - [ ] Git repo with README documenting endpoints, request/response examples, and how to run it locally
  - [ ] Business logic (validation, storage) is separated from route handlers, not crammed into one file
- **Stretch goals:**
  - Add authentication (API key or basic auth) on write endpoints
  - Wire up a GitHub Action that runs the test suite on every push (see Tooling pillar)

---

### Live data-acquisition dashboard
- **Goal:** Stream data (real serial sensor or a simulated generator) and plot it live in a terminal or browser dashboard.
- **Skills exercised:** Networking, APIs & protocols, Programming fundamentals & data structures, Software design & architecture
- **Effort:** 5-7 evenings
- **Definition of done:**
  - [ ] Updates the plot continuously without blocking or freezing the UI
  - [ ] Falls back to a simulated data source when no hardware is connected (so others can run your project)
  - [ ] Tests cover the data-buffering/windowing logic independent of the plotting code
  - [ ] Git repo with README explaining both the hardware and simulated run modes
  - [ ] Data acquisition, buffering, and rendering are three separable components
- **Stretch goals:**
  - Add multiple channels/sensors plotted simultaneously
  - Persist the session to a file for later replay

---

### Web scraper with polite rate limiting
- **Goal:** Scrape structured data from a public website into CSV/JSON while respecting the site's rate limits and `robots.txt`.
- **Skills exercised:** Networking, APIs & protocols, Code quality: testing, debugging, refactoring
- **Effort:** 3-5 evenings
- **Definition of done:**
  - [ ] Checks and respects `robots.txt` before scraping
  - [ ] Adds deliberate delay/backoff between requests, and retries on transient failures without hammering the server
  - [ ] Tests run against saved HTML fixtures, not live network calls
  - [ ] Git repo with README stating what site it targets and why the scraping is done politely
  - [ ] Parsing logic is decoupled from the fetching logic
- **Stretch goals:**
  - Add incremental scraping (only fetch new/changed items on reruns)
  - Export to SQLite instead of flat files

---

### Multi-threaded/async concurrent downloader or sensor poller
- **Goal:** Fetch multiple URLs or poll multiple simulated sensors concurrently instead of sequentially, with a measurable speedup.
- **Skills exercised:** Networking, APIs & protocols, Programming fundamentals & data structures
- **Effort:** 4-6 evenings
- **Definition of done:**
  - [ ] Demonstrably faster than a sequential version for the same workload (include the comparison in the README)
  - [ ] Handles individual task failures without one bad download/poll killing the whole run
  - [ ] Tests cover the concurrency-management logic (e.g. worker pool, queue) with a mocked slow task
  - [ ] Git repo with README explaining the concurrency model used (threads, asyncio, or C++ `std::thread`/futures)
  - [ ] Shared state is protected correctly (no data races) — explain how in the README
- **Stretch goals:**
  - Add a configurable concurrency limit and show throughput at different limits
  - Add progress reporting while downloads/polls are in flight

---

### MQTT-based home/lab monitor
- **Goal:** Build a publisher (reads sensor or simulated data) and subscriber (logs/alerts) pair communicating over MQTT.
- **Skills exercised:** Networking, APIs & protocols, Software design & architecture
- **Effort:** 4-6 evenings
- **Definition of done:**
  - [ ] Publisher and subscriber are separate programs/processes communicating only via the MQTT broker
  - [ ] Subscriber handles broker disconnects/reconnects without crashing
  - [ ] Tests cover message parsing/formatting logic independent of an actual broker connection
  - [ ] Git repo with README covering broker setup (e.g. local Mosquitto), topics used, and message format
  - [ ] At least one alerting rule (e.g. threshold breach) implemented on the subscriber side
- **Stretch goals:**
  - Add a third component that logs to SQLite for later querying
  - Add QoS and retained-message handling, and explain the tradeoffs in the README

---

### SQLite-backed measurement database with query CLI
- **Goal:** Store time-series or lab measurement data in SQLite and build a CLI to insert, query, and summarize it.
- **Skills exercised:** Networking, APIs & protocols, Programming fundamentals & data structures, Code quality: testing, debugging, refactoring
- **Effort:** 4-6 evenings
- **Definition of done:**
  - [ ] Schema includes at least one indexed column used for common queries (e.g. timestamp)
  - [ ] CLI supports insert, filtered query (date range/category), and an aggregate report
  - [ ] Tests run against a temporary/in-memory database, not your real data file
  - [ ] Git repo with README documenting the schema and example queries
  - [ ] SQL/storage access is isolated in its own module, not inline in the CLI command handlers
- **Stretch goals:**
  - Add a migration script for schema changes
  - Add an export-to-CSV command for downstream analysis

---

## Are you ready for Tier 3?

Consistent with [roadmap.md](roadmap.md): you're ready to move on once you've actually built *and* consumed a REST API (not just one of the two), reaching for a debugger feels natural instead of a last resort, and you could restructure a 500+ line project without dread. If that's true, head to `projects-advanced.md` for capstone-scale systems that combine multiple communicating components with your EE/automation background.
