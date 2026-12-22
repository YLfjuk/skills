# Lead handoff

Use this procedure when transferring active coordination from the current lead conversation to a fresh lead conversation without losing decisions, active workers, holds, or merge and release gates.

## Prepare the handoff record

Refresh live repository and review-host state, bring the durable checkpoint up to date, and place the handoff-specific context at the top of that record:

- **Standing workflow skills:** Explicitly list `lead-orchestrator` and any other active workflow skills the successor must load.
- **Repository checklists:** Any repository-specific release or verification checklists active for this effort.
- **Immediate next steps:** Concrete ordered actions waiting on the incoming lead.

## Launch the successor lead

- Launch a fresh conversation named `Lead · {scope}` when conversation titles are supported (following the naming rule in [SKILL.md](../SKILL.md)).
- Explicitly invoke `lead-orchestrator` and any other standing workflow skills in both the launch prompt and the top of the handoff record (using the target environment's explicit skill-invocation syntax when applicable).
- Pass the handoff record path, the outgoing lead's advisor handle, and instructions to complete cold-start verification before taking over.

## Cold-start verification

The incoming lead:

1. Reads the handoff record and every invoked skill (including referenced files) in full.
2. Verifies live repository and review-host state read-only without launching edits, reviews, or messages to workers yet.
3. Replies with a concise confirmation summarizing active workstreams, holds, merge or release gates, and immediate next actions, flagging any mismatch with live state.

## Takeover broadcast and role transition

Once the outgoing lead or the user confirms cold-start verification:

- The **new lead** notifies every active worker (such as implementors, review orchestrators, or QA) that it is taking over coordination and that all future reports, status updates, and escalations go only to the new lead.
- The **outgoing lead** renames itself to `Advisor · {scope}` when renaming is supported, stops all writes, launches, merges, and active coordination, and remains available strictly as an advisor.

## Advisor phase

- When the handoff record leaves a gap, the new lead batches related questions and asks the advisor before escalating to the user.
- The new lead folds every clarification or correction from the advisor back into the handoff record immediately so it stays self-contained.
- If an active worker sends a stray message to the advisor, the advisor forwards it verbatim to the new lead and reminds the worker to report only to the new lead.

## Retirement

Once the new lead has settled into active coordination and the advisor is idle with no pending questions or stray traffic, stop any leftover monitors still held by the advisor and end its assignment (closing, archiving, or leaving it idle according to the environment). If the environment cannot stop a monitor automatically, report that explicitly so the user can clean it up.
