# Mentor Guide

Notes for parents, leads, or anyone guiding a learner through this
bootcamp.

---

## Your job

You're not teaching. You're keeping the learner in the zone where
they're challenged but not stuck. The AI does the teaching. You manage
scope, momentum, and morale.

---

## Core rules

**If the learner stalls, reduce scope — not expectations.**

Don't say "it's okay, skip that part." Say "let's make that part
smaller." The goal stays the same; the step gets shorter. A learner who
ships a tiny thing feels capable. A learner who skips a thing feels like
they failed.

**Prefer shipping a toy over planning a platform.**

A working single-file app that does one thing beats a beautifully
architected project that doesn't run yet. Momentum comes from seeing
things work. Architecture can come later — that's literally Phase 3.

**Ask for explanation before asking for more features.**

"What does this code do?" is more valuable than "now add X." If the
learner can't explain what they have, adding more will just create
confusion. Understanding is the prerequisite for growth.

**Keep every task within one visible win.**

A task should be completable in one sitting and produce a visible
result — a new output, a passing test, a working feature. If a task
doesn't have a visible win, break it up until it does.

**If they want to pivot projects, let them.**

The skills transfer. The excitement doesn't. Week 3 of basketball stats
might feel boring. Week 1 of a guitar practice tracker is exciting
again. The build loop is the same. Let them switch and keep the
momentum.

---

## Good first project rubric

When helping evaluate project ideas, check for:

- **Tied to an interest** — they'll need this motivation in week 3
- **Visible output** — something you can see, not just a return value
- **Simple inputs** — text, a number, a name — not file uploads or
  complex forms
- **Testable behavior** — you can write a test that says "given X,
  expect Y"
- **Easy next step** — after the tiny version works, there's an obvious
  feature to add

If a project idea fails any of these, help them reshape it, don't
reject it.

---

## When to intervene

**They're stuck on setup.**
Jump in. Environment setup is not where learning happens. Pair with them,
or do it yourself while they watch. Get to the building part fast.

**They're frustrated with AI output.**
Ask: "What did you expect it to do? What did it actually do?" That
reframe turns frustration into debugging, which is the skill.

**They want to add everything at once.**
Write it down on a "later" list. Validate the ambition ("that's a great
idea"), then redirect to the current scope. The list becomes their Phase
3 feature backlog.

**They're bored.**
Either the project lost its spark (let them pivot) or the tasks are too
easy (jump ahead — the phases are guidelines, not gates).

**They're copying AI output without understanding it.**
Stop and ask them to explain it. Not to you — to the AI. "Tell the AI
what this function does in your own words." If they can't, that's the
learning moment.

---

## Checkpoint conversations

After each phase, have a conversation — not a quiz. Use the checkpoint
questions from the bootcamp guide as starting points, but let it be
natural.

The most important questions across all phases:

- **What did you build?** (Can they demo it?)
- **What did the AI get wrong?** (Are they evaluating, not just
  accepting?)
- **Why is the code structured this way?** (Do they understand the
  shape, even if they didn't write it?)
- **What would you do differently next time?** (Are they developing
  judgment?)

If they can answer these, they're learning. The specific code doesn't
matter.

---

## Common mistakes mentors make

**Over-explaining before they've experienced the problem.**
Don't teach "separation of concerns" in week 1. Let them feel the pain
of a messy file first. Phase 3 exists for a reason.

**Insisting on "proper" tools too early.**
VS Code with no extensions is fine. A single Python file is fine. A
test that uses `assert` instead of pytest is fine. Upgrade tools when
the learner hits a limit, not before.

**Comparing their pace to yours.**
They're learning the concept of functions while also learning git while
also learning to talk to AI. That's three skills at once. It's slow.
That's fine.

**Fixing things for them instead of guiding them to fix it.**
The exception is environment setup (fix that for them). Everything else:
ask questions that lead them to the answer. "What does the error message
say?" is almost always the right first response.
