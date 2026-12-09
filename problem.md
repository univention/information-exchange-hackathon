# The problem

## Context

openDesk is a bundle of open source applications that together cover what an office
workplace needs: mail, calendar, chat, identity and access management, word processing,
spreadsheets and more. Each application is developed by a different vendor, in its own
repository, with its own technology and release cycle.

## What makes cross-application information hard

- **There is no single-page application.** The portal is where a user starts, but opening
  an application navigates away from the portal. No shared shell stays loaded.
- **Each application renders its own frame.** Every application implements its own
  navigation bar or sidebar. In openDesk the styling is aligned as far as possible so the
  suite looks consistent, but the code is separate.
- **Nothing is shared at runtime.** An application has no common way to learn what is
  happening in another one, or to tell the others what is happening in itself.

## What the solution has to deliver

The kickoff workshop reduced the collected user problems to four themes. They are
described, with the user stories behind them, in [user-needs.md](user-needs.md).

1. Live notifications
2. A similar experience and an up-to-date state across applications
3. Access control stays with the providing application
4. No vendor lock-in

## It must not depend on which applications are deployed

The set of applications differs between deployments and changes over time. An operator
may choose a different product for a given function, add a function later, or leave one
out entirely. The mechanism has to work with whatever is deployed: no application may
assume that a particular other application is present, and adding, replacing or removing
one must not require changes in the others.

## Goal

Applications can exchange data with each other according to an agreed architecture, data
model and protocol, so that a cross-application feature is built once against a common
mechanism and not once per pair of applications.
