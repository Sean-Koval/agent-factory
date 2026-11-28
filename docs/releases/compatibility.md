# Compatibility

Which versions of the tools are meant to run together, and which Airframe theme each one vendors. Read it before you install more than one tool. How a version is made is on [Releasing](index.md).

## Suite 1.0

Suite 1.0 is hangar, Tower and flightdeck, each at a tagged version. The table is the current candidate. It becomes 1.0 when every row has a tag made with the [checklist](index.md#the-checklist).

| Component | Last tag | 1.0 candidate | Airframe |
| --- | --- | --- | --- |
| hangar | v0.2.0 | v1.0.0-rc.1, cut in hangar#483 | theme-v18 in hangar#510 (main: theme-v16) |
| Tower | none | v1.0.0-rc.1 on main, not tagged | theme-v18 in tower#138 (main: theme-v16) |
| flightdeck | none | v1.0.0-rc.1 on main, not tagged | theme-v18 in flightdeck#124 (main: theme-v16) |

Checked on 28 November 2026 against each repo's tags and `main`. Tower's and flightdeck's v0.1.0 were never tagged, so their first tag is the candidate.

ai-dlc (v0.4.0), Spaceport and the team harness are outside the 1.0 set.

### The Airframe theme {#the-airframe-theme}

The candidate ships theme-v18, Sean's call on 28 November. theme-v17 and theme-v18 change only the docs sites: no token value, and no class the tools' own screens use. Each tool's sync PR goes in before its rc tag, so all three tags carry one theme.

Each tool vendors its own copy of Airframe. Mixed themes still work, because token names only ever gain aliases. A suite release should still ship one theme throughout.

## How the parts depend on each other

- **Tower and hangar** talk over hangar's API and its webhook events.
- **flightdeck** reads hangar's run outbox in the `flightdeck.parquet/v1` tables.

A change to either contract is a breaking change. Its changelog names the versions on the other side that still work. The contracts themselves are indexed on [Contracts](../architecture/contracts.md).
