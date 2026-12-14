# The booking office

[Rule Book](../README.md) / [Development log](../DEVLOG.md) / [Roadmap](../ROADMAP.md)

**Phase 3 · Windows editor build · 14 December 2026**

The first thing a player should be able to do is walk up to a hook, take a lantern and read the book. This page describes the current prototype and the checks still to run.

## One hook, one worker

A player can reach a lantern from 2.35 metres away with a clear line of sight. The server checks the reach and handles the claim. One bit per hook records which of the six lanterns are taken. Everyone gets the same rack state, including somebody who joins after the first bell.

| Hook | Worker | Night duty |
| --- | --- | --- |
| 01 | Mira D’Souza | Booking clerk |
| 02 | Kabir Ali | Signal maintainer |
| 03 | Tara Rao | Apprentice electrician |
| 04 | Joseph Kurian | Porter |
| 05 | Farah Sheikh | Relief supervisor |
| 06 | Nikhil Das | Catering attendant |

The crew models are temporary. The local player sees a sleeve, a glove and the lantern. Other players see the worker carrying it. The hand follows a turn a little late, and the lantern handle swings past centre when you stop. Reduced motion switches off that extra movement.

## Monday’s sheet

| Time | Train | Service | Platform |
| --- | --- | --- | --- |
| 23:40 | 216 | Mail | 1 |
| 03:10 | 804 | Goods | 3 |

The book opens to Monday. The inside cover has the standing orders. Reading slows the world in a standalone session. In co-op, one player can read while the others keep moving. Train arrivals and checks against the book are planned for later builds.

## Controls in the prototype

| Input | Action |
| --- | --- |
| Mouse and WASD | Look and walk |
| Left Shift / Left Ctrl | Sprint / crouch |
| E | Take a lantern or read the book at the desk |
| Right mouse button | Raise the lantern |
| F | Cover or uncover the light |
| B / Tab | Open or close the book / turn the page |
| M | Open the controls panel or save and close it |

In the panel, **1** and **2** change the field of view between 75° and 110°. **3** and **4** change head bob and lantern sway independently. **5** toggles reduced motion. **6** and **7** switch sprint and lantern raise between hold and toggle.

## What to listen for

Each hook has a different bell note. There are three footfall variations each for stone, tile, metal and gravel. The rain uses a 14-second outdoor loop and a 13-second tin-roof loop. Both sounds are synthesized. Every 0.22 seconds, the game checks for cover above the player and blends the two. The sound falls away as you go down into the subway.

## Test notes

The Windows editor build compiled. Read-only checks on the station map found floor support and space at all six starts, clear approaches to the six lanterns and the desk book, and enough room at both platform doors. Both rain loops loaded with looping enabled.

These are the next live checks.

- [ ] Stand on each side of the desk and check when the reading prompt appears.
- [ ] Cross a footbridge, come back through a subway and check the camera on the stairs.
- [ ] Walk out from under a canopy. Listen for a hard cut or an obvious repeat in the rain.
- [ ] Have two players reach for the same hook. Only one should get the lantern.
- [ ] Join a shift in progress, check the names on the rack, then disconnect and verify that the hook reopens.
- [ ] Open the book in one window while another worker walks away with a raised lantern.
- [ ] Repeat with a full crew and measure frame time on the longest platform sightline.
