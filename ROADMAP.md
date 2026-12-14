# Development roadmap

[Rule Book](README.md) / [Development log](DEVLOG.md) / [Prototype controls](docs/player-systems.md)

**14 December 2026** · The current milestone is a walk through Koyal Halt, from signing in at the rack to returning to the office after crossing the tracks.

## Built so far

| Phase | Work | Current state |
| --- | --- | --- |
| 1 | Project setup | Windows editor build, C++ project and Blender import pipeline. |
| 2 | Koyal Halt | Station house, island platform, tracks and service passage. |
| 2.5 | Station expansion | Four platform faces, two covered bridges and two subways. |
| 2.6 | Station detail | Trilingual signs, office fittings, weathered surfaces and night lighting. |
| 3 | First-person prototype | Movement, six lanterns, the book, sound and shared crew state are in the editor build. Live testing is next. |

I’m keeping the station at its current size while I test the routes. The [playtest list](docs/player-systems.md#test-notes) starts with a single player, then two players trying to take the same lantern.

## Next three milestones

**4 · Make the station work.** Start with the shutter, desk lamp and clock in the booking office. Connect the departure board, printer, power switches, phones, mirrors and CCTV. The first check is whether the office and the platform agree about the next train.

**5 · Run the first train.** Bring the 23:40 Mail into Platform 1. Work through headlights, wheel noise, stopping distance and the route controls in the signal box. Add the goods service and unscheduled arrivals.

**6 · Design the hauntings.** Try the encounters in their rooms. Each one needs a warning the player can notice and a way to respond. The shortlist stays private to avoid spoilers.

## The rest of the week

| Phase | Goal |
| --- | --- |
| 7 · Rules | Track mistakes, changes to the book and consequences that carry over to the next shift. |
| 8 · Campaign | Build Monday through Sunday, with a different sequence of jobs each night. |
| 9 · Story | Add the last bus, crew performances, discoveries and endings. |
| 10 · Co-op and menus | Add hosting, joining, reconnects, save games and the complete menu flow. |
| 11 · Visual and sound pass | Revisit the landscape, distant scenery, character animation, lighting and spatial audio. |
| 12 · Performance and release | Profile crowded views, build graphics presets, test full runs and package for Windows. |

The performance goal is **30–40 FPS on a GTX 1660** with a lower graphics preset. That’s a target for the final pass. The current work uses the high-detail station, and I haven’t measured that target yet.

The later phases are a working plan. There’s no release date set.
