---
name: jira-ticket
description: Write or create Jira tickets (stories, tasks, bugs) in my ticket format, a repo-tagged active-voice title, brief context and acceptance criteria, with dependencies between them linked. Use whenever writing a ticket's summary or description, including ticket files in a plan.
---

# Jira ticket

Every ticket uses this format:

```
[<repo name>] <title in active voice>

<brief context and why this ticket is needed>

## Acceptance criteria:
- <ac_1>
- <ac_2>
- ...
```

The first line is the ticket's summary. Everything after it is the description.

## Title

- `<repo name>` is the repository the work lands in, as named on GitHub, for example `[bce-mcp]` or `[infrastructure-as-code]`.
- Write the title as an imperative action: "Grant the eval service principal write access to the eval set schema", not "Eval set permissions".
- Work that touches two repos is two tickets, one per repo.

## Context

Two short paragraphs at most:

- What is true today, and why that's a problem.
- What this ticket changes, at the level of outcomes.
- A link to the PR, design doc or Slack thread when one exists.

## Acceptance criteria

- Each criterion is a functional outcome someone could check, not a step to perform.
- Name exactly what a person sees or types: the command, metric, tag, dataset, schema, principal or behaviour.
- Don't name a file, directory, function or class, unless moving or renaming it is the work, as in a refactor.
- Write each criterion so that two people would meet it with the same visible result. If they could differ, it is too vague. If it can be met in only one way in the code, it is too prescriptive.
- State a decision made while planning that the work can't rederive, such as a chosen name.
- Keep the heading exactly `## Acceptance criteria:`.

## Stands alone

A teammate reads the ticket with none of the conversation or tooling that produced it.

- Never mention how the ticket was planned or will be run: no Flow, plan, planning thread or "as discussed".
- Name another ticket by its key, or by what it does when it has no key yet. Never "the other ticket in this epic".
- Define a term coined while planning where it first appears.

## Keep it short

- The context never restates the acceptance criteria.
- One criterion for each outcome. Merge two that check the same thing.
- When another ticket defines something, name that ticket. Don't repeat its criteria.
- Leave out history the reader doesn't need to do the work.
- No implementation detail: where a change goes and how it is made belong in the code and the PR.
- Don't restate the blockers. The ticket's links show them.

## Manual work

When the work is done by hand and has no PR, say so in the context, say what access it needs, and give the exact commands in a code block.

## Creating it in Jira

1. Read the epic or parent first to get the project key and to confirm it exists.
2. Default the issue type to Story unless the user names another.
3. Set the parent to the epic, and pass the description as Markdown.
4. Read one created ticket back to confirm the parent was set.
5. Link the dependencies, as below.
6. Reply with each ticket's key, linked, and its title, and the links you made.

## Linking dependencies

When one ticket can't start or merge until another lands, link them in Jira. Use the `Blocks` link type, with the ticket that has to land first as the blocker: "DATA-2612 blocks DATA-2613". Check the project's link types first, and use the closest match if `Blocks` doesn't exist.

Link only real ordering constraints. Tickets that are merely related, or that share an epic, need no link. When a new ticket depends on an existing one, link to the existing ticket too.
