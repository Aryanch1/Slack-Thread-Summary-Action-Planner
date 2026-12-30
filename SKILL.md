---
name: Slack Thread Summary Action Planner
description: "Summarizes a long chat thread into decisions, actions with owners, and unresolved disagreements, without flattening dissent. Trigger with /slack-thread-summary-action-planner, or in plain words such as use Slack Thread Summary Action Planner for this. Help trigger: /slack-thread-summary-action-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Slack Thread Summary Action Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Summarizes a long chat thread into decisions, actions with owners, and unresolved disagreements, without flattening dissent.

## How to trigger this skill

**Command style**

- `/slack-thread-summary-action-planner`
- `/slack-thread-summary-action-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Slack Thread Summary Action Planner for this"
- "Summarizes a long chat thread into decisions, actions with owners, and unresolved disagreements, without flattening dissent."
- "Run /slack-thread-summary-action-planner on my details"

**Help style** - hear what this skill does without running it:

- `/slack-thread-summary-action-planner help`
- "What does /slack-thread-summary-action-planner do?"
- "What does this skill do?"
- "Explain the Slack Thread Summary Action Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the thread text or export
2. participants and their roles
3. what decision the thread was meant to reach

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pull decisions and actions with the exact owner named in thread.
2. Preserve disagreements as stated positions, not a false consensus.
3. List questions nobody answered and who they were asked of.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SLACK THREAD SUMMARY ACTION PLANNER RESULT
Decisions: <...>
Actions: <...>
Dissent preserved: <...>
Unanswered: <...>
```

## Honesty rules

- Never manufacture consensus from a thread; dissent and silence are reported as they are.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Long Slack thread on release freeze, two engineers opposed, support question unanswered.

Output:

```
SLACK THREAD SUMMARY ACTION PLANNER RESULT
Decisions: Team agreed to freeze features Friday; release notes owner is Dana.
Actions: Dana drafts notes Wednesday; Lee verifies migration script.
Dissent preserved: Two engineers still oppose the freeze timing; reasons recorded.
Unanswered: Question to support about customer notice remains unanswered.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
