# HARROW 1917 — design notes (working title)

Original turn-based squad tactics game: Western Front, 1917, during an alien occupation.
Open `index.html` in any modern browser to play. No install, no build step.

Items marked **[GUESS]** are my calls. Josh, change anything.

## Setting and factions
- **[GUESS] Story.** Alien cylinders fell on Flanders in 1916. The old enemies now fight side by side: the player's section mixes British, French and German volunteers.
- **The Harrow** (the occupying alien force, an original design):
  - **Walker.** A tripod with a heat-ray (loosely after the public-domain *War of the Worlds*). It telegraphs its beam one turn ahead, the beam ignores cover, and hunkering halves the damage. It has armour 2, and Mills bombs shred that armour.
  - **Lantern.** A floating glass eye. It marks a soldier, which gives the Harrow +15 aim against that soldier. It's fragile and evasive.
  - **Hollowed.** Captured soldiers of any army, fitted with brass masks. They're the occupation's line infantry: they take cover, move up and go on overwatch.
  - **Signal spire.** An alien pylon on the map. Right now it's only scenery. It could be a later capture or sabotage objective.

## What's in v0.1 (one mission: Assault on Saint-Aubert Ridge)
- A 28×20 hand-built map with your front trench, wire belts, craters, a ruined farm, the enemy trench and a ruined village.
- **Fog of war:** unexplored areas are black and remembered areas are dimmed. You only see enemies the section can see. Units can lean one tile out to see past corners.
- **Cover:**
  - Sandbags and trees give half cover, and walls give full cover. Cover is directional.
  - **Trenches** give full cover from every side, except from point-blank range or **enfilade** (a shooter in the same straight trench line).
  - Craters give half cover from all sides.
  - A target with no cover is **flanked** and takes +35% crit chance.
- **Two actions per soldier.** Move (blue) or dash (yellow). Firing, overwatch and hunkering end the soldier's turn.
- **Classes:** Rifleman (Steady Aim), Lewis Gunner (Suppress), Bomber (3 Mills bombs that destroy cover), Stretcher-bearer (Field Dressing).
- **Enemy groups** stay idle until spotted, then scramble for cover. The AI rates cover, flanking and shot chances, and dodges heat-ray lines.
- Destructible sandbags, trees and wire, a mission debrief, and Restart.

## How the requested features layer on (proposed order)
1. **Mission types**, which reuse the tactical layer:
   - *Assault* (done): clear the area.
   - *Defend:* hold your trench for N turns while the Harrow come in waves. Craters and wire matter more here.
   - *Capture:* take and hold the signal spire for 2 turns, or capture a Hollowed alive with a new "restrain" order.
   - **[GUESS]** Later options: *Rescue* (pull civilians out of a village) and *Sabotage* (bomb a Walker in its depot).
2. **Unit customisation:**
   - Persistent soldiers with names, nationality and portrait/kit colours.
   - **[GUESS]** Promotions: Private, Lance Corporal, Corporal, Sergeant. Each rank picks 1 of 2 perks (e.g. Rifleman: *Marksman* or *Bayonet charge*).
   - A loadout slot (extra bombs, trench club, gas mask, field glasses), plus wounds and recovery time between missions.
3. **Research tiers**, run from a base (**[GUESS]** a requisitioned chateau behind the lines). Wreckage from missions pays for it.
   - *Tier 1 – Salvage:* Harrow alloy plating (+1 armour), Lantern-glass optics (+sight).
   - *Tier 2 – Reverse engineering:* the ash-rifle adapted for human hands, phosphor flares (reveal fog), "unbinding" Hollowed to free them as recruits.
   - *Tier 3 – Turning their fire:* portable heat-lances, a captured Walker as an allied unit, an assault on the Harrow cylinder.
4. **Campaign layer:** a front map of sectors, Harrow pressure that rises each month, and missions chosen per sector.

## Questions for Josh
- Should the alien faction stay "the Harrow", or do you have a name in mind?
- Do you want the mixed-nations premise (former enemies fighting together), or an all-British or all-American section?
- Difficulty: v0.1 is tuned on the hard side. Do you want easier or harder?
- When the game grows, do you want a real project setup (e.g. TypeScript + a GitHub repo) or a single HTML file for now?
