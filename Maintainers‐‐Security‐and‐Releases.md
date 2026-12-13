<!-- berrywiki
id: 019c0000-0000-7000-8000-000000000006
parent: 019c0000-0000-7000-8000-000000000005
position: 50
kind: page
tags:
  - maintainers
  - security
  - releases
archived: false
-->
# Security and releases

## Security posture

- Report vulnerabilities privately through the repository security policy;
  do not open a public issue with exploit details.
- Treat private links, seat handles, saves, recordings and logs as release
  channels.
- Keep GitHub Actions permissions least-privilege and pin third-party actions
  by full commit SHA.
- Do not add a hosted-service or network-authentication claim without a new
  threat model and tests.
- Keep secrets out of stdout, wiki pages, screenshots and release notes.

## Release checklist

1. Name the exact surface being released: Ward 4, Sektor 4, native parish,
   cutaway, session, tools or wiki.
2. Run the narrow tests for that surface and the broader gate in
   [Building and testing](Developers--Building-and-Testing).
3. Check that README, wiki and release notes make the same claim.
4. Check that no private artefact is attached to the release.
5. Record known limitations in the release notes rather than hiding them in
   a wiki footnote.

## Wiki release

Wiki source lands in `wiki/` first. After it is on `main`, mirror it to the
GitHub Wiki and check Home, the sidebar and every changed page in a browser.
BerryWiki metadata is part of the source; do not strip it when mirroring.