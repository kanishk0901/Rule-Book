# Development roadmap

[Rule Book](README.md) / [Development log](DEVLOG.md) / [Prototype controls](docs/player-systems.md)

**15 December 2026** · I’m working on Phase 4. My next test is to stand on the platform while my friend runs the booking office and see if we agree on what’s happening.

## Built so far

| Phase | Work | Current state |
| --- | --- | --- |
| 1 | Project setup | Windows editor build, C++ project and Blender import pipeline. |
| 2 | Koyal Halt | Station house, island platform, tracks and service passage. |
| 2.5 | Station expansion | Four platform faces, two covered bridges and two subways. |
| 2.6 | Station detail | Trilingual signs, office fittings, weathered surfaces and night lighting. |
| 3 | First-person prototype | Lantern selection, the book, movement and shared crew state. We connected and explored the station on two PCs. |
| 4 | Working the station | Six animated workers, a shared shift clock, printer, ledger, power controls, gates and camera feeds. Testing in progress. |

## Before the first train

- [x] Run Monday’s timetable through to dawn in an accelerated solo test.
- [x] Join after the host takes the printout and check the shared state on one PC.
- [ ] Repeat the shift on two PCs with the same build. Check the controls from both sides.
- [ ] Check the first launch for missing materials and walk all six subway entrances.
- [ ] Check how each worker holds the lantern and book while moving. Measure the cost of the mirrors and camera feeds.

[Full playtest list](docs/player-systems.md#test-notes)

## Coming up

**5 · Run the first train.** I have early models for a locomotive and a coach. They’re still outside the game. I need to sort out proportions and door clearance before I can bring the 23:40 Mail into Platform 1. Work through headlights, wheel noise, stopping distance and the route controls in the signal box. Add the goods service and unscheduled arrivals.

**6 · Design the hauntings.** Try the encounters in their rooms. Each one needs a warning the player can notice and a way to respond. The shortlist stays private to avoid spoilers.

## The rest of the week

| Phase | Goal |
| --- | --- |
| 7 · Rules | Track mistakes, changes to the book and consequences that carry over to the next shift. |
| 8 · Campaign | Build Monday through Sunday, with a different sequence of jobs each night. |
| 9 · Story | Add the last bus, crew performances, discoveries and endings. |
| 10 · Co-op and menus | Build on the prototype host and join controls. Finish reconnects, save games and the menu flow. |
| 11 · Visual and sound pass | Revisit the landscape, distant scenery, character animation, lighting and spatial audio. |
| 12 · Performance and release | Profile crowded views, build graphics presets, test full runs and package for Windows. |

The performance goal is **30–40 FPS on a GTX 1660** with a lower graphics preset. That’s a target for the final pass. The current work uses the high-detail station, and I haven’t measured that target yet.

The later phases are a working plan. There’s no release date set.
