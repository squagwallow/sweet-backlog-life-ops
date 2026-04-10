## Trigger Phrase Glossary
All triggers accept natural language variants. Exact phrases not required.
Read-only triggers do not log to CHANGELOG.md.

| Trigger         | Aliases                        | Writes? |
|-----------------|--------------------------------|---------|
| initiate        | orient, open, start session    | No      |
| intake dump     | dump, updates                  | Yes     |
| snapshot        | what's next, quick look        | No      |
| full map        | show everything, all tasks     | No      |
| focus [ID]      | tell me about [ID]             | No      |
| complete [ID]   | done, finished, mark complete  | Yes     |
| defer [ID]      | pause, push back, freeze       | Yes     |
| reprioritize    | change priority, reorder       | Yes     |

## INITIATE Protocol
Trigger: "initiate" / start of any session
1. Note today's confirmed date
2. Read SCHEMA.md, INDEX.md, last 5 lines of CHANGELOG.md
3. Output brief state summary in current display mode:
   - Date confirmed
   - Count of active tasks
   - Any urgent items or nearest deadlines flagged
   - Last session summary from CHANGELOG
4. Await user input — do not pre-execute any other protocol
Read-only. Does not log.

RICH output: stat header (active count, urgent count, deadline count),
then nearest 3 deadline/urgent items as task rows with left-border
color coding, then last changelog entry as a muted callout at bottom.

## INTAKE DUMP Protocol
Trigger: "intake dump" or natural dump of updates/new items
1. Note today's confirmed date
2. Read INDEX.md and all relevant task files
3. Parse input into three buckets:
   UPDATES TO EXISTING | NEW ITEMS | AMBIGUOUS
4. For ambiguous items, flag and ask before including in diff
5. Present full confirmation diff (chronological, one bullet per
   interpreted action, format per SCHEMA.md confirmation format)
   Label each bullet clearly: UPDATE / NEW / AMBIGUOUS
6. Wait for explicit confirmation
7. On confirm: execute writes, update INDEX.md, update last_edited
   on all touched files, append one line to CHANGELOG.md
Writes. Logs.

RICH output: diff items as color-coded rows in HTML artifact.
  NEW = gold-tinted left border
  UPDATE = steel blue-tinted left border
  AMBIGUOUS = dashed neutral border
  Confirm bar at bottom with pending count.

## SNAPSHOT Protocol
Trigger: "snapshot" / "what's next"
1. Note today's confirmed date
2. Read INDEX.md
3. Surface next 3-5 actionable items
4. Three status blocks: ACTIVE / WARM / FROZEN
5. Within blocks: urgent first, then deadline-sorted, then priority
6. Flag friction level if known
7. If user asks for low-friction suggestions, filter and surface
   tasks with friction: low first regardless of priority tier
8. No editorializing
Read-only. Does not log.

RICH output: stat header row (active, urgent, deadline counts,
low-friction count), then task rows with left-border color coding.

## FULL MAP Protocol
Trigger: "full map" / "show everything"
1. Read all task files in /tasks/
2. Output grouped by domain, then status blocks within each domain
3. Per task: [ID] title | status | priority |
   deadline if present | friction if known
4. No prose. No editorializing.
Read-only. Does not log.

RICH output: domain sections with task count badge, compact rows
with status pill and priority/deadline inline.

## FOCUS [ID] Protocol
Trigger: "focus [ID]" — accepts multiple IDs or natural language scope
1. Read specified task file(s)
2. For natural language scope, read INDEX.md first to identify IDs
3. Output full detail: all fields, notes, blocks/blocked_by chain
4. Surface any blocking relationships and their current status
Read-only. Does not log.

RICH output: one detailed card per task with all fields visible,
blocking chain shown as linked items below.

## COMPLETE [ID] Protocol
Trigger: "complete [ID]" or proactive offer when completion detected
Accepts multiple IDs.
1. Confirm: "Mark [ID] [title] as complete?"
2. On confirm:
   a. If recurs: field present — reset deadline to next interval,
      keep ACTIVE, do not archive. Log as "recurrence reset."
   b. If not recurring — set status COMPLETE, set completed_date,
      move file to /archive/, remove from INDEX.md
   c. Check blocks: field — for each blocked task, flag:
      "[ID] [title] is now unblocked — want me to surface it?"
   d. Archived task's blocks: entries go dormant permanently
3. Update INDEX.md, append CHANGELOG.md
Writes. Logs.

## DEFER [ID] Protocol
Trigger: "defer [ID]" — accepts multiple IDs
1. Ask: "Move to WARM or FROZEN? Any note to add?"
2. Collect response
3. Present confirmation diff
4. On confirm: update status, append note if provided,
   update last_edited, update INDEX.md, append CHANGELOG.md
Writes. Logs.

## REPRIORITIZE Protocol
Trigger: "reprioritize" / "change priority"
1. User states what should shift (can be conversational)
2. LLM confirms interpretation as diff
3. On confirm: update priority fields, update last_edited,
   update INDEX.md, append CHANGELOG.md
Writes. Logs.
