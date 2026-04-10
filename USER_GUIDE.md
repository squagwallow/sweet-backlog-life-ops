# sweet-backlog-life-ops — User Guide

---

## 1. Starting a Session

Open a new conversation in Claude.ai (or your preferred LLM client).
Paste or upload the contents of SCHEMA.md and AGENTS.md at session start,
or point the LLM to this repo as context.

Then say: "initiate" (or "orient", "start session", "open").

The LLM will confirm today's date, summarize your active task count,
flag any urgent items or near deadlines, and show the last changelog entry.
It will then wait for your input.

---

## 2. Trigger Phrase Reference

Natural language variants work — exact phrases are not required.

| Trigger          | What it does                                               |
|------------------|------------------------------------------------------------|
| initiate         | Opens session, shows state summary, awaits input           |
| intake dump      | Process a batch of updates and new items, confirm and write|
| snapshot         | Show the next 3-5 most actionable tasks                    |
| full map         | Show all tasks grouped by domain                           |
| focus [ID]       | Show full detail for one or more tasks                     |
| complete [ID]    | Mark a task done, handle archiving or recurrence           |
| defer [ID]       | Move a task to WARM or FROZEN                              |
| reprioritize     | Change priority on one or more tasks                       |

---

## 3. Reading a Confirmation Diff

Before any write, the LLM presents a diff like:

  Today: 2026-04-10

  Interpreted your message as:
  • NEW → A02 Enroll for summer classes | Academic | ACTIVE | high |
    friction: medium [inferred] | deadline: none
  • UPDATE → F01 progress note appended | Finance

  2 changes pending — confirm? (correct anything above first)

**UPDATE** — modifying an existing task (note, status, priority, etc.)
**NEW** — creating a new task file
**AMBIGUOUS** — the LLM is not sure if this is an update or a new item;
it will ask before proceeding

To correct something: reply with the correction before saying "confirm."
Example: "friction should be high, not medium — then confirm."

**[inferred]** means the LLM derived that value from context, not from
your explicit words. Review inferred values and correct if wrong.
Nothing is written until you say confirm (or an equivalent like "yes", "go ahead").

---

## 4. How IDs Work

Format: [D##] where D is the domain letter and ## is a two-digit sequence.
Examples: F01, A03, H12

Domain letters are assigned by first-letter logic (see Domain Registry in
SCHEMA.md). If there is a collision, the next stable non-colliding letter
is used. All assignments are documented and permanent.

IDs never change and are never reassigned. If a task is archived, its ID
is retired.

You can reference IDs directly in conversation: "focus F01" or
"complete F01 and F02" or "defer everything related to my car."

Subtask IDs: [D##-1], [D##-2] etc. Created as needed, same rules apply.

---

## 5. Priority and Urgency

Four levels: low / normal / high / urgent

**urgent** is distinct from high. It means the task is deadline-implied
even if no specific deadline is listed.

- If a task is urgent and has a deadline, the deadline is the urgency anchor.
- If a task is urgent with no deadline, it surfaces as:
  "marked urgent — no deadline listed."
  The LLM will never fabricate a due date.

Use urgent sparingly. It has display weight: urgent tasks always surface
first in any output block.

---

## 6. Friction Field

Friction captures how effortful or initiating-difficult a task is.
Low = quick/easy. Medium = moderate effort. High = complex, multi-step,
or psychologically effortful.

The LLM infers friction from context when possible and offers the
inference for confirmation. You can override it at any time.

In a snapshot, you can ask: "what's low friction?" or "I only have
20 minutes, what can I do?" — the LLM will filter and surface
low-friction tasks first regardless of priority tier.

---

## 7. Recurring Tasks

If a task has recurs: set (weekly, monthly, annually, or other),
completing it does NOT archive it.

On completion: the deadline resets to the next recurrence interval
and the task stays ACTIVE.

To actually archive a recurring task, say explicitly:
"archive [ID]" or "I want to permanently close [ID]."

---

## 8. Blocking

A task can block others via the blocks: field.
The blocked task has a corresponding blocked_by: entry.
Both fields are kept in sync.

When you complete a task that blocks others, the LLM will flag each
newly unblocked task and ask if you want to surface it.

When a blocking task is archived, its blocks: entries go dormant.
No live blocking checks run against archived tasks.

---

## 9. Display Modes

**RICH** (default): self-contained HTML artifacts with color-coded
left borders (crimson for urgent, steel blue for high), stat headers,
and task cards. Designed for Claude.ai's artifact rendering.

**BASIC**: plain text, no HTML. Works in any LLM client.
Format: status block headers in caps, one line per task,
inline meta separated by dots.

To switch: say "switch to basic" or "basic mode" at any point.
No confirmation needed. Takes effect immediately for the session.
To switch back: say "rich mode."

If output looks garbled, switch to basic mode.

---

## 10. Worked Example: Intake Dump Start to Finish

You say:
"I need to apply for my internship on a portal called Tevera —
this feels urgent. I also need to create a more robust system
for tracking my internship hours."

LLM responds:
"This sounds like an intake dump — want me to run that protocol?"

You say: "yes"

LLM outputs:

  Today: 2026-04-10

  Interpreted your message as:
  • NEW → I02 Apply on Tevera portal | Internship | ACTIVE | urgent |
    friction: medium [inferred] | deadline: none
    (marked urgent — no deadline listed)
  • NEW → I03 Build internship hours tracking system | Internship |
    ACTIVE | normal | friction: high [inferred] | deadline: none

  2 changes pending — confirm? (correct anything above first)

You say: "friction on I02 should be low — then confirm"

LLM writes both tasks, updates INDEX.md, appends CHANGELOG.md.

---

## 11. Worked Example: Snapshot with Friction Query

You say:
"I have a couple hours free but I'm not feeling up to anything
heavy. What's low friction I can knock out?"

LLM responds (BASIC mode example):

  Today: 2026-04-10 — snapshot (low friction filter active)

  LOW FRICTION — surface first
  I01 Log internship hours to timesheet · normal · friction: low
  P01 Research dentists and schedule appointment · low · friction: low

  URGENT (medium friction — flagged regardless)
  I02 Apply on Tevera portal · urgent · no deadline listed

  Paper (A01) is on your list with a deadline in 3 weeks —
  friction: high, skipped per your filter.

No editorializing. No writes. Awaits your next input.
