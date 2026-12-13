<!-- berrywiki
id: 019c0000-0000-7000-8000-000000000001
parent: null
position: 0
kind: page
tags:
  - sop
  - home
archived: false
-->
# Standard Operating Psychopathy Wiki

Standard Operating Psychopathy (SOP) is a set of rehearsals and simulations
about ward life, observation, release and the records that decide what each
seat may see.

The current centre of the project is **The First Week at St Gabriel's**,
Ward 4. **Sektor 4** is a separate German-language bunker-management
prototype. They share a repository and some tooling habits, but they are not
one continuous game.

## Audiences

- [Users](Users) — choose a safe rehearsal and understand its boundary.
- [Developers](Developers) — find the real implementation surfaces and
  verification commands.
- [Maintainers](Maintainers) — protect the repository, releases, secrets and
  operational claims.
- [Theorists](Theorists) — examine release, observation, privacy and
  verification as design questions.
- [Glossary](Glossary) — project terms used consistently across the wiki.

## What is actually playable

The browser surface contains the Ward 4 / St Gabriel's rehearsals, including
the Day 1 **No tea left** terminal route and several bounded observation
rehearsals. The native **First household shift** route in `crates/sop-parish/`
uses a local OTP application and a personal-page release model. The live
kitchen and X11 cutaway are opt-in, local rehearsals rather than a public
multiplayer service.

No current route should be described as a hosted service, a public network
game, or a completed seven-day campaign.

## Source of truth

The repository, not this wiki, is authoritative for commands and current
implementation. Wiki pages explain and route; they must not turn a proposed
or historical feature into a shipped claim.