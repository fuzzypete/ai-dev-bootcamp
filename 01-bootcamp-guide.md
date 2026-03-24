# AI-Assisted Development Bootcamp

A self-paced guide where you build something you care about, learn to
work with AI and Forge, and discover why software architecture exists
by feeling the need for it yourself.

---

## How this works

You're going to build things — not read about building things. AI is your
partner throughout. The skills you're learning aren't "how to code" —
they're "how to think clearly enough that AI can code for you, and how to
tell when it's wrong."

Each phase has a goal, a deliverable, and checkpoint questions. Don't
move on until the checkpoint feels solid. There's no rush.

---

## Phase 0: Discovery

**Goal:** Find a project tied to your interests and make it tiny.

**Duration:** 1 session

Follow `00-discovery-prompt.md`. Have the two conversations. End with
your five-item project brief:

1. One project idea
2. One smallest possible version
3. One "hello" milestone
4. One next feature
5. One reason it's fun

That's it. Don't start building yet — just know what you're building and
why you care.

### Checkpoint questions
- What are you building, in one sentence?
- What's the smallest version that does something real?
- Why will you still care about this in two weeks?

---

## Phase 1: Tiny Build

**Goal:** Build your "hello \<interest\>" milestone and prove it works.

**Duration:** 1-2 weeks

### Step 1: Set up your environment

Have your AI walk you through the minimum setup:
- A code editor (VS Code or Cursor)
- Git and a GitHub account
- Whatever your project needs (Python, Node, etc.)

Don't try to learn everything. Ask the AI: "What's the minimum I need to
get started?" and trust the answer.

### Step 2: Build your hello milestone

Open your AI coding tool (Claude Code, Cursor, GitHub Copilot, etc.) in
your project directory and start building. Talk to it like a collaborator:
- "I want to build [your hello milestone]. Where do I start?"
- "This isn't working. Here's what I see: [error]. What's wrong?"
- "I don't understand what this code does. Explain it to me."

Your hello milestone should be one input, one action, one output. No
more. If you're tempted to add something, write it down for later and
stay focused.

### Step 3: Add tests

Ask your AI to help you write 2-3 tests that prove your app works:
- "Write a test that checks [the main thing your app does]"
- "Write a test for what happens when the input is wrong"

Run the tests. Watch them pass. Break something on purpose and watch
them fail. That's the point — tests catch mistakes before you do.

### Step 4: Change one thing

Pick something small and change it. A label, a calculation, a message.
Then add a test for the change. This is the basic loop you'll use
forever: **change, test, verify.**

Things you'll learn by doing (not by studying):
- **Git** — because the AI commits code and you need to understand what
  changed
- **Testing** — because you'll see tests pass and fail
- **Debugging** — because AI code has bugs and you'll need to figure out
  why
- **Reading code** — because you need to understand what the AI wrote
  before you can tell it what to change

### Checkpoint questions
- Can you run your app and show someone what it does?
- Can you run the tests and explain what they check?
- What happens when you give it bad input?
- What did the AI get wrong while building this, and how did you fix it?

---

## Phase 2: Tiny Forge

**Goal:** Learn spec-driven development and the Forge workflow on the
same tiny app.

**Duration:** 2-3 weeks

### The shift

In Phase 1, you talked to AI and it built things. That works — but it
doesn't scale. Now you'll learn to write down *what* you want before
asking AI to build it, and you'll use Forge to automate the pipeline.

### Step 1: Set up Forge

```bash
cd your-project
# Follow the install instructions in TheForge's README:
# https://github.com/fuzzypete/theforge
forge init
```

Configure `forge.yaml`. Understand what each section controls:
- `profiles` — which AI models do what (dev, review, planning)
- `validation` — how to tell if the code works (your test command)
- `retry` — how many attempts before giving up

### Step 2: Your first spec (together)

Write a spec for one small feature — the "one next feature" from your
project brief, or something even smaller. A spec is just a clear
description of what to build and how to know it works.

Example spec for a basketball stats app:
```markdown
# Add season averages

Show season averages alongside per-game stats when looking up a player.

## Acceptance criteria
- Season averages display next to game-by-game stats
- Average is calculated correctly (verified by test)
- Display is clean when a player has played < 5 games
```

If this is your first spec, write it together with a mentor or with AI
help. Ask: "Is this spec clear enough that someone who's never seen my
code could implement it?"

Run it:
```bash
forge run specs/my-feature.md --verbose
```

Watch the pipeline: preflight, plan, dev, validate, review. Read the
output. Read the audit file.

### Step 3: Your second spec (with review)

Write another spec on your own. Before running it, have someone (or AI)
review it:
- Are the acceptance criteria testable?
- Is the scope small enough for one run?
- Did you miss any edge cases?

Run it. Compare what Forge produced to what you expected.

### Step 4: Your third spec (solo)

Write it, run it, review the output yourself. By now you should be
developing instincts about what makes a spec that Forge handles well
vs. one that produces messy results.

### Step 5: Experience the review cycle

When a review comes back with REQUEST_CHANGES, watch what happens:
- The dev agent gets the findings
- It fixes the issues
- Tests run again
- Review runs again

Understanding why reviews fail teaches you more about code quality than
any textbook.

