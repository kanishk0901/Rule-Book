# Rule Book

A first-person horror game about working the last seven night shifts at a railway station in the Western Ghats, India.

![The yellow Koyal Halt station board under the footbridge at night](screenshots/koyal-halt.png)

Koyal Halt closes on Sunday. You start work at 11 on Monday night. The book on the desk tells you which trains to expect, what to do if somebody knocks on the shutter, and when to leave the door shut.

The first train on your sheet is the 23:40 Mail, due on Platform 1. You have time to learn the way from the booking office to the signal box. I want that walk to feel very different on the way back.

[Screenshots](docs/station.md) · [Development log](DEVLOG.md) · [Current build](docs/player-systems.md) · [Roadmap](ROADMAP.md)

## Where the game is now

**14 December 2026 · Phase 3 · First-person prototype**

I’m building Rule Book in Unreal Engine 5.9 with C++ and Blender. The station has four platform faces, two footbridges and two subways. Right now I’m working on what it feels like to move through it with a lantern in one hand.

The latest build starts in the booking office. Taking a lantern signs you in as one of six workers. Each hook rings a different note. You can cover the light, read Monday’s orders and walk the station. The trains on the departure board are still just entries on a board.

| The waiting hall | The covered footbridge |
| --- | --- |
| [![Wooden benches under the departures board](screenshots/waiting-hall.png)](screenshots/waiting-hall.png) | [![Lamps reflected in wet tiles along the footbridge](screenshots/footbridge.png)](screenshots/footbridge.png) |

The Windows editor build compiles. The next test is a two-player shift, starting with both players reaching for the same lantern. The target is solo play or a crew of up to six. Multiplayer, frame rate and the full week of shifts still need work.

## What’s here

This is the public development log. The screenshots come from the station build just before the player controls went in. The [waiting hall comparison](DEVLOG.md#the-waiting-hall) shows what changed between passes.

The Unreal project is private. There’s no public game download yet. To browse all ten captures offline, [download the gallery and notes](https://github.com/kanishk0901/Rule-Book/archive/refs/heads/main.zip), extract the ZIP and open `index.html` in a browser.
