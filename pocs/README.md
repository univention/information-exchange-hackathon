# Proof-of-concept reports

One report per team, based on working code. The code lives in each application's own
repository. The report links to it and records what was built, what was chosen and what
was learned. Read the [contract](../contract.md) before you start.

| Organisation | Report |
|---|---|
| Univention | [univention.md](univention.md) |
| Open-Xchange | [open-xchange.md](open-xchange.md) |
| Element | [element.md](element.md) |

The template is [TEMPLATE.md](TEMPLATE.md).

The researched solutions are compared separately, in
[research/](../research/README.md#comparison).

## Criteria

All three proofs of concept follow the decentralized approach, so the comparison shows
where three teams experienced the same approach differently.

The list of criteria is deliberately long. It is a starting point to be pruned and
sharpened together, so propose changes to it. Until then, keep every row and write
"Unknown" or "Not looked at" where you have nothing.

| Criterion | What to look at |
|---|---|
| Deal breakers | Anything you hit that rules the decentralized approach out on its own. Free text, "None found" is a valid answer. |
| Reference scenario | Does the reference scenario work in the proof of concept? |
| T1 Live notifications | How quickly and reliably did notifications arrive? |
| T2 Up-to-date state | Could you keep counts and read states consistent, or see how to? |
| T3 Access control by the provider | Did authorization stay with the provider? How is the user's identity carried? |
| T4 No vendor lock-in | What does an administrator have to do to connect two applications? |
| Deployment flexibility | Does anything in the implementation assume a particular application on the other side? |
| Ecosystem fit | How well did the approach fit your product's stack and the openDesk identity setup? |
| Data model fit | Did the six contract fields suffice? What did you add or choose? |
| Ownership | Who owns which part in a decentralized setup, and who would maintain it? |
| Further development | How far is the proof of concept from a product feature? How easily could a central component be added? |
| Security | Authentication between applications, transport security, what data leaves the provider. |
| Scalability | What grows with the number of applications and users, for example connections or registrations? |
| Failure blast radius | If one application is down or slow, what happens to the others? |
| Offline and missed messages | What happened to messages while the consumer was not reachable? |
| Operations | What does an operator have to configure, monitor and upgrade? |
| Delivery | How would this be shipped in your product and in openDesk? |
| Local development | Could you develop and test without the other applications? What did you mock? |
| CI/CD | How is it tested in your pipeline? How could the three applications be tested together? |
| Debugging and tracing | How did you find out why a message did not arrive? |
| Onboarding | How long would a fourth team need to join, given what you now know? |
| Effort per application | What it took in your application, and where most of the time went. |
| Unknowns | What the proof of concept did not answer. Free text. |
| Recommendation | Continue with this approach, change it, or drop it. |

## Comparison

Filled at the second workshop by copying the assessment table of each report.

Ratings: **Good**, **Partial**, **Poor**, **Unknown**. Deal breakers, Unknowns and
Recommendation take free text instead of a rating.

| Criterion | Univention | Open-Xchange | Element |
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
