# Information exchange between openDesk apps

A joint initiative of Univention, Open-Xchange and Element to agree on a shared way for
the applications in openDesk to expose live information to each other.

This repository is the common place for the initiative's documentation: the problem, the
user needs, the architecture options, the shared contract, the decisions and the progress.
The implementation happens in each application's own repository, and those are not all on
the same git platform. This repository only links or refers to that work and does not replace it.

## The problem in short

openDesk bundles independent open source applications (mail, calendar, chat, identity and
access management, document editing and more) into one office suite. The applications
share a visual style, but they remain separate web applications. The portal is an entry
point, and a user who opens an application leaves the portal. Each application renders
its own navigation.

Because nothing runs across all applications, a feature such as "remind me of a meeting
that is about to start while I am busy in the chat" has no obvious home. Each pair of
applications would need its own integration. The initiative looks for one shared
mechanism instead.

More detail: [problem.md](problem.md).

## Where we are

**Stage 2 of the [roadmap](roadmap.md): Explore.** After the
[kickoff workshop](meetings/2026-12-04-kickoff-workshop.md) on 4 December 2026, each team
builds a decentralized proof of concept against the [shared contract](contract.md), and
three people research existing solutions. The results are compared at the second workshop.

Who does what is listed in the [roadmap](roadmap.md#who-does-what-now).

## If you are building a proof of concept

Read [contract.md](contract.md) first. It states what all three teams agreed on, what is
still open, and how to handle anything the contract does not cover. Then fill in your
report in [pocs/](pocs/).

## If you are researching an existing solution

Your report file is already in [research/](research/). All three reports have the same
sections so that they can be compared side by side. Please just fulfill it.

## If you want to bring in a user need (PMs thats you!)

See [user-needs.md](user-needs.md#adding-a-user-need).

## What is where

| Path | Content | Kind |
|---|---|---|
| [problem.md](problem.md) | Why this is needed and what makes it hard | Living |
| [user-needs.md](user-needs.md) | The themes, the reference scenario and the user stories behind them | Living |
| [architecture.md](architecture.md) | The option space, the vote and the comparison table | Living |
| [concepts/](concepts/) | Undecided concepts: sequence diagrams of the reference scenario, one per architecture option | Undecided |
| [contract.md](contract.md) | The shared agreement every proof of concept follows | Versioned |
| [roadmap.md](roadmap.md) | Stages, who does what, and the progress log | Living |
| [decisions/](decisions/) | The register of decisions made and decisions pending | Record |
| [research/](research/) | One report per existing solution | Report |
| [pocs/](pocs/) | One report per proof of concept | Report |
| [meetings/](meetings/) | One file per workshop or meeting | Record |

Living pages describe the current state and are edited as it changes. Records are written
once and not rewritten later. If a later meeting overturns something, add a new record and
update the living pages.

## Participants

| Organisation | Role in openDesk | People |
|---|---|---|
| Univention | Portal, identity and access management (Nubus) | Ingo (PM), Aviya (coordination), Jaime |
| Open-Xchange | Mail, calendar, contacts (OX App Suite) | Viktor |
| Element | Chat | Danielle (PM), Will |
