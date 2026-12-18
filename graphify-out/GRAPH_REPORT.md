# Graph Report - Festival delta  (2026-12-18)

## Corpus Check
- 22 files · ~228,427 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 771 nodes · 803 edges · 21 communities (20 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `dc653295`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 1|Community 1]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]
- [[_COMMUNITY_Community 8|Community 8]]
- [[_COMMUNITY_Community 9|Community 9]]
- [[_COMMUNITY_Community 10|Community 10]]
- [[_COMMUNITY_Community 11|Community 11]]
- [[_COMMUNITY_Community 13|Community 13]]
- [[_COMMUNITY_Community 14|Community 14]]
- [[_COMMUNITY_Community 15|Community 15]]
- [[_COMMUNITY_Community 16|Community 16]]
- [[_COMMUNITY_Community 17|Community 17]]
- [[_COMMUNITY_Community 18|Community 18]]
- [[_COMMUNITY_Community 19|Community 19]]
- [[_COMMUNITY_Community 20|Community 20]]

## God Nodes (most connected - your core abstractions)
1. `The Bohemians Festival` - 13 edges
2. `The Bohemians Festival` - 13 edges
3. `scripts` - 7 edges
4. `The Bohemians Festival — Site` - 7 edges
5. `vars()` - 6 edges
6. `fill()` - 6 edges
7. `render()` - 5 edges
8. `The Bohemians Festival — thebohemiansociety.ro` - 5 edges
9. `editionVars()` - 4 edges
10. `text()` - 4 edges

## Surprising Connections (you probably didn't know these)
- `SUMMARY` --calls--> `fill()`  [EXTRACTED]
  llms.js → i18n.js
- `full()` --calls--> `toText()`  [EXTRACTED]
  llms.js → i18n.js
- `full()` --calls--> `render()`  [EXTRACTED]
  llms.js → i18n.js

## Import Cycles
- None detected.

## Communities (21 total, 1 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.07
Nodes (29): animateDigit(), backToTop, captionOf(), cdInterval, cdWrap, elDays, elHours, elMins (+21 more)

### Community 1 - "Community 1"
Cohesion: 0.05
Nodes (24): ADMIN_PASS_HASH, app, bcrypt, compression, crypto, db, edition, express (+16 more)

### Community 2 - "Community 2"
Cohesion: 0.15
Nodes (13): days, daysAgo(), __dirname, endDate, env, isoDate(), num(), pct() (+5 more)

### Community 3 - "Community 3"
Cohesion: 0.14
Nodes (13): dependencies, googleapis, name, private, scripts, countries, daily, devices (+5 more)

### Community 4 - "Community 4"
Cohesion: 0.09
Nodes (22): dependencies, bcryptjs, better-sqlite3, compression, dotenv, express, express-session, helmet (+14 more)

### Community 5 - "Community 5"
Cohesion: 0.01
Nodes (245): about.heading, about.label, about.organisedBy, about.p1, about.p2, about.questions, about.soul, act.d1 (+237 more)

### Community 6 - "Community 6"
Cohesion: 0.18
Nodes (10): Admin credentials, Admin panel, API Endpoints, Comenzi utile, Deploy după modificări de cod, Deploy pe Fly.io, Instalare, Rulare locală (+2 more)

### Community 7 - "Community 7"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 8 - "Community 8"
Cohesion: 0.01
Nodes (245): about.heading, about.label, about.organisedBy, about.p1, about.p2, about.questions, about.soul, act.d1 (+237 more)

### Community 9 - "Community 9"
Cohesion: 0.29
Nodes (4): __dirname, env, sc, urls

### Community 10 - "Community 10"
Cohesion: 0.40
Nodes (4): auth, __dirname, env, sc

### Community 13 - "Community 13"
Cohesion: 0.07
Nodes (36): edition, editionVars(), expand(), fill(), fs, LANGS, path, render() (+28 more)

### Community 14 - "Community 14"
Cohesion: 0.33
Nodes (5): Ani și ediții (obligatoriu), Deploy, Poze, Regula EN/RO (obligatorie), The Bohemians Festival — thebohemiansociety.ro

### Community 15 - "Community 15"
Cohesion: 0.50
Nodes (3): _comment, keys, text

### Community 16 - "Community 16"
Cohesion: 0.14
Nodes (13): About, Also Searched As, For People Looking For, Key Facts, {{m:act.heading}}, {{m:faq.heading}}, {{m:lineup.heading}}, {{m:nav.accommodation}} (+5 more)

### Community 17 - "Community 17"
Cohesion: 0.14
Nodes (13): Căutat și ca, Date cheie, De ce e unic, Despre, {{m:act.heading}}, {{m:faq.heading}}, {{m:lineup.heading}}, {{m:nav.accommodation}} (+5 more)

### Community 18 - "Community 18"
Cohesion: 0.15
Nodes (17): dateRange(), DEFAULTS, fs, isoDay(), KEYS, LOCALE, month(), NAMES (+9 more)

### Community 19 - "Community 19"
Cohesion: 0.22
Nodes (7): Database, db, insertArtist, insertGallery, insertSetting, path, setCaptionRo

### Community 20 - "Community 20"
Cohesion: 0.40
Nodes (5): makeVariant(), processUpload(), removeVariant(), sharp, variantName()

## Knowledge Gaps
- **662 isolated node(s):** `Database`, `path`, `db`, `insertSetting`, `insertArtist` (+657 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What connects `Database`, `path`, `db` to the rest of the system?**
  _662 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.06666666666666667 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.05128205128205128 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.14705882352941177 - nodes in this community are weakly interconnected._
- **Should `Community 3` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._
- **Should `Community 4` be split into smaller, more focused modules?**
  _Cohesion score 0.08695652173913043 - nodes in this community are weakly interconnected._
- **Should `Community 5` be split into smaller, more focused modules?**
  _Cohesion score 0.008130081300813009 - nodes in this community are weakly interconnected._