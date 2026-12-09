# User needs

This page has three layers. The **themes** are what the architecture is measured against.
The **reference scenario** is the one concrete case every proof of concept and research
report walks through. The **user stories** are the evidence behind the themes.

## Themes

Agreed at the kickoff workshop as the common ground of all collected user problems.

| ID | Theme | What it means |
|---|---|---|
| T1 | Live notifications | Something that needs the user's attention in one application reaches them while they are in another one. |
| T2 | Similar experience and up-to-date state | Every application that shows information from another one shows the same counts and states, in a comparable way. |
| T3 | Access control by the providing application | The application that owns the data decides who may see and change it. Connecting a consumer creates no second permission model. |
| T4 | No vendor lock-in | An application joins as provider or consumer by configuration, using open standards, without a plugin per pair of applications. The mechanism works whichever applications a deployment contains, and an application can be replaced or left out. |

## Reference scenario

> Jane is busy with an important chat message. A meeting is about to start. She forgets
> about it, and would like a reminder to pop up with a link to the meeting.

The workshop carried this scenario through all later steps. It stays the shared test case:
the calendar is the provider, the chat is the consumer.

## User stories

Collected at the kickoff workshop. They overlap in places, which is expected. The theme
column is a first mapping and can be corrected.

| ID | Story | Themes |
|---|---|---|
| US-01 | As an End User, I want to see on my start page everything that needs my attention today, grouped by meaning (Scheduled, Tasks, Communication, New content), regardless of which product delivers it. | T1, T2 |
| US-02 | As an End User, I want every app that shows information from other apps to show the **same** counts and states, so that a chat message I read in Element is no longer shown as unread in OX or in the Portal. | T2 |
| US-03 | When I open the portal, I can see how many unread emails or chats I have, so I know how to triage my day and it's not overwhelming. | T2 |
| US-04 | Anna is in her chat and would like to know if an email has come in. | T1 |
| US-05 | When John has been mentioned somewhere in a chat, he can see that and jump to it when it's urgent, from anywhere in the ecosystem. | T1 |
| US-06 | Anna is looking for a user to message in Department X. She wants to search for users in her chat by department. | _Unassigned, see below_ |
| US-07 | As an End User, I want to see enough of an item (sender, subject or excerpt, time) to decide whether to act now, and to switch to counts only, for example while presenting my screen. | T1, T2 |
| US-08 | During a video call somebody shares a file with me via Nextcloud. I have to go looking for it instead of just clicking on a "New file shared" notification. | T1 |
| US-09 | When I open the dashboard, I can see the next meeting that I need to jump to, so I'm not searching and I can join quickly. | T1, T2 |
| US-10 | As a Technical Administrator, I want to **plug in** a new application as provider and/or consumer **by configuration only**: I register it once (for example its metadata URL and identity client), and it works with every other compliant application, without code, without a plugin per pair of apps, and without changes in the other applications. | T4 |
| US-11 | As the Organization responsible for security and data protection, I want **changes to stay with the provider (P2)**: a consumer can change data in a provider only through actions that the provider offers and authorizes for the current user, and every change is recorded in the provider's audit log under the acting user's identity. | T3 |
| US-12 | As the Organization responsible for security and data protection, I want **authorization to stay with the provider (P1)**: connecting a consumer must not create a second, parallel permission model; who may see a mailbox, room or task is decided only by the mail, chat or task system, and withdrawing access there takes effect in every consumer. | T3 |

**Unassigned.** US-06 is about searching directory data, not about live information. It
fits none of the four themes. Whether it is in scope is a
[pending decision](decisions/README.md#pending).

## Adding a user need

The initiative is steered by the themes, not by the number of stories. A new story is
useful when it does one of two things:

1. **It sharpens an existing theme.** It shows a requirement the theme's current stories
   do not show, for example a new kind of information, a new freshness requirement or a
   new privacy constraint. Add a row to the table with the next free ID and the theme.
2. **It does not fit any theme.** Add it as unassigned and say in one sentence why it
   belongs to this initiative. Unassigned stories are discussed at the next workshop,
   where the group either widens a theme, adds one, or declares the story out of scope.

A story that repeats an existing one with a different application name does not need a
new row. Add the application to the existing story instead.

Write a story in one or two sentences: who the user is, what they are doing at that
moment, and what they need to see or do.
