# Kickoff workshop

| | |
|---|---|
| **Date** | Friday, 4 December 2026 |
| **Format** | Collaborative workshop on a Mural board |
| **Organisations** | Univention, Open-Xchange, Element |
| **Participants** | Univention: Aviya, Ingo, Jaime. Open-Xchange: Viktor. Element: Danielle, Will. |

## Summary

The three organisations agreed on what problem they are solving, mapped the possible
architectures, agreed a minimal data model and chose how to continue. Each team now builds
a decentralized proof of concept against the same data model, and three existing solutions
are researched in parallel. The results are compared at a second workshop about a month
later.

## 1. Goals

The group set two goals for the workshop on a spectrum.

| Goal | Definition | Outcome |
|---|---|---|
| Minimum satisfactory | A shared software architecture draft, a shared data model and protocol, a short list of open standards to work with, and some form of contract document. | Largely reached. |
| Pragmatic | Each application implements the protocol, with two proofs of concept in different architectures and all three applications working together. | Not reached. |

The goal statement that went with the pragmatic goal, "Apps can communicate data with each
other according to the selected architecture and data model", was also not reached. In
hindsight the pragmatic goal was too much for one workshop. It describes the work of the
following stages and is carried over into the [roadmap](../roadmap.md).

## 2. User problems