### Checkpoint questions
- Can you write a spec that Forge handles well on the first try?
- What's the difference between a vague spec and a testable one?
- When a review rejected code, what was wrong and why?
- What did you learn from reading the audit output?
- How is the Forge workflow different from just chatting with an AI?

---

## Phase 3: Growing Layers

**Goal:** Add structure to your app — but only when you feel the need
for it.

**Duration:** 3-4 weeks

### The principle

You don't add layers because a textbook says to. You add them because
your code is telling you it needs them. Each step below solves a real
problem. If you don't have the problem yet, keep adding features until
you do.

### Layer 1: "This file is getting messy"

Your app probably lives in one or two files. Keep adding features via
Forge specs until the main file feels hard to navigate — too many
functions, unclear what does what.

**The fix:** Extract domain logic into its own module. Your main file
handles input/output. A separate module handles the actual logic.

Write a Forge spec:
```markdown
# Extract domain logic

Move the core logic (calculations, transformations, rules) out of the
main file into a dedicated module. The main file should only handle
input/output.

## Acceptance criteria
- Core logic lives in its own module
- Main file imports and calls the logic module
- All existing tests still pass
- At least one new test exercises the logic module directly
```

**Why this matters:** When logic is separate from I/O, you can test it
without running the whole app. You can also change how the app looks
without breaking what it does.

### Layer 2: "I need to save data"

Your app probably loses everything when it stops running. When you need
persistence:

**The fix:** Add a data layer. Start simple — a JSON file or SQLite.
Don't jump to a database server.

Write a spec. Add tests that verify data survives a restart.

**Why this matters:** Separating "how we store data" from "what we do
with data" means you can swap storage later without rewriting logic.

### Layer 3: "The logic is getting complex"

As features pile up, you'll find that the domain logic module is getting
big. Different features touch different concepts.

**The fix:** Add a service layer — a place where features live as
discrete operations that coordinate between domain logic and data.

Write a spec. Add tests at the service level.

**Why this matters:** Services give you a clean place to add features
without tangling them together.

### Layer 4: "Someone else wants to use this"

Maybe you want a web interface. Maybe a friend wants to use your API.
Maybe you want to separate frontend from backend.

**The fix:** Add an API boundary. Your services become the backend. A
new layer becomes the frontend or API surface.

Write a spec. Add tests that call the API.

**Why this matters:** An API boundary means different people (or
different AIs) can work on frontend and backend independently.

### After each layer

Pause and look at what you built. Your tiny hello app now has:
- A UI or entry point
- An API or interface layer
- Services that coordinate features
- Domain logic that knows the rules
- A data layer that persists state
- Tests at every level

You didn't plan this architecture on day one. You grew it because each
layer solved a problem you actually had. That's how good architecture
happens in practice.

### Checkpoint questions
- Why did you add each layer? What problem did it solve?
- What would happen if you removed the service layer? What breaks?
- Can you test your domain logic without starting the app?
- Can you swap your data storage without changing your domain logic?
- What did the app look like before, and why is this better?

---

## Phase 4: Real Codebase

**Goal:** Apply everything you've learned to code you didn't write.

**Duration:** Ongoing

### The bridge

Before jumping into a big codebase, try this: leave your own project
alone for a week. Come back and read the code cold. Write a Forge spec
for a new feature as if someone else built this app. Run it. Review
the output.

This simulates what it feels like to work on unfamiliar code — without
the stakes.

### Step 1: Codebase orientation

When you're ready for a real codebase, spend time understanding before
touching anything:
- What does this system do? Who uses it?
- What's the architecture? What talks to what?
- Where are the tests? What do they cover?
- What are the conventions? (naming, file structure, error handling)

Use AI to help: "Read through this codebase and explain the architecture
to me."

### Step 2: Guided spec

Work with your team lead to pick a small, well-scoped feature. Co-author
the spec together. Run it through Forge. Review the output together.

The goal isn't independence yet — it's seeing how the workflow operates
on a real codebase with real constraints.

### Step 3: Solo work

Write your own specs. Get them reviewed. Run them through Forge. Ship
the results.

You're now a developer who uses AI-orchestrated development as a primary
workflow. The AI writes the code. You make the decisions.

### Checkpoint questions
- Can you navigate unfamiliar code and figure out where a feature belongs?
- How did writing specs for existing code differ from greenfield?
- What constraints did the existing architecture impose on your feature?
- What did you learn about the codebase from reading Forge's review output?

---

## Principles (revisit these often)

1. **AI is a collaborator, not an authority.** It's often wrong. Your job
   is to know when.

2. **The hard part is deciding what to build.** Coding is increasingly
   automated. Thinking clearly about requirements, tradeoffs, and edge
   cases is the skill that matters.

3. **Ship early, ship often.** A working thing you can improve beats a
   perfect thing you never finish.

4. **Specs are conversations.** The best specs come from talking through
   the problem, not sitting alone and writing.

5. **Review is where you learn.** Reading code — especially code you
   didn't write — is how you develop judgment. Don't skip review.

6. **Every error is a lesson.** When AI generates bad code, when tests
   fail, when reviews reject — those are the moments you're actually
   learning. Don't rush past them.

7. **Architecture is earned, not planned.** Add structure when the code
   demands it, not before. You'll know it's time because something will
   feel hard that shouldn't be.
