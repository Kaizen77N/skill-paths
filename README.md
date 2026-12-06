# Skill Paths app

Plain HTML, CSS and JS with no dependencies and no network calls, built from `../discovery/Decisions.md`. Live at https://kaizen77n.github.io/skill-paths/ (GitHub Pages).

- `index.html`: the whole app: the constellation home, path panels, logging sheet, results history, path rules, feedback (synthesized sound, particles, haptics), and backup export/import
- `manifest.webmanifest`, `icon-*.png`, `icon.svg`, `sw.js`: what makes it an installable, offline-capable web app (`icon-*.png` are made by `../tools/make_icon.py`)

Data lives in the browser's localStorage on each device. Use the ••• menu to export or import a backup file to move it between iPhone and Mac.

## Screens
1. **Today** (2026-12-06): two path cards for pull-up and handstand. These now open as panels from the constellation.
2. **Constellation home** (2026-12-06): every path around a central "You" node, in five sectors (Strength, Bodyweight, Mobility, Rehab, Explosive). Drag to pan, pinch or wheel to zoom, tap a path to open its panel. Pull-up and handstand are live; the other 31 paths are the coach's draft, shown as not started or locked with their gate. Below the tree are the Kaizen mark (lit by any real progress today, with a 7-day row and no streaks) and the next-steps strip (quick wins plus the next milestone).

3. **Winding trail** (overnight 2026-12-06): tapping a path flies the camera into it, and the path unfolds as a trail climbing from its first stage to the goal. Medallions have depth; cleared stages show dated evidence; the current stage glows with its Log button and mastery goals; future stages fade. Scrolling has parallax, and stages grow as they pass the middle of the screen. Cards are measured and placed so none overlap or run off screen. It replaces the old path panel.
4. **Overall level** (overnight): XP from stages (20), baselines (10), mastery goals (30), levels (100), goals (300), Kaizen days (15) and mystery challenges. Levels rise on a curve (60 + 40·n XP per level). XP is shown as the gold ring around "You" and the header chip, every gain floats a "+XP", and crossing a level plays its own moment. XP is recomputed from the record, so Undo and removals take it back.
5. **Mystery challenges** (overnight): a hidden pool of 56 challenges in `mystery.js`, in four rarities (Common, Rare, Epic, Legendary). After real progress there's a hidden chance one appears as a glowing orb in the tree and a card in the next-steps strip. Tap to flip the card and reveal it, then accept, switch (once), postpone or decline. Timed challenges get a countdown; try-limited ones track misses; losing lets you retry later or let it go (a little XP for trying). Winning gives XP and lights Kaizen.
6. **3D feel** (overnight): glossy sphere highlights on lit nodes, and the tree tilts with your drag and springs back on release.

7. **Every path loggable** (overnight, second round): all 41 paths can be logged, starting where you can prove your level; clearing a later stage implies the earlier ones.
   - Strength is logged as kg × reps, mobility in cm, degrees or seconds, and qualitative stages as Cleared.
   - Explosive targets are percentages of your first baseline.
   - Each path's middle stage is its level and its last stage is its goal; both wait for a reviewed video.
   - Rehab logs carry the green/yellow/red body check: green clears, yellow holds, red pauses the path until a green session.
   - Gate tests (squat, deadlift, pistol, bridge) are confirmed once and give +50 XP.
8. **Branches**: Pull-up forks into muscle-up, weighted pull-up and one-arm pull-up; Handstand forks into press to handstand and handstand push-up. They unlock when the parent goal is done. "Make focus" lights one branch and dims the rest without locking them.
9. **Suggested goals** (marked "suggested"): L-sit to V-sit, tuck front lever, Nordic curl, Copenhagen plank, plus the branch paths.
10. **Motion**: twinkling stars, shooting stars, energy flowing along lit paths, and the trail tilting as you scroll. Only started paths glow at their current stage.

11. **3D trail and fly-in** (2026-12-06, morning): the trail is a road on a tilted ground plane, projected every frame so the road, beams, halos and cards line up. Stages stand on it, shrink and fade with distance. Tapping a path tips the tree forward and dives into it with warp streaks; the road rises flat, tilts into 3D and the camera travels up it to the current stage. Level-ups and the goal are gold diamonds or a trophy with light beams, ground halos, gold-framed cards and their XP reward. The stars drift slowly.

12. **Continuous travel and a path through space** (2026-12-06, later): tapping a path, the same path lifts out of the tree and stretches into the 3D trail while the tree falls away (Back reverses it). No grid; the road is a band of light among stars and nebula. Steps between stages (e.g. 6, 7 reps) light up as your best passes them. Branches are no longer on the overview; they fork from the goal inside their parent's trail. A postponed mystery challenge leaves the overview.

13. **Gestures in a path**: scroll back past the start to pull the camera back to the overview; swipe sideways (or arrow keys and side buttons on a computer) to the neighbouring path in the same category.

14. **Several skill trees and the reward core** (2026-12-06, evening): Physical, Stunting and Coaching are separate trees around the same "You". At whole-tree zoom a sideways swipe flies to the next tree (zoomed in, a drag still pans); the switcher at the top, arrow keys and a sideways trackpad scroll do the same. Each tree has its own level from its own paths, and its own colour. Stunting and Coaching are drafts (`../discovery/Trees-draft.md`). When the XP ring fills, "You" turns gold and says Level up; tapping it (or the header chip) claims the level with a big moment. Undo can take a claimed level back.

15. **Character sheet** (2026-12-06, late): tap "You" in the header or the centre of the tree. An RPG hero page: avatar frame (placeholder), name, class from your top two stats, a chosen title, level and XP. A six-stat radar (STR, PWR, AGI, FLX, RES, BAL) with your past peak from all-time PRs as a dashed ghost, and the shape 1, 3 or 6 months ago. Ability bars, profile (age, height, weight trend, training and cheer years, lifts × bodyweight), strengths and weaknesses with your own notes, trait cards with perks (ADHD +25 % mystery XP, Cheer coach +5 XP per clean log with video), earned titles, XP per week, the all-time PR wall (beating a PR plays "Stronger than ever"), first-ever shapes ("More mobile than ever", +100 XP) and a trophy shelf. Personal facts are typed in on the device; the public code only holds generic templates.

## Tested in the in-app browser (390×844 and 1280×800)
Pull-up and handstand flows up to Goal completed; one mastery goal per attempt; pending-video lock-in; Undo (it also takes back the Kaizen mark); personal bests; reload persistence; backup export and import; mute; press states; results history with removal. Constellation: 33 paths and 169 nodes render; a real tap opens the right panel; a real drag pans; zoom and recenter work; locked paths explain what opens them; logging from the panel and from the strip both work.

## Not yet verified
- On a real iPhone: pinch-zoom feel, haptics, safe areas.
- Reduced-motion emulation. The code paths exist but were not emulated.
- Screens smaller than 390×844, e.g. iPhone SE.
