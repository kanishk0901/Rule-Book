# Development log

[Rule Book](README.md) / [Station gallery](docs/station.md) / [Roadmap](ROADMAP.md)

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
