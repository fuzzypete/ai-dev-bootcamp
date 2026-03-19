# AI-Assisted Development Bootcamp

A self-paced guide from "I've never built anything" to shipping features on a
production codebase. Every phase produces something real.

---

## How this works

You're going to build things — not read about building things. AI is your
partner throughout. The skills you're learning aren't "how to code" — they're
"how to think clearly enough that AI can code for you, and how to tell when
it's wrong."

Each phase has a goal, a deliverable, and a checkpoint. Don't move on until
the checkpoint feels solid. There's no rush.

---

## Phase 1: Discovery & First Build

**Goal:** Ship something you actually care about.

**Duration:** 2-3 weeks

### Step 1: Find your project
Start with `00-discovery-prompt.md`. Have the conversation. Pick the project.

### Step 2: Set up your environment
Have Claude walk you through:
- Installing your tools (VS Code, git, whatever the project needs)
- Creating a GitHub account and repo
- Basic terminal/command line usage

Don't try to learn everything. Learn just enough to start. Ask the AI
"what's the minimum I need to get started?" and trust the answer.

### Step 3: Build with Claude Code
This is where it gets fun. Open Claude Code in your project directory and
start building. Talk to it like a collaborator:
- "I want the app to do X. Where do I start?"
- "This isn't working. Here's what I see: [error]. What's wrong?"
- "I don't understand what this code does. Explain it to me."

Things you'll learn by doing (not by studying):
- **Git** — because Claude commits code and you need to understand what changed
- **Testing** — because Claude writes tests and you'll see them pass and fail
- **Debugging** — because AI code has bugs and you'll need to figure out why
- **Reading code** — because you need to understand what Claude wrote before
  you can tell it what to change

### Step 4: Ship it
Deploy your project somewhere real:
- A website on Vercel/Netlify
- A bot running on a server
- A CLI tool others can install
- An app in a store

It doesn't have to be perfect. It has to be live and working.

### Checkpoint
- [ ] You have a working project that you built with AI help
- [ ] It's in a git repo with meaningful commit history
- [ ] It's deployed/accessible somewhere
- [ ] You can explain what it does and how it works at a high level
- [ ] You can open Claude Code and make a change confidently

---

## Phase 2: Thinking Before Building

**Goal:** Learn that the hard part is deciding *what* to build, not building it.

**Duration:** 2-3 weeks

### The shift
In phase 1, you talked to AI and it built things. That works for small projects.
For anything bigger, you need to think first — and AI is great at helping you
think.

### Step 1: Add a feature to your project
Pick something meaningful — not a tweak, a real feature. Something that makes
you nervous because you're not sure how to do it.

Before you write any code, have a conversation with Claude:
- "I want to add [feature]. Help me think through the design."
- "What are the tradeoffs? What could go wrong?"
- "What should the acceptance criteria be — how do I know when it's done?"

Write down what you agree on. This is a **spec** — a clear description of what
to build and how to know it's working. It doesn't have to be fancy. A few
paragraphs with bullet points is fine.

### Step 2: Build from the spec
Now give the spec to Claude Code and let it build. Notice the difference:
- AI produces better code when you've thought through the requirements first
- You catch problems earlier because you defined "done" before starting
- You can evaluate the result against your criteria instead of just vibing

### Step 3: Review what AI built
This is the most important skill in AI-assisted development: **critical review.**

Read through what Claude wrote. Ask yourself:
- Does this actually satisfy every acceptance criterion?
- Did it make assumptions I didn't specify?
- Are there edge cases it missed?
- Do the tests actually test the right things?

Ask Claude to explain its choices. Push back when something feels wrong. The AI
is a collaborator, not an authority.

### Step 4: Do it again
Add another feature. Same process: think → spec → build → review.

The second time is faster. The third time you start to develop instincts about
what makes a good spec and what makes a bad one.

### Checkpoint
- [ ] You've added 2-3 features using the spec-first workflow
- [ ] You can write a clear spec with acceptance criteria before coding starts
- [ ] You can critically review AI-generated code and catch issues
- [ ] You understand the difference between "it works" and "it's correct"

---

## Phase 3: The Forge

**Goal:** Experience professional-grade AI-orchestrated development.

**Duration:** 2-3 weeks

### What changes
Up to now, you've been the orchestrator — you write the spec, you run the AI,
you review the output. TheForge automates that pipeline:

**Spec → Plan → Dev → Test → Review → Ship**

