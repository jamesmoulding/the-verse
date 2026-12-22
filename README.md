# The Verse website

Public site for the Verse megagame: the GNN bulletin, the rules and the faction pages.
Built with [Hugo](https://gohugo.io) and published to GitHub Pages by `.github/workflows/deploy.yml`
every time something is pushed to `main`.

## Where things live

| What | File |
|---|---|
| Home page text | `content/_index.md` |
| Rules (the Game Guide) | `content/rules/_index.md` |
| Faction pages | `content/factions/<code>.md`, e.g. `utf.md` |
| GNN bulletins | `content/gnn/turn-NN.md`, e.g. `turn-11.md` |
| Diplomacy: Treaties & Trade | `content/diplomacy/treaties.md` |
| Diplomacy: Diplomatic Relations | `content/diplomacy/relations.md` |
| Diplomatic relation grid | `data/relations.yaml` |
| Library (background reading) | `content/library/*.md` |
| History of the Verse (summary and chronology) | `content/library/history-of-the-verse.md` |
| Map: star systems | `assets/map/systems.csv` |
| Map: founders, colours, grades | `data/founders.yaml`, `data/map_factions.yaml`, `data/grades.yaml` |
| Map: system descriptions | `data/descriptions.yaml` |
| Map: fleets and squadrons | `assets/map/units.csv` |
| Images | `static/images/` |
| QR code for player packs | `static/images/qr/the-verse-qr.png` (and `.svg` for print) |

## Adding a GNN bulletin

Create `content/gnn/turn-12.md` (two digits: `turn-09.md`, `turn-12.md`) starting with:

```
---
title: "GNN Bulletin 2602, Turn 12"
turn: 12
staryear: 2602
date: 2026-10-20
---
```

`date` is the real-world posting date, written year-month-day. Under the header, paste the
bulletin. Start each story with a headline line beginning `## `, for example
`## PFR FLEET SIGHTED OVER FELGOR`. Headlines become the bulletin's contents list, and any
story mentioning a faction (its `gnn_keywords` or `gnn_mentions` terms, in the headline or text) is listed
on that faction's page automatically.

To add a story image, put it in `static/images/gnn/turn-12/` and add a line above the
story's headline, e.g. `![Proxima fleet over Felgor](/images/gnn/turn-12/01.jpg)`. Keep images
around 1200 pixels wide (JPEG) so pages stay quick on phones. The GNN masthead is added to every
bulletin automatically.

### Video and audio

Put the files under `static/video/` and `static/audio/`, e.g. `static/video/gnn/turn-13/`, and
embed them with a shortcode on a line of its own:

```
{{< loopvideo src="/video/gnn/turn-13/clip.mp4" poster="/images/gnn/turn-13/01.jpg" alt="Short description" >}}
{{< audioplayer src="/audio/gnn/turn-13-holocast.m4a" title="Holocast" caption="Shown under the player." >}}
```

`loopvideo` plays a short silent clip on a loop; `poster` is the still shown while it loads.
`audioplayer` shows the browser's audio controls with a Download link. It can also take
`drive="FILE_ID"`, a Google Drive file shared as "Anyone with the link": Drive's own player is
shown until the `src` file has been added to the site.

Commit and push. The site updates in about a minute; progress shows under the repository's
**Actions** tab.

## Faction pages

Player factions, other sovereign states and corporations all live in `content/factions/`.
`group: "state"` puts a page among the factions after the player factions, and
`group: "corporate"` puts it under **Major Corporate Entities**. `kind` is the line shown under
the name on its card, and `weight` sets the order.

`gnn_keywords` in a faction page's header lists the words that link GNN headlines to it.
The sovereign state and corporate pages use `gnn_mentions` instead, which searches the whole
text of every story, not just the headline.
`flag`, `portrait` and `caption` set its images.

## The 3D map

The Map page (`/map/`) draws every system from `assets/map/systems.csv`, one row per system.
Open it in a spreadsheet, edit, save as CSV and push. Columns:

| Column | What it is |
|---|---|
| `hex` | Map position, as on the Turn 9 map (e.g. `H6`) |
| `system` | System name, also used as the colony world name |
| `control` | Controlling power code (`AFCO`, `ASE`, `UNITY 5`, `IND` ...), from `data/map_factions.yaml` |
| `grade`, `sv` | Colony status code and Support Value |
| `population_m` | Population in millions (`0.05` = 50,000) |
| `planets`, `belts`, `m25_au` | Planets, asteroid belts, M25 limit in AU |
| `mp` | Movement points to enter the system: 1, 2 or 5 (Deep Gravity Well). Used by the map's distance tools |
| `founder` | Founding corporation code, named in `data/founders.yaml` |
| `planet_type` | Close-up look: temperate, ocean, archipelago, storm-ocean, ocean-rocky, arid, desert, savannah, jungle, forest, alpine, ice, tundra, volcanic, toxic, barren, scorched, industrial or bionid. Parliament also shows the 3D Unity 5 station |
| `star_type` | Star colour and size: B, F, G, K or M. Illustrative, not canon |
| `gnn_terms` | Optional. A JavaScript regular expression for finding GNN stories about the system, used where the bare name would also match other things (e.g. Prime Minister) |
| `planet_note` | Where the planet look came from. Not shown on the site |
| `resource` | The world's Strategic Resource (Industrial, Knowledge and so on), from the faction sheets' yearly tab. Shown on faction pages; leave blank for none |
| `assets` | Infrastructure at the system, from Stardata's Infrastructure column, simplified ("Repair Yard Damaged (Requires two turns to repair)" becomes "Repair Yard (Damaged)"). Separate items with `; `. Shown under Forces present on the map |

A system's details panel can be linked directly: `/map/#H6` opens Skaro.

The colony status decides what orbits a planet in close-up: a small station for BA, AC, AA, RC, VR
and CC colonies; two further small structures for RC, VR and CC; and ship traffic in proportion to
development (most for CC, a handful for AA, AC, BA and PC).

Descriptions in the panel come from `data/descriptions.yaml`, one line per system. Only add text
that players are allowed to know.

## Fleets and squadrons on the map

`assets/map/units.csv` holds one row per unit per turn. Columns: `turn`, `faction` (a code from
`data/map_factions.yaml`, including NPCs such as CASI, NSSF and BIONID), `name`, `category`
(`space`, `ground` or `bionid`), `unit_class`, `system` (system name or hex code), `status`,
`silent`, `public`, `condition`.

A unit appears only if `public` is `yes`, `silent` is `no` and `status` is `based`. Units in
hyperspace (`transit`), under `repair`, under `construction` or with an `unknown` location stay
hidden. The map shows each unit's name, class and faction, never its strength, doctrine, ROE or
TEL. Keep one row per turn for each unit: the **Movement** button draws its moves between turns.
Pirates are not entered.

`condition` is usually blank. `Mothballed` (set when a faction sheet's location reads
"mothballed") is shown in brackets after the unit's name on the map and the faction page.

The map and faction pages show each faction's units at that faction's own latest turn in
`units.csv`, so a faction whose turn is not yet resolved keeps its last published positions
and the map notes it ("VC as at Turn 11").

## Distance tools on the map

**Measure** plots a route between systems and shows, for each leg, the cost of leaving, the hexes
crossed and the cost of entering, in movement points and days, with any leg over 100 days flagged.
**Range** shades every hex a unit could reach within one turn (systems include the cost of entering).
Measure times the order too: choose the faction HQ issuing it (set in `data/hq.yaml`) and the map adds the
time the order takes to reach the unit, at 2.5 days per hex. Each system's entry
cost is the `mp` column in `systems.csv` (1, 2 or 5; Skaro is the only Deep Gravity
Well, at 5). Routes can be shared as links, e.g. `/map/#route=E18,H6,J8`.

## Diplomacy grid

The grid on the Diplomatic Relations page is drawn from `data/relations.yaml`. Each row lists that
faction's relationships: `T` trade agreement, `S` strategic trade, `W` war, `CF` ceasefire, `NA` non-aggression pact,
`AA` alliance, combined with a space (`T NA`). Leave a faction out for no relationship.

## Economy on faction pages

`data/economy.yaml` holds the SV produced by each faction's worlds each StarYear (the "SV Produced"
row of the faction sheet's FINANCE tab). After each annual update, add the new year under each
faction, for example `  2603: 46`, and the faction pages redraw their graphs.

## Treaties & Trade

Each treaty is a page in `content/diplomacy/treaties/`, for example `skaro-pact.md`. Its front matter
sets `year`, `group` (`major` or `sector`), a one-line `summary` for its card, `source` (the Google Doc,
shown as "See more information"), and `signatories`, plus optional `associates` (signed in
association) and `applies_to`. Use faction page names such as `pfr` or `union-of-prax` to get linked
faction cards; any other text shows as a plain card. Treaties appear on each party's faction page.

Trade agreements live in `data/trade.yaml`: name, parties (faction codes), year, `kind` (`trade` or
`strategic`) and, once it has a page, `treaty` (the page's file name without `.md`).

## GNN markers on the map

Systems named in the latest bulletin get a flashing GNN marker. It follows the bulletins
automatically, so adding `turn-12.md` moves the markers on. The same `gnn_terms` column that drives
the map's "In the GNN" list decides which stories count for each system.

## Library pages

Pages are listed in `weight` order, lowest first; History of the Verse is `weight: 1`. Add `toc: true` to a page's header for a contents bar. Add
`gnn_mentions: ["Unity 5"]` to list every GNN story whose headline or text mentions those
words (the Unity 5 and Skaro Pact pages work this way). Add `faction: skc` (a faction page's
file name without `.md`) to list the page under **Further reading** on that faction's page, as
the Seekers Ethos and UTF Corporate Interests pages do. Images with a caption are written
`![short description](/images/library/name.jpg "Caption text")`.

## Previewing on your Mac

```
hugo server
```

Then open http://localhost:1313/ . Stop it with Ctrl+C.

## Search engines

The rules page carries `noindex: true`, which asks search engines not to list it, and is left
out of the sitemap. Anyone with the link can still read it.

## Domain

The site lives at **https://theverse.org.uk/** (bought through GoDaddy). The domain is set in the
repository's **Settings → Pages → Custom domain**, and GoDaddy's DNS holds four A records for `@`
(185.199.108.153, .109.153, .110.153 and .111.153) plus a `www` CNAME to `jamesmoulding.github.io`.
The workflow takes the address from the Pages settings, so changing domain needs no code change,
but the QR code in `static/images/qr/` encodes the address and must be regenerated. Old
`jamesmoulding.github.io/the-verse/` links redirect to the domain automatically.
