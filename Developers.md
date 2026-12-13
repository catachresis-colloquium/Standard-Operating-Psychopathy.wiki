<!-- berrywiki
id: 019c0000-0000-7000-8000-000000000007
parent: 019c0000-0000-7000-8000-000000000001
position: 60
kind: page
tags:
  - developers
archived: false
-->
# Developers

SOP has several real implementation surfaces. Do not assume a directory name
proves that a surface is the current product, and do not copy a claim from one
surface into another.

- [Architecture](Developers--Architecture) — where the code lives and which
  boundaries matter.
- [Building and testing](Developers--Building-and-Testing) — commands that
  are actually wired in this repository.
- [Contributing](Developers--Contributing) — change discipline, evidence and
  documentation updates.

## First rule

Find the executable or test that proves a claim before documenting it. A
README, roadmap, old wiki page or generated artefact is not proof that a
feature is reachable.

## Second rule

Keep private state private. Renderer, save, recording, log and network changes
must be reviewed as release channels, not merely as presentation details.