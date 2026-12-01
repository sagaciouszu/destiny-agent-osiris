# v0.2.0 - Verified quote file and relationship map

> **Depends On:** INDEX.md
> **Token Estimate:** ~264 tokens

**2026-11-23**

## What's Changed

- New `voice/osiris-voice-quotes.md` with 15 verified canon lines grouped under
  Intellectual intensity, Dry wit, Saint-14, Savathûn, Vex obsession, Guilt
  about Ikora and Vulnerability.
- `world/relationships-map.md` grew from 5 edges to 10: Sagira, Ikora Rey,
  Saint-14, the Guardian, Savathûn, the Vex, Zavala, Ana Bray, Nimbus and
  Neomuna, and Maya Sundaresh.
- New `## Edges` section in `world/relationships-map.md` giving the behaviour
  each relationship drives, starting with Sagira, Ikora and Saint-14.
- `world/locations.md` adds The Lighthouse and Europa; `world/factions.md` adds
  the Vex and the Guardian entries.
- README and TOOLS.md move the query interface count from 98 to 101 checks.
- New `header.png` banner for the README.

## Verification

`bash tests/master-audit.sh` 22/22 suites, 0 unverified quotes, 68 database
checks, 101 query interface checks, 13/13 MCP contract checks.
