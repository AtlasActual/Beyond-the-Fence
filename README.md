# Beyond the Fence

> **More missions. More ways to specialize. More reasons to fear the jungle.**

**Beyond the Fence** is a player-focused expansion of [Across the Fence](https://github.com/Savage-Game-Design/Across-the-Fence) for **Arma 3: S.O.G. Prairie Fire**. It keeps the tense, behind-enemy-lines recon that made the original special, then builds it into a fuller MACV-SOG campaign with distinct operations, a living area of operations, meaningful roles, and consequences that follow the team from insertion to extraction.

If you enjoyed Across the Fence, this is the version to deploy with.

## What makes it Beyond the Fence?

| | Original *Across the Fence* | **Beyond the Fence** |
| --- | --- | --- |
| **Mission loop** | Dynamic reconnaissance and site scouting | Recon is only the beginning: run purpose-built rescue, prisoner-capture, reinforcement, and scouting operations |
| **Operations** | A familiar recon assignment | **Bright Light**, **Prisoner Snatch**, **Hatchet Force**, and expanded Scouting missions, each with its own objectives, pacing, and rewards |
| **The jungle** | Enemy territory to navigate | A living AO with civilians, wildlife, road and river traffic, work parties, bicycle couriers and convoys, checkpoints, and wire-tap opportunities |
| **Stealth and pressure** | Stay quiet and get home | Radio check-ins, enemy jamming, civilian reporting, tracking, alertness, and compromised LZs make every decision carry weight |
| **Your operator** | Broad character progression | Deeper role identity, advanced training, expanded active and passive skills, saved skill presets, and skill respec support |
| **Team tools** | Standard mission support | A skill wheel, immediate-extraction controls, RON voting, enhanced radio support, CAS options, mortar pressure, and mission-aware UI |
| **Debrief** | Survive and earn XP | Operation-specific milestones recognize what your team actually accomplished—rescues, captures, site intelligence, casualties, and more |

This is not a cosmetic fork. Beyond the Fence changes what a deployment can become: the team you reinforce may be hanging on by a thread, the extraction zone may already be compromised, and the quiet village you pass may be deciding whether to report you.

## Choose your operation

### Bright Light — bring them home

Search for a missing SOG operator or downed pilot. Track the scene, follow the evidence, secure the survivor, and get them to the helicopter before the NVA closes in.

### Prisoner Snatch — take the officer alive

Find a senior PAVN officer, incapacitate—not kill—the target, then carry the prisoner through hostile territory to extraction for interrogation.

### Hatchet Force — answer a team in contact

Race to a recon team under attack, stabilize the situation, and pull every survivor out. The longer you take, the worse their odds become.

### Scouting — recon with a purpose

Photograph equipment, investigate enemy activity, locate officers, follow tracks, and turn observations into intelligence. Quiet, patient teams are rewarded.

## A more dangerous, more believable AO

The forest is no longer just scenery between objectives. Beyond the Fence populates each mission with activity that you need to read, exploit, or avoid:

- Civilians, traffic, animals, work parties, and checkpoints make routes feel inhabited—and can expose you.
- Wire taps and radio intelligence offer opportunities, while missed check-ins and radio jamming create real operational pressure.
- Enemy tracking, alertness, patrol behaviour, and compromised landing zones punish sloppy movement and predictable extraction plans.
- Mission milestones give the debrief meaning: it matters whether you recovered the survivor, captured the officer, photographed the vehicles, or got the whole team home.

## Become the operator your team needs

Build a character around the job at hand. Beyond the Fence expands skills across combat, reconnaissance, medical, RTO, team-leader, and tail-end specialties, with active abilities alongside passives that change how you play.

Examples include jungle survival and tracking, trap detection and disarmament, casualty care, body concealment and booby traps, target folders, radio intelligence, air-support coordination, and emergency extraction tools. Save loadouts as skill presets, experiment with builds, and respec when the next operation calls for a different approach.

## Getting started

1. Install **Arma 3** and the **S.O.G. Prairie Fire** CDLC.
2. Download the appropriate [Beyond the Fence release](../../releases), or use the source-build instructions below.
3. Join a Beyond the Fence server, form a recon team, build your operator at the TOC, and create or join an operation at the tactical map.

Beyond the Fence supports solo play and cooperative teams of up to 20 players per mission. The default team size is six—the classic recon-team experience—but server hosts can configure it.

## Optional mod compatibility

### S.O.G. Nickel Steel — optional, enhanced fire support

Beyond the Fence does **not** require S.O.G. Nickel Steel for its core campaign. It is soft-compatible with Nickel Steel: loading it expands the arsenal with additional weapons distributed throughout the progression trees, so those unlocks are earned naturally alongside your operator's other specialisations—not simply handed out at the start. Qualified RTOs also gain access to AC-119K Stinger support, including an orbit pattern and a bomb run, through the Nickel Steel branch of the skill tree.

Run without Nickel Steel and the rest of Beyond the Fence—its operations, progression, skills, AI pressure, extraction, and standard Prairie Fire support—remains available. Nickel Steel-specific weapons and skills should be used only when the server and every player have Nickel Steel loaded.

### Task Force Radio — optional and mission-aware

[Task Force Radio](https://github.com/michail-nikolaev/task-force-arma-3-radio) is also optional. Beyond the Fence detects TFAR at runtime; without it, the TFAR-specific systems quietly stay out of the way and the mission continues to work normally.

With TFAR loaded, the mission treats radio discipline as part of recon:

- The arsenal preserves TFAR radios instead of filtering them from player loadouts.
- TFAR radio backpacks count as a team radio for extraction requests.
- Sustained direct speech can draw nearby enemy attention, with the danger scaled to the TFAR voice-volume setting.
- Prolonged radio transmissions can be intercepted, raising the mission's alertness level.
- Enemy radio-jamming sites degrade both short- and long-range TFAR transmission distance; the closer you are, the worse it gets.

TFAR is therefore not merely supported—it adds another layer to the stealth game. Keep chatter brief, use the right voice level, and clear a jammer before you expect reliable comms.

## Development and self-hosting

> **Build-status disclaimer:** The mission `.pbo` build is the only build path that has been tested. The client/server addon-mod path is included for development, but has **never been tested** and should be treated as experimental. Use the mission `.pbo` for a playable server.

The repository can be built as a mission or as client, server, and mission mods.

### Prerequisites

- Python 3.12 or later (the Windows MSC build)
- [HEMTT](https://hemtt.dev/) for packed mod builds
- Arma 3 with S.O.G. Prairie Fire for testing

Copy `build/config.example.py` to `build/config.py` and point it at your local Arma paths. For server administration, also copy `build/arma_server.example.hpp` to `build/arma_server.hpp` and set your Steam64 ID.

```powershell
# Build a mission folder (add --overwrite when rebuilding)
python3 build/run.py build

# Experimental: build addon-mod folders; add --pack to create PBOs with HEMTT
python3 build/run.py build --mod --pack

# Run a local development client and server
python3 build/run.py launch dev --mod
```

Use `python3 build/run.py --help` for all build and launch options.

## Disclaimer

This version of Beyond the Fence was completed in March 2026 and has not been actively developed since. I decided to release it because I played it with friends and found it stable, enjoyable, and a meaningful improvement over the original Across the Fence experience.

A great deal of time and effort went into this project, and I believe it is worth sharing with the community. However, please do not expect active support, updates, or fixes in the near future. I am currently too busy to maintain it properly. For that reason, it is being released here rather than on the Steam Workshop.


## Credits, lineage, and licence

Beyond the Fence is an independently maintained fork built on the excellent foundation of [Savage Game Design's Across the Fence](https://github.com/Savage-Game-Design/Across-the-Fence). The original project and the creators of the S.O.G. Prairie Fire experience deserve the credit for that foundation.

The project is licensed under the [Arma Public License Share Alike](LICENSE-APL-SA.txt). Additional retained-script attribution is listed in [CREDITS.md](CREDITS.md).

---

*The comparison above refers to the Across the Fence baseline included before the Beyond the Fence mission integration; it is intended to explain the gameplay scope of this fork, not to diminish the original project.*
