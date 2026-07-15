# Habits & Practice

Skills in this roadmap don't grow from watching more content — they grow from repetition under real constraints: finishing things, reading other people's code, coming back to old mistakes, and getting feedback that isn't just from yourself. This doc is about *how* you practice, week to week, alongside a full-time job.

## 1. Deliberate practice vs. tutorial consumption

Tutorials feel like progress because you're doing *something* — typing, watching, following along. But finishing a tutorial mostly proves you can follow instructions, not that you can build. The gap shows up the moment you face a blank file with no `git clone` to fall back on.

This is the **tutorial trap**: hopping from course to course, always "learning the fundamentals," never accumulating a single finished thing. It feels productive and safe — no risk of getting stuck, no messy code with your name on it. It's also the single biggest reason self-taught developers plateau.

The fix isn't "never watch a tutorial." It's:

- Use tutorials to unblock a specific problem, not as your primary learning mode.
- The moment you understand the concept, close the tutorial and build your own version from scratch.
- If you can't build it without the video open, you didn't learn it — you copied it. That's fine as step one, but it's not done.
- Every pillar in this roadmap advances through **finished projects** (see [roadmap.md](roadmap.md)), not hours watched. Let that be the scoreboard.

Deliberate practice means working just past your comfort zone on a specific weakness — debugging without prints, writing a test before the fix, reading code you didn't write — with a clear goal and immediate feedback (does it pass, does it work, does it read cleanly). Tutorials optimize for comfort. Projects force the discomfort that actually builds skill.

## 2. A sustainable cadence

You have a job and limited spare time, so the plan has to survive a bad week. It won't if it depends on a single big block of time.

**Rule of thumb: 3-4 sessions of 45-90 minutes beats one 6-hour Sunday.**

Why: context-switching cost is lower with shorter, more frequent sessions, momentum compounds across the week instead of resetting, and a missed Sunday doesn't wipe out your only practice slot. A single long session also invites fatigue-driven copy-pasting rather than actual thinking.

Practical version:

- Pick 3-4 fixed slots a week (e.g., two weekday evenings + Saturday morning). Recurring beats spontaneous — you won't "find time," you have to block it.
- 45-90 minutes is enough to make real progress on one concrete piece (one function, one test file, one bugfix) without burning out.
- If a slot gets killed by life, don't try to make it up by doubling the next one. Just resume the plan.

**Always end a session by writing down the next concrete step.** Not "keep working on the parser" — write "implement `parse_header()`, it should return a dict with keys `id`, `type`, `len`; test with the sample file in `fixtures/`." The goal is that future-you, tired after work with 45 minutes free, can sit down and start typing within two minutes instead of spending fifteen re-reading the codebase to remember where you left off. This single habit is the highest-leverage one in this whole document — it's the difference between a hobby that sticks and one that quietly dies after three weeks.

## 3. Code reading practice

Pillar 6 (reading & collaborating on code) is the one self-taught developers skip most, because it doesn't feel like "making progress" — you're not shipping anything. Do it anyway; it's how you absorb idioms, structure, and judgment calls that no tutorial will hand you.

How to do it without it turning into passive scrolling:

- Pick **one** small, well-regarded open source project — small enough to hold in your head, big enough to have real structure. Python (e.g. a focused CLI tool or a small library, not Django-sized) or C++ (a small utility or library, not a browser engine) both work — pick whichever matches what you're currently building.
- Read **one module per week**. Not the whole repo, not in one sitting — one file or one clearly-scoped folder.
- After reading, write a short summary (a few sentences is enough, in your own notes or the project log): what does this module do, what does it depend on, what would you have done differently, what pattern surprised you.
- Prefer code that's actively maintained and has reasonable size functions — you're here to absorb good habits, not archaeology.

Reading others' code accelerates growth because it's the fastest way to see solutions to problems you haven't hit yet. Tutorials show you the happy path for a toy example; real projects show you error handling, edge cases, naming conventions, and how big things get split into small things. It recalibrates what "good code" looks like, which is hard to learn any other way when you're the only one reviewing your own work.

## 4. Katas and drills

Short exercises — Exercism, Advent of Code, similar kata sites — are warm-ups, not workouts.

- Use them for **15-20 minutes** at the start of a session to get your hands moving before the real work (loosens up syntax recall, gets you unstuck from "staring at a blank editor").
- You already have an Exercism account — keep working through a track there in whatever language you're weaker in; it's well suited for this since exercises are small and mentored feedback is available.
- Advent of Code is great in December, or anytime as a grab-bag of self-contained problems when you want a change of pace.

**They do not replace projects.** Katas exercise isolated logic in a vacuum — no file structure, no tests to maintain, no design decisions, no coming back to it next week. All the skills in pillars 3, 5, and 6 only show up in something bigger than a kata. If a week goes by and katas were the only code you wrote, that week didn't move you up a tier.

## 5. Refactoring practice

Finishing a project isn't the end of its usefulness — it's a future practice target.

- Pick a project you finished roughly a month ago (long enough that you've half-forgotten the details — that's the point, it simulates coming back to "someone else's" code).
- Before changing anything, if it doesn't already have tests, **write tests first** that lock in current behavior. This is your safety net; without it, refactoring is just rewriting with extra risk.
- Then improve it: rename things that don't read clearly anymore, split a function that's grown too many responsibilities, remove duplication you didn't notice the first time, replace a hacky workaround now that you know the "proper" way.
- Run the tests after every meaningful change, not just at the end.

This is where pillar 2 (testing, debugging, refactoring) really lives. Writing new code teaches you to build; refactoring old code teaches you to see quality, because you're comparing your present judgment against your past judgment directly.

## 6. Getting feedback

Self-review has a ceiling — you can't see your own blind spots by definition. Build in outside feedback deliberately:

- **Communities:** post finished (or stuck) projects to places like r/learnprogramming, language-specific Discord servers, or similar. Ask specific questions ("is this the right place to put validation logic?") rather than "please review my code" — specific questions get better answers and are less intimidating to post.
- **Exercism mentors:** you already have the account — use the mentored track, not just the auto-tests. Mentor comments on small exercises are some of the highest-quality, lowest-friction feedback available to a self-taught developer.
- **AI assistants as a critique tool:** ask an AI to review a diff or a file for design issues, naming, edge cases, or simpler alternatives. Treat every suggestion as a claim to verify, not an instruction to paste in — if you don't understand *why* a suggested change is better, stop and ask until you do, or don't take it. The goal is your judgment improving, not your code changing by magic. Applying a fix you don't understand is just a fancier tutorial trap.

Mix sources. A community gives you human intuition and "I've been burned by this before" experience; an AI assistant gives you fast, on-demand, detailed critique. Neither replaces reading your own code critically first.

## 7. Tracking progress

Two habits tie everything above together:

- **Every session**, log it in [progress-log.md](progress-log.md) — what you worked on, what you learned or got stuck on, and the next concrete step (see §2). This is what makes the cadence sustainable: it's your externalized memory so momentum survives a busy week.
- **Every 2-3 months**, re-run [self-assessment.md](self-assessment.md). Skills creep up gradually and are easy to underrate day-to-day; a periodic checkpoint against the six pillars and three tiers tells you honestly whether you're ready to move up a tier, or where to focus next.

Neither of these needs to be elaborate. A few lines per session and an honest half hour every couple of months is enough — the value is in the habit being consistent, not in the format being polished.
