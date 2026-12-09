# Decisions

The register of what the three organisations have agreed, numbered in the order it was
agreed. An entry is not edited afterwards. If a decision changes, a new entry supersedes
it and says so.

Refer to decisions by number, for example "D-0002", in issues and merge requests in the
application repositories.

## Made

| No. | Decision | Date | Where |
|---|---|---|---|
| D-0001 | The four themes (live notifications, similar experience and up-to-date state, access control by the provider, no vendor lock-in) are the common ground of the user problems. | 2026-12-04 | [Kickoff](../meetings/2026-12-04-kickoff-workshop.md), [user-needs.md](../user-needs.md) |
| D-0002 | The first data model is flat and minimal, with six fields: `subject` (string), `summary` (string), `sender` (name), `provider` (enum), `timestamp` (ISO 8601), `action` (url). | 2026-12-04 | [Kickoff](../meetings/2026-12-04-kickoff-workshop.md), [contract.md](../contract.md) |
| D-0003 | Each team builds a decentralized proof of concept that follows the data model, most likely with webhooks, and leaves the door open for a centralizing component. | 2026-12-04 | [Kickoff](../meetings/2026-12-04-kickoff-workshop.md), [contract.md](../contract.md) |
| D-0004 | The proof of concept for a dedicated central service is parked. | 2026-12-04 | [Kickoff](../meetings/2026-12-04-kickoff-workshop.md) |
| D-0005 | Matrix, Mercure and Activity Streams are researched further, with one report each for the second workshop. | 2026-12-04 | [Kickoff](../meetings/2026-12-04-kickoff-workshop.md), [research/](../research/) |

## Pending

Questions that need a decision. Anyone can add a row.

| Question | Raised | Expected at |
|---|---|---|
| Which architecture direction do we commit to: decentralized only, or with a central component, and if so which one? | Kickoff | Second workshop |
| Which transport: polling, push (webhooks, SSE) or WebSockets? | Kickoff | Second workshop |
| The open points of the data model listed in [contract.md](../contract.md#3-not-yet-agreed). | Kickoff | Second workshop |
| Is searching directory data (US-06) in scope of this initiative? | 2026-12-09 | Second workshop |
| Date of the second workshop. | Kickoff | Coordinator |

## Recording a decision

Add a row to the table above with the next free number. A decision that needs more
explanation than one row gets its own file `NNNN-short-title.md` in this folder, linked
from the row, with the context, the alternatives considered and the consequences for each
application.
