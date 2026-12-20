# RF Hunter

A browser arcade game where you aim an antenna and fire RF lightning bolts at aircraft crossing pixel-art landscapes and world landmarks.

## Play

Open **[RF-Hunter.html](RF-Hunter.html)** in a modern desktop or mobile browser. The game is self-contained and has no build step or external dependencies.

## Game modes

- **Sprint — 30 seconds:** a quick, high-pressure round.
- **Classic — 60 seconds:** the standard challenge.
- **Endurance — 90 seconds:** a longer run with more time to build a streak.

## Skill levels

- **Rookie:** slower aircraft and a smaller mission target.
- **Pilot:** the standard balance.
- **Ace:** faster aircraft, more traffic, and a tougher mission.

## Aircraft and gameplay events

Aircraft have more varied flight behavior: some make evasive moves, special-marked aircraft award bonus points, and formation flybys bring groups across the screen. Watch for timed round events:

- **Formation Flyby:** tag all three aircraft in a coordinated group.
- **Double Points:** tags earn twice their normal score.
- **Golden Rush:** bonus aircraft enter the playfield.
- **Tailwind:** aircraft move faster for a short time.
- **Crosswind:** gusts push aircraft off their usual flight paths.
- **Radar Sweep:** a visual radar pulse helps track the traffic.

Events are selected for each round, so the sequence changes between plays. Existing landscape-specific rare events continue to appear as well.

## Visual world pass

Wildlife sprites now have additional feather, coat, scale, and highlight detailing. Landmark environments have been expanded with a pressurised Moon Base habitat complex, a more developed Spaceport launch gantry and vehicle area, a detailed radio-telescope array at the Radar Observatory, and a layered Pirate Cove island chain with clearer depth and shoreline perspective.

## Missions and scoring

Each round includes a tag-count mission. Complete it to earn a **1,000-point bonus**. Consecutive hits build a multiplier up to 4×, and golden aircraft are worth extra points. End-of-round grades reflect accuracy.

## Controls

| Action | Keyboard / mouse | Touch |
|---|---|---|
| Aim | Arrow keys or move the pointer | Drag on the playfield |
| Fire | Space or click | Tap the playfield or FIRE |
| Pause / resume | P or Escape | Pause button |
| Mute | M | Sound button |
| Full screen | F | Full-screen button |
| Change landscape | [ and ] or the selector | Landscape selector |

## Progress

High score and career totals are saved locally in the browser using `localStorage`. They are not uploaded to a server.

## Repository

The playable release is currently maintained as the single bundled `RF-Hunter.html` file.