# Proof-of-concept report: Open-Xchange

| | |
|---|---|
| **Contact** | _optional_ |
| **State** | Not confirmed / Confirmed / Capacity allocated / In progress / Ready / Blocked |
| **Last updated** | YYYY-MM-DD |
| **Contract version** | 0.1 |
| **Code** | _link to the branch, merge request or repository_ |

Keep every section, and write "Not done" where the proof of concept did not get that far.
Delete the guidance in italics as you fill in each section.

## 1. Result

_Three sentences at most: what works, what does not, and the most important thing you
learned._

## 2. Assessment

_Fill this in last. The table is copied into the
[comparison of the proofs of concept](README.md#comparison). The
[criteria](README.md#criteria) say what to look at for each row. Rate Good, Partial, Poor
or Unknown, and give the finding in a sentence. Deal breakers, Unknowns and Recommendation
take free text. Rate what you observed, and say so where a rating is an expectation._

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

## 3. What was built

_Is your application a provider, a consumer or both in this proof of concept? Which
information does it provide or show? Which other application did you test against, or did
you use a mock?_

## 4. The reference scenario

_Walk through the [reference scenario](../user-needs.md#reference-scenario) as your proof
of concept handles it, or the closest case you implemented. A screenshot or a short
recording helps._

## 5. Transport

_What did you use (webhooks, something else) and why? How does a consumer register with a
provider? What happens when the other side is not reachable?_

## 6. Choices and deviations

_This is the most important section for the next workshop. For every point the
[contract leaves open](../contract.md#3-not-yet-agreed), say what you chose. List every
field you added. If you had to deviate from the six agreed fields, say where and why._

| Point | Choice in this proof of concept | Why |
|---|---|---|
| `subject` and `summary` | | |
| `sender` content | | |
| `provider` value | | |
| `action` | | |
| Message identity | | |
| Recipient | | |
| Read state | | |
| Authentication and authorization | | |
| Versioning | | |
| Additional fields | | |

## 7. Door to a central component

_What would have to change in your implementation if a centralizing component were added
later? What did you do to keep that change small?_

## 8. Running and developing it

_The detail behind the practical criteria. A few sentences each, from what you observed._

### Security

### Scalability, failure blast radius, offline and missed messages

### Operations and delivery

### Local development, CI/CD, debugging and tracing

### Onboarding and effort

## 9. Deal breakers, problems and unknowns

## 10. Proposals for contract version 0.2

_What should the contract fix, add or change, based on what you learned?_
