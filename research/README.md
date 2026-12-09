# Research reports

One report per existing solution, based on desk research. All reports have the same
sections and rate the same criteria, so they can be compared at the second workshop.

| Solution | Author | Report |
|---|---|---|
| Matrix | Jaime (Univention) | [matrix.md](matrix.md) |
| Mercure | Viktor (Open-Xchange) | [mercure.md](mercure.md) |
| Activity Streams | Will (Element) | [activity-streams.md](activity-streams.md) |

To research another solution, copy [TEMPLATE.md](TEMPLATE.md).

The proofs of concept are compared separately, in [pocs/](../pocs/README.md#comparison).

## Criteria

The list of criteria is deliberately long. It is a starting point to be pruned and
sharpened together, so propose changes to it. Until then, keep every row and write
"Unknown" or "Not looked at" where you have nothing.

| Criterion | What to look at |
|---|---|
| Deal breakers | Anything that rules the solution out on its own. Free text, "None found" is a valid answer. |
| Reference scenario | Can the solution serve the reference scenario, and how directly? |
| T1 Live notifications | How quickly and reliably does a notification reach the user in another application? |
| T2 Up-to-date state | Does the solution keep counts and read states consistent across applications? |
| T3 Access control by the provider | Does authorization stay with the provider, or does the solution bring its own permission model? |
| T4 No vendor lock-in | Is it an open standard with several implementations? Can an application join by configuration only? |
| Deployment flexibility | Does it work whichever applications are deployed, and when one is replaced or left out? |
| Ecosystem fit | How well does it fit openDesk and the three products: components already deployed, identity management, technology stacks? |
| Data model fit | How do the six contract fields and the open points map to the solution? |
| Ownership | Who maintains the solution, under which licence and governance? Who would own the component in openDesk? |
| Further development | Is the solution actively developed, and where is it heading? Can it grow with our needs? |
| Security | Authentication, transport security, data protection, known weaknesses. |
| Scalability | How does it behave with many users, applications and messages? |
| Failure blast radius | If the component fails, what stops working, and for whom? |
| Offline and missed messages | What happens to messages for a user or application that is not connected? |
| Operations | What has to be deployed, configured, monitored and upgraded? |
| Delivery | How would it be packaged and shipped as part of openDesk and of each product? |
| Local development | Can a developer run it on a laptop without the whole suite? |
| CI/CD | Can it be tested automatically, including across vendors? |
| Debugging and tracing | Can a message be followed from provider to consumer when something goes wrong? |
| Onboarding | How much does a new team have to learn and build before its application takes part? |
| Effort per application | Rough estimate of what each application has to implement. |
| Unknowns | What could not be found out, and what it would take to find out. Free text. |
| Recommendation | Drop, research further, or proof of concept. |

## Comparison

Filled at the second workshop by copying the assessment table of each report.

Ratings: **Good**, **Partial**, **Poor**, **Unknown**. Deal breakers, Unknowns and
Recommendation take free text instead of a rating.

| Criterion | Matrix | Mercure | Activity Streams |
|---|---|---|---|
| Deal breakers | | | |
| Reference scenario | | | |
| T1 Live notifications | | | |
| T2 Up-to-date state | | | |
| T3 Access control by the provider | | | |
| T4 No vendor lock-in | | | |
| Deployment flexibility | | | |
| Ecosystem fit | | | |
| Data model fit | | | |
| Ownership | | | |
| Further development | | | |
| Security | | | |
| Scalability | | | |
| Failure blast radius | | | |
| Offline and missed messages | | | |
| Operations | | | |
| Delivery | | | |
| Local development | | | |
| CI/CD | | | |
| Debugging and tracing | | | |
| Onboarding | | | |
| Effort per application | | | |
| Unknowns | | | |
| Recommendation | | | |
