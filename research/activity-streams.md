# Research report: Activity Streams

| | |
|---|---|
| **Author** | Will (Element) |
| **State** | Not confirmed / Confirmed / Capacity allocated / In progress / Ready / Blocked |
| **Last updated** | YYYY-MM-DD |

Aim for a report that can be read in ten minutes. Keep every section, and write "Unknown"
where you could not find out. An honest "Unknown" is more useful at the workshop than a
guess. Delete the guidance in italics as you fill in each section.

## 1. Verdict

_Three sentences at most: would this work for us, what is the biggest advantage, what is
the biggest risk._

## 2. Assessment

_Fill this in last. The table is copied into the
[comparison of the researched solutions](README.md#comparison). The
[criteria](README.md#criteria) say what to look at for each row. Rate Good, Partial, Poor
or Unknown, and give the finding in a sentence. Deal breakers, Unknowns and Recommendation
take free text. Sections 3 to 10 give the detail behind the ratings._

| Criterion | Rating | Finding |
|---|---|---|
| Deal breakers | | |
| Reference scenario | | |
| T1 Live notifications | | |
| T2 Up-to-date state | | |
| T3 Access control by the provider | | |
| T4 No vendor lock-in | | |
| Deployment flexibility | | |
| Ecosystem fit | | |
| Data model fit | | |
| Ownership | | |
| Further development | | |
| Security | | |
| Scalability | | |
| Failure blast radius | | |
| Offline and missed messages | | |
| Operations | | |
| Delivery | | |
| Local development | | |
| CI/CD | | |
| Debugging and tracing | | |
| Onboarding | | |
| Effort per application | | |
| Unknowns | | |
| Recommendation | | |

## 3. What it is

_What kind of thing is it: a specification, a protocol, a product? Who maintains it, under
which licence, since when, and who uses it? Which implementations exist?_

## 4. The reference scenario with this solution

_Walk through the [reference scenario](../user-needs.md#reference-scenario) step by step:
the calendar knows a meeting is about to start, Jane is in the chat. Which component sends
what to which component, over which transport? A numbered list or a small diagram is
enough._

## 5. Place in the option space

_Where does it sit in the [option space](../architecture.md#option-space)? Does it need a
central component? Which transports does it use or allow (polling, push, WebSockets)? Can
it be combined with the decentralized proofs of concept later, and how?_

## 6. Mapping of the data model

_How does each field of the [contract](../contract.md#2-data-model) map to this solution?
What does the solution offer for the points the contract leaves open (message identity,
recipient, read state)?_

| Contract field | Equivalent in Activity Streams | Notes |
|---|---|---|
| `subject` | | |
| `summary` | | |
| `sender` | | |
| `provider` | | |
| `timestamp` | | |
| `action` | | |

## 7. The four themes

_For each [theme](../user-needs.md#themes), what does the solution give us and what would
we still have to build?_

### T1 Live notifications

### T2 Similar experience and up-to-date state

### T3 Access control by the providing application

_Include how users and applications authenticate, and whether the solution keeps its own
permission model._

### T4 No vendor lock-in

_Include what an administrator has to do to add a new application._

## 8. Running and developing with it

_The detail behind the practical criteria. A few sentences each._

### Ecosystem fit, ownership and further development

### Security

### Scalability, failure blast radius, offline and missed messages

### Operations and delivery

### Local development, CI/CD, debugging and tracing

### Onboarding and effort per application

## 9. Pros and cons

## 10. Deal breakers and unknowns

_What rules the solution out, if anything? What could you not find out, and what would it
take to find out?_

## 11. Recommendation

_Drop, research further, or proof of concept. If you recommend a proof of concept, sketch
the smallest one that would answer the unknowns._

## Sources
