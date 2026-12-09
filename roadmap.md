# Roadmap

The roadmap is a sequence of stages, not a calendar. A stage ends when its exit criteria
are met. Only the current stage has owners and work items.

_Last updated: 9 December 2026_

## Stages

| # | Stage | State | Exit criteria |
|---|---|---|---|
| 1 | **Kickoff** | Done | Shared view of the problem, an option space, a minimal data model and a plan. |
| 2 | **Explore** | **In progress** | Three decentralized proof-of-concept reports and three research reports are filed. |
| 3 | **Converge** | Next | The second workshop has compared the options, chosen an architecture direction and agreed contract version 0.2. |
| 4 | **Interoperate** | Later | All three applications exchange data according to the contract. The reference scenario works across vendors. |
| 5 | **Harden** | Later | Themes T2, T3 and T4 are covered: consistent state, access control by the provider, plug-in by configuration. Contract version 1.0. |
| 6 | **Adopt** | Later | The mechanism is part of the products and of openDesk. |

Stages 3 to 6 are a proposal and are confirmed or reshaped at the second workshop.

**Parked:** a proof of concept for a dedicated central service. It received 2 votes and is
taken up again if the second workshop decides for a central component.

## Goals set at the kickoff

| Goal | Definition | State |
|---|---|---|
| Minimum satisfactory | A shared architecture draft, a shared data model and protocol, a short list of open standards to work with, and some form of contract document. | Largely reached, see below. |
| Pragmatic | Each application implements the protocol, with two proofs of concept in different architectures and all three applications working together. | Not reached. It is now the target of stages 2 to 4. |

State of the minimum goal in detail:

| Part | State |
|---|---|
| Architecture draft | Direction chosen: decentralized first, with the door open to a central component. |
| Data model | Agreed, [contract](contract.md) version 0.1. |
| Protocol | Open. Webhooks are favoured, the details are not defined. |
| Short list of open standards | Matrix, Mercure and Activity Streams, under research. |
| Contract document | [contract.md](contract.md). |

## Who does what now

Everything in this table is due for the second workshop, which is planned about a month
after the kickoff. The date is not set yet.

| Work item | Who | Deliverable | State |
|---|---|---|---|
| Decentralized proof of concept | Univention | [pocs/univention.md](pocs/univention.md) | Confirmed |
| Decentralized proof of concept | Open-Xchange | [pocs/open-xchange.md](pocs/open-xchange.md) | Confirmed |
| Decentralized proof of concept | Element | [pocs/element.md](pocs/element.md) | Confirmed |
| Research report: Matrix | Jaime (Univention) | [research/matrix.md](research/matrix.md) | Confirmed |
| Research report: Mercure | Viktor (Open-Xchange) | [research/mercure.md](research/mercure.md) | Confirmed |
| Research report: Activity Streams | Will (Element) | [research/activity-streams.md](research/activity-streams.md) | Confirmed |
| Coordination, and facilitation of the second workshop | Aviya (Univention) | Agenda and date | In progress |

Each organisation decides for itself who works on its proof of concept. What the others
need to know is the state:

| State | Meaning |
|---|---|
| Not confirmed | Nobody has confirmed yet that they take the item on. |
| Confirmed | The item is taken on. Capacity for it has not yet been allocated in the organisation. |
| Capacity allocated | The organisation has allocated capacity for the item. Work can start. |
| In progress | Work is under way. |
| Ready | The report is filled in and ready for the workshop. |
| Blocked | Work cannot continue. Contact the other organisations as soon as possible, and say here what is blocking. |

Please keep your own row up to date, and link the issue or merge request in your
application's repository from your report.

## Log

Newest first. One line per notable event, with a link.

- 2026-12-04: [Kickoff workshop](meetings/2026-12-04-kickoff-workshop.md). Stage 1 done, stage 2 started.
