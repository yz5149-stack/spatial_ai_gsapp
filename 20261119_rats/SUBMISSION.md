# Rat City: final submission

**Spatial AI (A6596-1), Columbia GSAPP, Fall 2026. Instructor: William Martin.**
**Team:** Ryan Fu, Lu Liu, Yifan Zhao.

Each slide of the deck is one section of this text. The numbered deliverables from the brief are marked **[D1]** to **[D6]**.

---

**Slides:** https://claude.ai/artifact/Y22CzDdzSAWeXhbykSrMeX (21 slides with screenshots; this file is the text behind them).

**Framing:** Rat City is the research base, the simulation that meets every requirement of the brief. Rat Run 125 is the game we built on it (slides 17 to 20): it reuses Rat City's grid, place data and agent sensing, and puts the player in the rat's place on the same street.

## Slide 1. Title

**Rat City.** Rats and a night rat patrol on 125th Street and Amsterdam Avenue, Harlem.

Rats are the most honest users of a street: they go exactly where its design leaves food, shelter and darkness. We model rats that know only what they have smelled, seen and remembered, and inspectors who hunt them with flashlights. That turns a real neighbourhood into a map of its design failures. You play the environment designer, testing changes (bins, collection times, lights, sealed tree pits, see-through sidewalk sheds, bait stations, inspectors, cats) before anyone builds them.

## Slide 2. Links [D1] [D2]

| | |
|---|---|
| **Simulation [D1]** | https://yz5149-stack.github.io/spatial_ai_gsapp/20261119_rats/ |
| **Semantic model [D2]** | https://github.com/yz5149-stack/spatial_ai_gsapp/blob/main/20261119_rats/semantic-model.md |
| **Code** | https://github.com/yz5149-stack/spatial_ai_gsapp/tree/main/20261119_rats |
| **Instruction-manual video [D4]** | *(link)* |
| **Demo video [D5]** | *(link)* |
| Game built on the research base | Rat Run 125: https://9725lu-alt.github.io/rat-run-125/ (code: https://github.com/9725lu-alt/rat-run-125) |

## Slide 3. The place, and the data it is built from (secondary function)

**Box:** about 650 × 700 m, Broadway to Morningside Avenue, W 122nd to W 129th Street (the General Grant Houses and the 125th Street shops), simulated on 6 m cells. All data was fetched on 2026-11-18.

| What | Source | Dimension |
|---|---|---|
| Building footprints, surveyed roof heights, ground elevation | NYC Open Data, Building Footprints | x, y, z |
| Ground elevation points | NYC Planimetric Database, Elevation Points | z |
| Streets, paths, parks, building use, trees, lamps, subway entrances, restaurants, shops | OpenStreetMap (ODbL) | x, y |
| 1,708 rodent calls to 311, 2023-11-18 to 2026-11-18 | NYC 311 Service Requests | x, y, t |
| Rodent inspections with rat activity (1,677 places) | DOHMH Rodent Inspection | x, y, t |
| Restaurants and their rat violations (04K) | DOHMH Restaurant Inspection Results | x, y |
| Sidewalk sheds active on 2026-11-18 and 2023-07-01 | DOB NOW Approved Permits | x, y, t |
| Litter baskets, including "Better Bins" | DSNY Litter Basket Inventory | x, y |
| People by hour | MTA hourly ridership, 116 St–Columbia, October 2025 | t |

**3D + time.** The axonometric is drawn from the surveyed footprints and roof heights on the surveyed ground. Time runs one tick per minute through a week. Trash, light, people, traffic and the patrol all change by the hour. The *Real data* tab charts three years of reports by month.

**Modelled, not measured:** street-light poles (every 32 m), the food each building sets out (from floor area), rat behaviour constants.

*Diagram:* the box on a city map; the axonometric; a 3-year monthly chart of 311 calls.

## Slide 4. Baseline simulation from the semantic model

Press **Start** and the baseline runs **today's rules** (Nov 2026):
- Residential bags go out at 8 pm and are collected in the morning.
- Small buildings and part of the area must use bins.
- Sidewalk sheds stand where the permits are today.
- Two inspectors are on the night patrol.

The semantic model ([semantic-model.md]) defines:
- the entities (cell, building, food source, street light, people, sidewalk shed, burrow, bait station, sign, real report);
- the agents;
- five frames of reference and five distance metrics;
- the environment;
- time;
- the design genome.

