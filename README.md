# HARROW 1917

An original turn-based squad tactics prototype set in 1917, during an alien occupation of the Western Front.

The whole game is one self-contained file, `index.html`, with three.js r158 (MIT, see `three.LICENSE.txt`) inlined. Open it in a browser, or serve the folder from any static host. It's deployed with Cloudflare Pages: no build command, output directory `/`.

- **War map:** a globe with regional dread and expiring Harrow contacts. Space advances time.
- **Base:** the cellars under Ferme Haute, with a lab (3 research tiers), a workshop, barracks (loadouts, promotions, skills) and rooms you can dig out.
- **Classes:** Soldier, Scout, Medic, Engineer and Sniper, each with active and passive skill choices.
- **Missions:** Assault, Defend (hold for 8 turns against waves) and Capture (hold the spire). Maps include Flanders mud, a ruined village, desert, winter forest and alpine rock.
- **Look and sound:** pixel-art render, chiptune themes built on the C-A-A-E-D-C-A-A leitmotif, and 8-bit voice barks.

The campaign saves in the browser's localStorage. `backups/` holds the earlier 2D and chunky-pixel builds.
