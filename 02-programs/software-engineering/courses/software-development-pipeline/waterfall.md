---
title: "Waterfall and the cost of late feedback"
type: lecture
program: software-engineering
course: Fundamentals of the Software Development Pipeline
status: draft
created: 2026-12-27
updated: 2026-12-27
---
# Waterfall and the cost of late feedback

[Fundamentals of the Software Development Pipeline](software-development-pipeline.md) · [Software delivery](../system-administration/software-delivery.md) · [Lesson source](../../../../05-sources/sources.md#development-methods-lesson-1)

The owner supplied lesson 1 and an outline of five more lessons. The lecture date is unknown.

## Why teams used Waterfall

A single developer can write a small program, run it and correct errors. A large team must also agree on requirements and coordinate changes.
The [1968 NATO conference report](https://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF) documents problems with large software projects.

In a strict Waterfall model, the team completes each phase before it starts the next phase.

| Phase | Question | Result |
| --- | --- | --- |
| Requirements | What must the system do? | A list of agreed requirements |
| Design | How will the parts work together? | A design for the system |
| Implementation | How do we make the design work? | Code |
| Testing | Does the system meet the requirements? | Test results |
| Operation and maintenance | What must we correct after delivery? | Corrections and updates |

A stable specification helps teams coordinate hardware and software. A change to a manufactured part can require a new production run.
The lesson uses Apollo, factory software and bank messages to illustrate the cost of changes. These examples do not establish which process each team used.

## Why the cost changed

With physical media, a supplier can incur production and transport costs for each update. An online service can deliver a correction without new media.
Cloud services can also reduce the time to prepare a test system. Neither change guarantees useful feedback.
The team must still observe users and decide what to change.

## Skills for assessed work

Identify what can change. Determine when the team can check its assumptions and what it must repeat if an assumption fails.

| Example | Decision | Reason |
| --- | --- | --- |
| A device has a fixed connector. | Check the design before production. | A new connector can require a new board. |
| Users cannot find the payment button. | Test a small change with users. | A test of the payment code alone cannot show whether users can find the button. |

In the second example, a team can pass every specified test and still deliver a product that users cannot operate.
The [Agile principles](https://agilemanifesto.org/principles.html) recommend frequent delivery and a response to changes in requirements.

## Source corrections

| Lesson claim | Check |
| --- | --- |
| Testing must wait until the end. | The diagram places system testing late. Teams can review designs and test parts earlier. [Royce, 1970, figures 2 and 3](https://www.praxisframework.org/files/royce1970.pdf) describes the risk of late tests. |
| The internet made Waterfall obsolete. | Online delivery reduces some costs. A fixed hardware interface can still require early agreement. |
| Developers spent up to 40% of their time on reports and approvals. | The lesson supplies no study or sample. Do not use this number as a general estimate. |

## Recall questions

1. What problem did an agreed design solve for a large team?
2. Which cost disappears when a supplier replaces physical discs with online delivery?
3. Why can a system pass its tests and still fail users?
4. Which assumption would you check first in each example above?

Related lesson: [The test pyramid and smoke tests](test-pyramid.md).