*Diagram:* entity–relationship sketch (Rat → burrow, food places, chased places; Inspector → work orders, hotspots; Cell → light, people, surface).

## Slide 5. Two (five) notions of location

Every agent's location is shown in each frame when it is selected:

1. **Grid:** cell (x, y), x east, y south.
2. **Metric:** metres east and south of the map's north-west corner, plus elevation in metres (NAVD88, NYC survey).
3. **Geographic:** longitude and latitude (WGS84).
4. **Street:** "W 125th St, near Amsterdam Av" (nearest named way and the nearest other one), and street corners.
5. **Landmark-relative, each agent's own:** a rat's food places relative to its burrow ("48 m E, 16 m S of its burrow"); an inspector's hotspots by address.

*Diagram:* one rat with its five coordinates side by side.

## Slide 6. Two (five) notions of distance, each with its own metric

| Distance | Metric | Used for |
|---|---|---|
| Straight line | Euclidean, metres | home range ("home is 120 m away") |
| Walking | Shortest path on open cells, 8 directions (diagonal √2), no corner cutting | inspectors' routes |
| Rat cost | Each step × (1 + light × 2.2 + people × 2.5 + 0.8 off a wall + 1.5 on a roadway − 0.5 under an old shed + 0.6 if unknown) | rats' routes |
| Smell | Walking distance through open air (buildings block it); a source's pull = amount / (1 + d / 5) | where rats head |
| Line of sight | Rays over the grid, stopped by buildings | what inspectors see |

*Diagram:* the same two points joined by a straight line, a walking path and a rat-cost path that hugs the walls and avoids the lamps.

## Slide 7. Spatial agents (at least two kinds)

| | **Rat** (colonies of 3 to 16) | **Inspector** (2 by default, night patrol) |
|---|---|---|
| **Limited knowledge, scanning** | Smells food within 18 cells (108 m) of open-air walking distance; sees 2–3 cells; notices a flashlight within 6 cells. Its own map starts empty. | A 70° flashlight beam 9 cells (54 m) long plus 2 cells around, blocked by buildings, half as good in the dark and under old sheds. Knows the public streets; yards and courtyards are unknown until seen. |
| **Spatial memory (landmarks)** | Up to 8 food places, each with the hour food appears (it learns bags go out at 8 pm); places it was chased (avoided for three days); its burrow. | Failed addresses (hotspots), evidence cells; returns for a compliance visit after 10 days. |
| **Shared knowledge** | Back home it leaves what it learned with its colony; setting out it takes the colony's best places. Rats of different burrows that meet swap their best food place. | Shares the day's work orders with the other inspector. |
| **Goal** | Eat a night's food and get home before light. | Answer 311 calls, find active burrows, treat them. |
| **Performance** | Share of the night's need eaten, metres run, times seen, survival, young added to the colony. | Inspections, share failed, burrows found and treated, rats caught, km walked. |
| **Plans ahead** | Smell → best remembered place for this hour → unexplored ground; then the cheapest route on its own map. Flees home or to cover when a beam comes near. | Nearest-next route over the day's list; shortest walks; at a failed address it follows the trail of signs to the burrow. Chases a spotted rat to where it last saw it. |

**Other agents:** bodega cats (a predator, from the designer) and cars on every street and avenue (traffic by hour), which can hit a rat on the roadway.

*Diagram:* "what the rats know" map (dark where nobody has been) next to one inspector's beam and hotspot list.

## Slide 8. The environment

- **Physical:** a real place in real geometry, in 3D.
- **Partially observable:** every agent senses only around it and plans on its own map.
- **Multi-agent, agents consume space:**
  - Rats share burrows (a colony holds at most 16).
  - Rats empty the same food: what one eats, the next cannot.
  - Rats keep away from fresh bait stations.
  - An inspector's visit resets a block.
- **Dynamic:**
  - Food appears and disappears by the hour.
  - Signs pile up and fade.
  - Light, people and traffic change by the hour.
  - Burrows are sealed and re-dug, and colonies grow and die.
- **Non-deterministic, seeded:** the same seed replays exactly, so designs are compared on the same seeds.
- **Obstacles:** buildings, fences, water.
- **Hindrances** (worse performance):
  - For rats: light, people, open ground, roadways, bins, sealed soil, bait stations, inspectors.
  - For inspectors: old sheds, which hide signs.
- **Affordances** (better performance): food set out early, torn bags, unbinned restaurants, walls, old sheds (cover and harbourage), soil and tree pits (burrows).

