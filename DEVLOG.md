# Development log

[Rule Book](README.md) / [Station gallery](docs/station.md) / [Roadmap](ROADMAP.md)

## 15 December 2026 · Who took the printout?

I gave the printer a job. You switch on the green lamp, walk over to the table by the phone and press E. The paper sticks out. You have to take it before the clock starts.

That little gap between printing the sheet and picking it up gave me a useful co-op test. If I take the sheet and my friend joins a minute later, what does he see? Does he get another copy? Is the lamp still on?

We’d already managed to get into the station together on two PCs. For this build I ran the host and a second player on my PC, with the second player joining after I’d taken the sheet. The lamp and sheet state matched, and the right worker showed up. Next I want to swap places and watch what happens when my friend runs the desk.

### The crew

All six workers are in the game now. The first time I played an animation in a test scene, the character crumpled. The skeleton had been imported with a root scale of 100 and the animation was using 1. I fixed how the game applies that scale, then went back over the hand attachment and the book you see another player holding.

I’ve checked the imports for 38 clips. I still want to watch each worker turn on the stairs, raise the lantern and look down at the book. It’s easy to miss a bad grip when you’re the one holding it.

### The checkerboard on the bridge

During our multiplayer test, whole sections of the footbridge had the same grey squares as the bicycles and luggage trolley. I fixed the settings on 28 materials so Unreal can use them on repeated objects. I also changed the development launcher to wait for assets to finish compiling. The bridge looked right on my PC with the cache already built. The test I care about now is the first launch on the other PC.

I also reworked the stair lining at all six subway entrances to tackle the flicker. The clearance checks passed. I still need to walk down each flight with the camera moving to see if the flicker is gone.

[What works in the station and what I’m testing next](docs/player-systems.md)

## 14 December 2026 · The first shift

A bench got in the way of the book.

In the early station build I could fly the camera over the furniture. With the player standing on the floor, the bench blocks a close approach from one side of the desk. The clear approach is from the platform side. That’s the kind of thing I want to catch now, before a train puts a time limit on getting across the room.

![The ticket window on the left and the entrance to the waiting hall on the right](screenshots/ticket-hall.png)

The booking office already had six brass hooks. I’m using them for character selection while the opening scene is still on paper. Take one lantern and the name goes on the hook. Somebody joining the shift should be able to see which places are still free.

The editor build and the map checks passed. I still need to walk this route in a live session and hear how the lantern bells sit against the rain. [Player controls and test notes](docs/player-systems.md)

## The waiting hall

I kept the same red benches, chequered tiles and departures board. The easiest places to spot the changes are the ceiling fan, the paint along the lower wall and the front bench on the right.

| Earlier station layout | Detail pass |
| --- | --- |
| [![The original waiting hall with a timber fan and a single newspaper on the wall](screenshots/waiting-hall-early.png)](screenshots/waiting-hall-early.png) | [![The revised fan, wall posters, chipped paint and a folded paper on a bench](screenshots/waiting-hall.png)](screenshots/waiting-hall.png) |

Both views are from the Unreal editor. Open either image for the full capture. The camera positions are slightly different.

## Getting the station to the right size

![View down the tracks past Lost Property, from beneath the bridge](screenshots/station-overview.png)

The first version had an island platform, an office and a service passage. The expanded station has four platform faces, each 224 metres long. Platforms 2 and 3 share the island. Platform 4 sits beside the old goods shed.

There are two ways to see the same journey. On the bridge you can keep the other platforms in sight. In the subway, you lose them as soon as you go down the steps. I want to see which route people take when they’re in a hurry.

## First build

The first object I sent from Blender to Unreal was a one-metre bar with ten painted bands. It was a quick way to check scale, material slots and collision before putting a station through the same process.
