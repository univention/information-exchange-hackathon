# Shared contract

| | |
|---|---|
| **Version** | 0.1 |
| **Agreed** | 4 December 2026, [kickoff workshop](meetings/2026-12-04-kickoff-workshop.md) |
| **Applies to** | All three decentralized proofs of concept |

This page states what Univention, Open-Xchange and Element agreed on. Its purpose is that
three proofs of concept built separately still fit together afterwards. It is deliberately
small. Where it says nothing, a team is free to choose, as long as the choice is reported
(see [Handling what the contract does not cover](#handling-what-the-contract-does-not-cover)).

## 1. Architecture

- The proof of concept is **decentralized**: the provider and the consumer talk to each
  other directly. There is no central component.
- The design must **leave the door open** for a centralizing component to be added later.
  Do not build in assumptions that only hold for direct connections.
- The proof of concept **does not depend on a particular other application**. Deployments
  differ in which applications they contain, and an application can be added, replaced
  or left out. Nothing in the exchange may be specific to
  the application on the other side.
- The transport is **most likely webhooks**. This was the most convincing option at the
  workshop, but it is not fixed. A team that chooses differently says why in its report.

## 2. Data model

A message from a provider to a consumer is one flat object with these six fields. The
model is intentionally minimal and flat for now.

| Field | Type | Meaning |
|---|---|---|
| `subject` | string | The title of the message. |
| `summary` | string | An extra short text. |
| `sender` | name | The user the message comes from. |
| `provider` | enum | The application the message comes from. Values so far: `OX`, `Element`. |
| `timestamp` | ISO 8601 | When the message was sent. |
| `action` | url | What happens when the user acts on the message. For now, a deep link to the message or email. |

The field names and types are binding as written here.

Example. The values are illustrative only.

```json
{
  "subject": "Weekly sync",
  "summary": "Starts in 5 minutes",
  "sender": "Anna Example",
  "provider": "OX",
  "timestamp": "2026-12-04T10:55:00Z",
  "action": "https://ox.example.org/appsuite/#!!&app=io.ox/calendar&id=123"
}
```

## 3. Not yet agreed

The workshop did not settle these points. Each proof of concept will have to choose, and
the choices are exactly what the second workshop needs to see.

| Point | What is open |
|---|---|
| `subject` and `summary` | Which text goes where, and any length limit. |
| `sender` | What the name is: a display name, a username, an email address or another identifier. |
| `provider` | The values for applications other than OX and Element, and the exact spelling. |
| `action` | Whether it stays a single URL or later becomes several actions. |
| Message identity | There is no ID field, so a consumer cannot yet match or update a message. |
| Recipient | There is no field saying who the message is for. |
| State | Read or unread state and its synchronisation (theme T2) are not covered. |
| Transport details | Endpoints, registration of a consumer with a provider, retries. |
| Authentication and authorization | How provider and consumer trust each other, and how the user's identity is carried (theme T3). OIDC token exchange was discussed at the workshop without a conclusion. |
| Versioning | How the protocol and the API are versioned. |

## Handling what the contract does not cover

1. **Do not rename, remove, retype or repurpose** any of the six fields.
2. **Where the contract is silent, choose and report.** Pick what works for your proof of
   concept and write it down in the "Choices and deviations" section of your
   [report](pocs/). Do not treat your choice as agreed.
3. **If you need an additional field,** add it, keep it optional for the other side, and
   report it the same way.
4. **If two teams notice they are choosing differently** before the next workshop, that is
   fine. Add the point to the [pending decisions](decisions/README.md#pending) so it is
   on the agenda.

## Changing the contract

The contract changes only when all three organisations agree. Each change is recorded in
the [decision register](decisions/README.md) and raises the version. The second workshop
is expected to produce version 0.2 from the choices reported by the proofs of concept.

## What every proof of concept demonstrates

The [reference scenario](user-needs.md#reference-scenario): Jane is busy in the chat, a
meeting is about to start, and a reminder appears with a link to the meeting.
