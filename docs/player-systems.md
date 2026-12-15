# The booking office

[Rule Book](../README.md) / [Development log](../DEVLOG.md) / [Roadmap](../ROADMAP.md)

**Phase 4 · Windows prototype · 15 December 2026**

I’m using Monday night to test the booking office. One person can start the shift. The interesting bit is what the next person sees when they walk in.

## One hook, one worker

A player can reach a lantern from 2.35 metres away with a clear line of sight. The server checks the reach and handles the claim. One bit per hook records which of the six lanterns are taken. Everyone gets the same rack state, including somebody who joins after the first bell.

The six hooks now belong to Sharath, Golu, Priyansh, Shirley, Sagar and Paras. I’ve replaced the placeholder crew with animated characters. The local player sees a sleeve, a glove and the lantern. Other players see the worker carrying it. The hand follows a turn a little late, and the lantern handle swings past centre when you stop. Reduced motion switches off that extra movement.

## Starting the clock

Turn on the green lamp, then look for the printer beside the phone. Press E once to print and again to take the sheet. That starts the clock for everyone.

The three switches on a plate control lights, fans and sockets separately. I can change the fan speed, open the breaker cabinet and use the key from the desk on the subway gates. The police room has six camera views. The TV can cycle through them too.

## Monday’s sheet

| Time | Train | Service | Platform |
| --- | --- | --- | --- |
| 23:40 | 216 | Mail | 1 |
| 03:10 | 804 | Goods | 3 |

The book opens to Monday. The inside cover has the standing orders. Reading slows the world in a standalone session. In co-op, one player can read while the others keep moving. For now the clock waits at each train time until someone makes an entry in the ledger. I’m using that pause to rehearse the shift while I work towards actual arrivals.

## Controls in the prototype

| Input | Action |
| --- | --- |
| Mouse and WASD | Look and walk |
| Left Shift / Left Ctrl | Sprint / crouch |
| E | Take a lantern, read at the desk or use the control in view |
| Right mouse button | Raise the lantern |
| F | Cover or uncover the light |
| B / Tab | Open or close the book / turn the page |
| N | Open the crew panel for hosting or joining |
| M | Open the controls panel or save and close it |

In the panel, **1** and **2** change the field of view between 75° and 110°. **3** and **4** change head bob and lantern sway independently. **5** toggles reduced motion. **6** and **7** switch sprint and lantern raise between hold and toggle.

## What to listen for

Each hook has a different bell note. I’m checking the change in footsteps between stone, tile, metal and gravel, and how the rain sounds under a tin roof. The rain falls away as you go down into the subway.

## Test notes

The Windows editor build compiled. Read-only checks on the station map found floor support and space at all six starts, clear approaches to the six lanterns and the desk book, and enough room at both platform doors. Both rain loops loaded with looping enabled.

- [x] Connected on two PCs in the earlier multiplayer build.
- [x] Used the lamp, printed the sheet and picked it up in the local Phase 4 test.
- [x] Joined that session from a second game instance on the same PC and checked the lamp, sheet and worker.

Still on my list for the current build

- [ ] Start with a cold cache on the second PC and check the bridge, tracks and luggage trolley.
- [ ] Let the joining player run the desk. Compare the clock and board on both screens after a power cut.
- [ ] Check all six gates for clearance and watch the stair lining for flicker.

- [ ] Stand on each side of the desk and check when the reading prompt appears.
- [ ] Cross a footbridge, come back through a subway and check the camera on the stairs.
- [ ] Walk out from under a canopy. Listen for a hard cut or an obvious repeat in the rain.
- [ ] Have two players reach for the same hook. Only one should get the lantern.
- [ ] Join a shift in progress, check the names on the rack, then disconnect and verify that the hook reopens.
- [ ] Open the book in one window while another worker walks away with a raised lantern.
- [ ] Repeat with a full crew and measure frame time on the longest platform sightline.