The coordinator is deterministic Python code. It doesn't use AI to make process
decisions. AI writes code and writes reviews. The coordinator validates
boundaries mechanically.

### Step 1: Set up TheForge on a new project
Start a new project — something slightly more structured. An API with a
database, a web app with authentication, a CLI tool with configuration.
Something with enough surface area that you can't hold it all in your head.

```bash
pip install theforge
cd your-project
forge init
```

Configure `forge.yaml`. Understand what each section controls:
- `profiles` — which AI models do what (dev, review, planning)
- `validation` — how to tell if the code works (test command)
- `retry` — how many attempts before giving up

### Step 2: Write a spec, run forge
Write a spec for a feature. Use the format you've been practicing — clear
description, acceptance criteria, testable.

```bash
forge run specs/my-feature.md --verbose
```

Watch the pipeline:
1. **Preflight** — AI assesses complexity and checks if the spec makes sense
2. **Plan** — AI writes an implementation plan
3. **Plan Review** — another AI reviews the plan
4. **Dev** — AI implements the feature
5. **Validate** — tests run
6. **Review** — AI(s) review the code against the spec

Read the log. Read the audit file. Understand why the coordinator made each
decision.

### Step 3: Experience the review cycle
When a review comes back with REQUEST_CHANGES, watch what happens:
- The dev agent gets the findings
- It fixes the issues
- Tests run again
- Review runs again

Sometimes this takes 1 cycle. Sometimes 3. Understanding why reviews fail and
how the dev agent responds teaches you more about code quality than any book.

### Step 4: Multi-model review
Configure multiple reviewers. Different models catch different things:
- One model is thorough and conservative
- Another is fast and catches patterns

Watch how their findings get merged. Notice where they agree and where they
diverge.

### Step 5: Write specs for your own project
Go back to your main project from phases 1-2. Write forge specs for new
features. Run them. Compare the output quality to what you got doing it
manually.

### Checkpoint
- [ ] You can configure forge.yaml for a project
- [ ] You've run 3+ specs through the full pipeline
- [ ] You can read audit output and understand what happened
- [ ] You understand the review cycle and what makes reviews pass/fail
- [ ] You can write specs that produce good results on the first try (mostly)
- [ ] You've experienced multi-model review

---

## Phase 4: Enterprise Development

**Goal:** Work on a production codebase using professional development patterns.

**Duration:** Ongoing

### The context shift
Your own projects are small enough that one person can understand everything.
Production codebases aren't. You need new skills:
- Reading code you didn't write
- Understanding architecture decisions and their constraints
- Working within existing patterns instead of inventing new ones
- Writing specs that account for existing code, not greenfield

### Step 1: Codebase orientation
Before touching anything, spend time understanding:
- What does this system do? Who uses it?
- What's the architecture? What talks to what?
- Where are the tests? What do they cover?
- What are the conventions? (naming, file structure, error handling)

Use AI to help: "Read through this codebase and explain the architecture to me."

### Step 2: Your first guided spec
Work with your team lead to pick a small, well-scoped feature. Co-author the
spec together. Run it through forge. Review the output together.

The goal isn't independence yet — it's seeing how the spec-to-ship workflow
operates on a real codebase with real constraints.

### Step 3: Solo specs
Write your own specs. Get them reviewed by humans and AI. Run them through
forge. Ship the results.

You're now a developer who uses AI-orchestrated development as a primary
workflow. The AI writes the code. You make the decisions.

### Checkpoint
- [ ] You can navigate an unfamiliar codebase with AI assistance
- [ ] You've shipped features on a production codebase via forge
- [ ] You can write specs that account for existing architecture
- [ ] You can review AI-generated code in the context of a larger system
- [ ] Other developers trust your specs and your reviews

---

## Principles (revisit these often)

1. **AI is a collaborator, not an authority.** It's often wrong. Your job is to
   know when.

2. **The hard part is deciding what to build.** Coding is increasingly
   automated. Thinking clearly about requirements, tradeoffs, and edge cases
   is the skill that matters.

3. **Ship early, ship often.** A working thing you can improve beats a perfect
   thing you never finish.

4. **Specs are conversations.** The best specs come from talking through the
   problem with AI (or humans), not from sitting alone and writing.

5. **Review is where you learn.** Reading code — especially code you didn't
   write — is how you develop judgment. Don't skip review, even when it passes.

6. **Every error is a lesson.** When AI generates bad code, when tests fail,
   when reviews reject — those are the moments you're actually learning. Don't
   rush past them.
