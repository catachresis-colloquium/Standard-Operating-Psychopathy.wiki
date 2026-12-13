<!-- berrywiki
id: 019c0000-0000-7000-8000-000000000005
parent: 019c0000-0000-7000-8000-000000000001
position: 40
kind: page
tags:
  - maintainers
archived: false
-->
# Platform maintainers

Maintainers protect the boundary between what SOP claims and what the
repository can prove. Start with
[Security and releases](Maintainers--Security-and-Releases).

## Stewardship map

| Area | Source of truth | Maintainer duty |
| --- | --- | --- |
| Ward rules and release | `crates/sop-ward/`, `verification/` | Keep personal-page boundaries and proof claims honest |
| Parish/first shift | `crates/sop-parish/` | Keep native saves, previews and handover claims separate |
| Session | `server/` | Keep ordering, handles and worker recovery claims local and explicit |
| Sektor 4 | `sektor4/` | Keep the bunker prototype separate from Ward 4 |
| Wiki | `wiki/` | Keep BerryWiki metadata valid and the GitHub Wiki mirror in sync |
| Automation | `.github/workflows/` | Keep permissions least-privilege, actions pinned and timeouts explicit |

## Current CI shape

The Ward workflows use read-only contents permission by default and pin
third-party actions by full commit SHA. Ward jobs carry explicit
`timeout-minutes` values appropriate to their work, including longer limits
for proof and release verification than for quick formatting checks. The
BerryWiki check should be added by a maintainer with workflow permission; its
proposed workflow is recorded in [Contributing](Developers--Contributing).

## Before merging

- Check the narrow test and the broad gate.
- Check that documentation names the exact surface changed.
- Check that no private link, handle, save, recording or log has become a
  release channel by accident.
- Check that the wiki mirror is updated after wiki source changes land.