The group collected twelve user problems, from end users, a technical administrator and
the organization responsible for security and data protection. They are listed in full in
[user-needs.md](../user-needs.md#user-stories).

From these the group abstracted four common themes:

1. Live notifications
2. A similar experience and an up-to-date state across applications
3. Access control by the providing application
4. Avoiding vendor lock-in

One example scenario was chosen to carry through the rest of the workshop:

> Jane is busy with an important chat message. A meeting is about to start. She forgets
> about it, and would like a reminder to pop up with a link to the meeting.

## 3. Architecture options

Asking what has to be decided to make the scenario work, the group found two axes.

| Axis | Options |
|---|---|
| Where the communication runs | App to app (decentralized), a self-implemented central server, or an existing solution. Matrix, Mercure and Activity Streams were suggested. |
| How the communication runs | Polling (REST API), push (webhooks, SSE), or WebSockets. |

Together these give nine combinations. See [architecture.md](../architecture.md#option-space).

## 4. Data model

The group agreed on a first data model, intentionally flat and minimal:

| Field | Type | Meaning |
|---|---|---|
| `subject` | string | Title |
| `summary` | string | Extra short text |
| `sender` | name | The user |
| `provider` | enum | `OX` or `Element` |
| `timestamp` | ISO | When the message was sent |
| `action` | url | For now, a deep link to the message or email |

At the workshop the ISO format for the timestamp was marked as still to be researched.
The participants confirmed it afterwards.

The binding version, with the points left open, is in [contract.md](../contract.md).

## 5. Research breakout

The group split into three to research one approach each, then presented the findings to
the others, who questioned them.

| Approach | Researched by |
|---|---|
| Dedicated service | Jaime |
| Decentralized protocol | Viktor and Aviya |
| Existing solutions | Will |

Of the existing solutions only Matrix was looked at. Mercure and Activity Streams could
not be covered in the time available.

The notes below are taken from the board, lightly edited for readability. On the board,
green notes were read as advantages, red notes as concerns and yellow notes as open
questions.

### Dedicated service

How it could look: a stateless router. Webhooks seemed the best fit. Polling could force
the service to store events, for example when the provider sends a reminder at 13:50 and
the consumer polls at 13:55. Polling on one side and push on the other, or polling end to
end on demand without a store, would also be possible.

| Advantages | Concerns | Open questions |
|---|---|---|
| Central caching might be useful | Trust boundaries: do we trust the services, and how do we prevent a user getting someone else's updates? | How does initialization work after an offline period? |
| May abstract complexity | WebSocket disconnects need handling, some router is needed | Where is the token exchange called, on the consumer? With six applications, are there six token exchanges? |
| Simpler configuration on the provider's side | WebSockets are hard to scale up and down | Scalability: easy without state, with state it needs a Kubernetes service |
| Makes discovery redundant | Polling has to be optimised in each consumer | How do providers get discovered or registered? |
| | Who owns, maintains and extends the service? | How does filtering work? |
| | Is a central service not simply redundant? | Polling, WebSockets and webhooks all have advantages, the choice is still open |

### Decentralized protocol

| Advantages | Concerns | Open questions |
|---|---|---|
| Works with or without a central service | How do we version the protocol and the API? | Polling, WebSockets and webhooks all have advantages, the choice is still open |
| Each company maintains its own code | Trust boundaries: do we trust the services, and how do we prevent a user getting someone else's updates? | |
| | WebSocket disconnects need handling, some router is needed | |
| | WebSockets are hard to scale up and down | |
| | Polling has to be optimised in each consumer | |

A note on the trust question, in both columns: a token with a wide audience, used instead
of a token exchange, would go against the audience restriction recommended in
[RFC 9700, section 4.9.3](https://www.rfc-editor.org/rfc/rfc9700#section-4.9.3).

### Existing solutions: Matrix

How it could look:

- The existing Matrix-based transport is used. It is already deployed, has a vendor that
  owns the backend, and has a well-defined, vendor-agnostic specification.
- Application services handle the communication between services. They are comparable to
  webhooks: powerful bots that listen for messages across rooms and deliver them to
  webhook-like endpoints.
- Application services bundle up to 100 events into a transaction and retry on failure,
  so notifications are not dropped.
- Each user gets rooms that act as channels. Notifications are mapped to the common
  format and sent along as usual.
- The existing client delivery mechanism could be reused, and mobile clients would get
  push notifications without extra work.
- It could be extended with a frontend module that decrypts events, to show full
  descriptions.
- Where chat is not deployed, the deployment could be tuned far down. The estimate given
  was around 100m of CPU and a very small database.

| Advantages | Concerns | Open questions |
|---|---|---|
| Secure | A shared component that has to be developed and maintained | Does an architecture built on chat rooms translate to user notifications? |
| Supported by a foundation | Tokens cannot be passed from consumer to provider through a room | Does this mean the room itself is the storage or cache? |
| Designed for scalability | Nothing starts a request to the providers. A consumer catches up, the provider does not answer a consumer's call | How are the notification rooms hidden from the user in the chat? Could the user leave them? |
| Vendor agnostic | Providers have to keep data in sync with Matrix per user, for example an unread-mail counter. A mail to a group triggers many updates | Scalability, permissions and data model were named as topics to look into |
| Central caching might be useful | May add different kinds of complexity | A lot of uncertainty about how Matrix actually works, and a learning curve |
| May abstract complexity | Uncertain how Matrix fits this use case specifically | The other existing solutions have not been looked at |

## 6. Vote

For each approach the group voted on whether to drop it, research it further, or try a
proof of concept.

| Approach | Result |
|---|---|
| Decentralized | Proof of concept, 4 votes |
| Dedicated service | Proof of concept, 2 votes |
| Matrix | Research further |
| Mercure | Research further |
| Activity Streams | Research further |

## 7. Plan

- **Each team starts a decentralized proof of concept** that follows the data model, most
  likely with webhooks, which was the most convincing approach when the group looked at
  the options. The proofs of concept leave the door open for integrating a centralizing
  component later.
- **The proof of concept for a dedicated service is parked.**
- **The three existing solutions are researched**, with one report each:

  | Solution | Owner |
  |---|---|
  | Matrix | Jaime (Univention) |
  | Mercure | Viktor (Open-Xchange) |
  | Activity Streams | Will (Element) |

- **Aviya (Univention) coordinates** and facilitates the next workshop, about a month
  after this one. All items above are due by then.

The decisions are registered as D-0001 to D-0005 in [decisions/](../decisions/README.md).

## 8. Retrospective

Feedback the participants left on the board, summarised.

**What worked**

- The structure and the facilitation. Several participants found the format well thought
  out, and both structured and fun.
- Researching before building. The research step was seen as more useful than launching
  straight into proofs of concept.
- Working together across the three vendors, which rarely happens at this length.

**What to change next time**

- Allow slightly more time per section.
- Move deep technical discussions, such as the one on token exchange, into a research
  group instead of the plenary.
- Parts were too technical for the non-engineers. A suggestion was to review the product
  vision together up front.
- One participant found it too structured to be a hackathon.
- One participant noted that the minimum goal was not reached, because the protocol
  decision is still open.