*Diagram:* the axonometric with obstacles, hindrances and affordances in three colours.

## Slide 9. Primary function: the environment designer

The designer changes these genes, against a budget of 60:

| Gene | Values | Cost |
|---|---|---|
| Bag set-out hour | 4 pm (before 2023), 6, 8 (now), 10 pm | free |
| Collection | morning, night shift | 12 |
| Bin rule | none, 1–9 units (2024), + Empire Bins (2025), all | free |
| Extra bins, lights, sealed tree pits, bait stations | by cell or building | 0.5 / 2 / 0.5 / 1 each |
| Sidewalk sheds | old, see-through, removed | 3 / 5 |
| Inspectors | 1–5 | 8 each above 2 |
| Bodega cats, birth-control bait, dry ice | on / off | 1 / 6 / 4 |

**Measures after a week (two seeds):**
- rats alive, times people saw a rat, food eaten, young born;
- deaths by cause, inspections and share failed;
- cost;
- *r*, the correlation (in 32 m blocks) between where simulated rats ran and where the real reports were made.

**Score** (lower is better) = rats + 0.5 × sightings + 0.02 × food eaten. The *Rat paradise* objective maximises it, which shows what a street must not do.

1. **What if…? (direct):** tick real changes, then press *Try it on the street* or *Compare a week* (bars against today's rules).
2. **Manual, choose your own adventure:** *Show me two options* runs two variations of your street for a week side by side. Pick one, and two new variations grow from it. The lineage is kept.
3. **Automated, epochs:** *Evolve* runs six generations (epochs). Each epoch makes four variations of the best street so far, runs each for a week, keeps the winner and charts the score per epoch. Goal: *fewer rats* or *a rat paradise*. *Watch the winner* plays it on the street.

*Diagram:* flow chart. Design → run a week (Web Workers) → measures → choose (manual) or keep the best (automated) → mutate → repeat.

## Slide 10. Instruction manual [D4]

**Video script, about 2 minutes:**
1. Open the link. The start screen explains rats, inspectors, the rats' map, cars and trash. Press **Start the first night**.
2. **Time:** Pause (Space), Story / Slow / Normal / Fast, Next night, Restart.
3. **Camera and layers:** Whole area; click a rat or inspector to follow it and see its mind map, its five locations and its facts; tick *Rat trails* and *Real 311 calls*.
4. **Drop a trash bag** on the street: its smell spreads in rings, and the rats that catch it show a "!" and their route.
5. **Season and rules** at the top: 2022 rules, today, or your design.
6. **Generate a new environment:** open *What if…?* on the left, tick *Bags out at 10 pm* and *Every building uses a lidded bin*, press **Compare a week**, read the bars, then **Try it on the street**.
7. **Let the computer try:** *Show me two options* (manual), or *Evolve* with a goal (automated), then *Watch the winner*.
8. **About the data:** the real place, the monthly chart and the sources.

## Slide 11. Demo [D5]

**Video script, about 3 minutes:** build one environment from a series of simulations.
1. Run the baseline (today's rules) for a night: point out where the rats run, the chases, and the rats' map filling in.
2. *Compare a week*: today against the 2022 rules.
3. *Show me two options*, three rounds, choosing each time the street with fewer sightings; show the lineage.
4. *Evolve*, 6 epochs, *fewer rats*: the score chart falls; *Watch the winner* on the street.
5. Switch the goal to *a rat paradise* and evolve: show what the worst street does.

## Slide 12. Interesting environments [D6]

Results from the simulation: one week, two seeds each, the same seeds for every design.

| Environment | Rats left (of ~66) | Times seen | Food eaten | Young | Rats caught / got away | Hit by cars | Cost | Score |
|---|---|---|---|---|---|---|---|---|
| A. Today's rules (baseline) | 17 | 31 | 271 | 10.5 | 27 / 100 | 6 | 0 | 37.9 |
| B. 2022 rules (bags at 4 pm, no bins) | 30 | 34.5 | 335 | 14.5 | 16.5 / 61.5 | 4 | 0 | 54.0 |
| C. Bags at 10 pm + night collection | 8.5 | 29 | 207 | 6 | 20 / 98.5 | 10.5 | 12 | 27.1 |
| D. Every building uses a lidded bin | 3 | 21.5 | 69 | 0 | 18 / 76.5 | 6 | 0 | 15.1 |
| E. Working cats at 8 bodegas | 13 | 27.5 | 216 | 8.5 | 16.5 / 89.5 | 6.5 | 8 | 31.1 |

- **A → B, why the 2023 rule mattered.** Moving bags from 4 pm to 8 pm and adding bins for small buildings leaves 17 rats instead of 30 after a week. Rats eat a fifth less and have fewer young. The rats' memory explains it: they learn *when* food appears, and with the later rule it appears after the patrol starts.
- **C, a trade-off.** Later bags plus night collection cut the rats to 8.5. But deaths on the roadway go up from 6 to 10.5: hungry rats cross more streets looking for food at the hours the traffic is running. A policy that works also moves the risk somewhere else.
- **D, the cheapest strong change.** Lidded bins everywhere (free, a policy) cut the colony to 3, and no young are born. The rats' map shows them exploring much further and finding little: the knowledge map fills in, but the food landmarks stay empty.
- **E, a predator as a hindrance.** Working cats at 8 bodegas catch few rats, but rats smell them and keep away, so the foraging routes bend around the bodegas. 13 rats instead of 17: a smaller effect than bins.
- **F, evolved for fewer rats (in the app, 6 epochs × 4).** Started from bags at 10 pm + bins everywhere. The winner leaves **1 rat, seen 13 times**. It added 4 bins, 1 bait station and 1 sealed tree pit, removed 1 shed, and doubled the patrol to 4 inspectors.
- **G, evolved for a rat paradise (in the app, 6 epochs × 4).** Started from today's rules. The worst street it found leaves **23 rats, seen 41 times** (today: 17 and 31). Its changes: night pickup, bins only for 1–9 units, 1 bin, 2 sealed tree pits, 1 light, 2 inspectors. One generation's variations range from 9 to 23 rats, so one week is noisy. That is why designs are compared on the same seeds.

**An honest note:** *r*, the block-level correlation between where simulated rats ran and the real 311 and inspection locations, is about 0 (−0.01 to 0.03) in these runs. So the model reproduces the mechanisms, not yet the real map of complaints. Calibrating it is the obvious next step.

*Visualization for each:* a screenshot of the street after one night with *Rat trails* on, plus the rats' knowledge map, taken with the environment loaded through *What if…?* (A to E) or *Watch the winner* (F, G).

## Slides 17–20. Rat Run 125, the game built on the research base

- **Carried over from Rat City:** the same grid and data (Rat City's `city.js` and place file, reused as is); the burrow on soil where the real rat reports cluster; the inspector's flashlight cone with line of sight, lamplight as a hindrance and walls as an affordance; smell, trash by the hour, cars.
- **New in the game:** the player is the rat. Goal: stash a quota before 5 am; performance: points and stars. Streets as built: lanes, one-way rules, divided Broadway, crosswalks and a two-phase signal at every intersection. Cars queue, stop at red and yield on the walk signal; in testing, 0 hits on the walk signal and 15 of 15 when stepping in front of moving traffic. Nights as levels with perks, a garbage truck and a bodega cat.
- **Release:** an interface designed with the Hallmark skill (every screen a flyer on a plywood wall), settings, English and 中文, touch controls, an itch.io build.

## Slide 21. Requirements checklist [D3]

| Requirement | Where it is |
|---|---|
| Baseline simulation from a semantic model | Slide 4; semantic-model.md; *Start* runs today's rules |
| ≥ 2 notions of location, per frame of reference | Slide 5: five frames, shown for the selected agent |
| ≥ 2 notions of distance, own metrics | Slide 6: five distances |
| ≥ 2 kinds of spatial agents | Slide 7: rats and inspectors (plus cats and cars) |
| Limited knowledge, but scan | Smell, sight and flashlight radii; each agent's own map |
| Spatial memory, landmarks used later | Rats' food places by hour and chased places; inspectors' hotspots |
| A goal for each agent | Eat and get home / find and treat burrows |
| Measurable performance per goal | Share fed, survival, young / inspections, share failed, burrows treated |
| Plan ahead | Rats' cost-path planning on their own map; inspectors' nearest-next routing and trail following |
| Physical, partially observable, multi-agent, dynamic, non-deterministic | Slide 8 |
| Obstacles, hindrances, affordances | Slide 8 |
| Primary: generate multiple environments | Slide 9: What if…?, two options side by side, evolution over epochs |
| Secondary: real data, 3D + time | Slide 3 |
| Built on the research base | Rat Run 125, slides 17–20 |
| Deliverables 1–6 | Slides 2, 2, 4–10 + 21, 11, 12, 13–16 |
