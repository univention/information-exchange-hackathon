# Architecture

The options the group looked at, where each one stands, and how they are compared at the
next workshop. What the proofs of concept must follow is in
[contract.md](contract.md).

## Terms

| Term | Meaning |
|---|---|
| Provider | The application that owns a piece of information and offers it to others. |
| Consumer | An application that shows information from a provider. |
| Decentralized | Applications talk to each other directly, without a component in between. |
| Dedicated service | A central server, built by the initiative, that all applications talk to. |
| Existing solution | A central component based on an existing standard or product. |

## Option space

The workshop found two axes. Every combination is a possible architecture, nine in total.

| | Polling (REST API) | Push (webhooks, SSE) | WebSockets |
|---|---|---|---|
| **Decentralized** (app to app) | [sketch](concepts/sequence/decentralized/polling.mmd) | [sketch](concepts/sequence/decentralized/webhooks.mmd), **favoured for the proofs of concept** | [sketch](concepts/sequence/decentralized/websockets.mmd) |
| **Dedicated service** (self-implemented) | [sketch](concepts/sequence/dedicated-service/polling.mmd) | [sketch](concepts/sequence/dedicated-service/webhooks.mmd) | [sketch](concepts/sequence/dedicated-service/websockets.mmd) |
| **Existing solution** (Matrix, Mercure, Activity Streams) | | | |

For Matrix there is one [sketch](concepts/sequence/matrix/matrix.mmd) that is not tied to
a single transport.

**The linked sequence diagrams are undecided concepts, not agreements.** They come from
the evaluation of the ideas at the kickoff workshop and walk the
[reference scenario](user-needs.md#reference-scenario) through one option each. They show
mechanisms the [contract](contract.md) does not cover. See
[concepts/](concepts/README.md) for what is and is not agreed.

## Where each option stands

After a research breakout and a presentation of the findings, the group voted per approach
on whether to drop it, research it further or try a proof of concept.

| Approach | Vote | Outcome | Owner |
|---|---|---|---|
| Decentralized | 4 votes for a proof of concept | Proof of concept per team, now | Each team, see [pocs/](pocs/) |
| Dedicated service | 2 votes for a proof of concept | Proof of concept parked | Nobody for now |
| Matrix | Research further | [Research report](research/matrix.md) | Jaime (Univention) |
| Mercure | Research further | [Research report](research/mercure.md) | Viktor (Open-Xchange) |
| Activity Streams | Research further | [Research report](research/activity-streams.md) | Will (Element) |

Mercure and Activity Streams were not covered in the breakout, so their reports start from
scratch.

## Current direction

Each team builds a decentralized proof of concept that follows the shared data model.
Webhooks were the most convincing transport when the group looked at the options, and are
the most likely choice. The proofs of concept must leave the door open for a centralizing
component to be added later, whether that is a dedicated service or an existing solution.

## Findings from the breakout

The main points per approach. The full notes are in the
[workshop record](meetings/2026-12-04-kickoff-workshop.md#5-research-breakout).

| Approach | In its favour | Against it | Still open |
|---|---|---|---|
| Decentralized | Works with or without a central service. Each company maintains its own code. | Polling, if chosen, has to be optimised in each consumer. The trust boundaries between the applications are unclear. | Versioning of protocol and API. Which transport. |
| Dedicated service | Can abstract complexity, simplify provider configuration, cache centrally and make discovery unnecessary. | Somebody has to own, maintain and extend it. It may turn out to be redundant. | Token exchange per application, filtering, initialization after an offline period, state and scaling. |
| Matrix | Already deployed, vendor agnostic, backed by a foundation, designed to scale, with retries built in. | Providers must keep per-user data in sync with it. Tokens cannot be passed through a room. Requests cannot be started from the consumer. | Whether a room-based architecture fits user notifications at all. How it works in detail. |
| Mercure | Not yet researched. | | |
| Activity Streams | Not yet researched. | | |

Two concerns apply to every approach: the trust boundaries between applications, and the
handling and scaling of WebSocket connections if WebSockets are chosen.

## Comparison

The second workshop compares the options in two separate tables, because the two kinds of
work differ greatly in depth:

- [Comparison of the researched solutions](research/README.md#comparison): Matrix, Mercure
  and Activity Streams, based on desk research.
- [Comparison of the proofs of concept](pocs/README.md#comparison): the three decentralized
  implementations, based on working code.

The two tables are not merged. A finding from research is an expectation, a finding from a
proof of concept is an observation, and the workshop weighs them accordingly.
