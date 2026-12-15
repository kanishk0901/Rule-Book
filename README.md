# Rule Book

A first-person horror game about working the last seven night shifts at a railway station in the Western Ghats, India.

![The yellow Koyal Halt station board under the footbridge at night](screenshots/koyal-halt.png)

Koyal Halt closes on Sunday. You start work at 11 on Monday night. The book on the desk tells you which trains to expect, what to do if somebody knocks on the shutter, and when to leave the door shut.

The first train on your sheet is the 23:40 Mail, due on Platform 1. You have time to learn the way from the booking office to the signal box. I want that walk to feel very different on the way back.

[Screenshots](docs/station.md) · [Development log](DEVLOG.md) · [Current build](docs/player-systems.md) · [Roadmap](ROADMAP.md)

## Where the game is now

**15 December 2026 · Phase 4 · Getting Monday night working**

I’m building Rule Book in Unreal Engine 5.9 using C++ and Blender. A friend is helping me with the game. We’ve walked around Koyal Halt together on two PCs. Now I want to see if we can run the place together.

You pick one of six workers by taking a lantern off the rack. Switch on the desk lamp, print Monday’s sheet and pull it out of the printer. That last part starts the clock for everyone. The trains are still on paper, so for now I’m using the ledger to run through the night.

[Latest devlog](DEVLOG.md) · [What I’m still testing](docs/player-systems.md#test-notes)

| The waiting hall | The covered footbridge |
| --- | --- |
| [![Wooden benches under the departures board](screenshots/waiting-hall.png)](screenshots/waiting-hall.png) | [![Lamps reflected in wet tiles along the footbridge](screenshots/footbridge.png)](screenshots/footbridge.png) |

The latest build passed a late-join test on my PC. Next we’ll try the same thing on two machines, with the joining player at the desk. I’m aiming for solo play or a crew of up to six. I haven’t tested a full crew yet.

## What’s here

This is the public development log. The screenshots come from the station build just before the player controls went in. The [waiting hall comparison](DEVLOG.md#the-waiting-hall) shows what changed between passes.

The Unreal project is private. There’s no public game download yet. To browse all ten captures offline, [download the gallery and notes](https://github.com/kanishk0901/Rule-Book/archive/refs/heads/main.zip), extract the ZIP and open `index.html` in a browser.
