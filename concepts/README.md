# Concepts

> **Status: undecided.** Nothing in this folder is an agreement. These are sketches made
> to compare ideas. What the three organisations have agreed is in
> [contract.md](../contract.md) and in the [decision register](../decisions/README.md).

## Sequence diagrams

The diagrams in [sequence/](sequence/) come from the evaluation of the ideas at the kickoff
workshop. Each one walks the [reference scenario](../user-needs.md#reference-scenario)
through one option of the [option space](../architecture.md#option-space).

| | Polling | Webhooks | WebSockets |
|---|---|---|---|
| Decentralized | [sketch](sequence/decentralized/polling.mmd) | [sketch](sequence/decentralized/webhooks.mmd) | [sketch](sequence/decentralized/websockets.mmd) |
| Dedicated service | [sketch](sequence/dedicated-service/polling.mmd) | [sketch](sequence/dedicated-service/webhooks.mmd) | [sketch](sequence/dedicated-service/websockets.mmd) |

For Matrix there is one [sketch](sequence/matrix/matrix.mmd) that is not tied to a single
transport.

## Shown in the diagrams, but not agreed

The diagrams contain several mechanisms that the contract does not cover. A proof of
concept may use them, and then reports them as its own choice.

- A manifest that lists the other applications.
- A consumer registering a callback URL with each provider.
- A signal that a user is online or offline, with a timeout.
- A catch-up after sign-in, where each provider decides what to send.
- Polling intervals, and which applications act as provider or consumer.

## Adding a concept

Anyone can add a sketch here. Keeping it in this folder is what marks it as undecided. If
a concept is agreed later, the agreement is recorded as a decision and, where it concerns
the exchange between applications, moved into the contract.
