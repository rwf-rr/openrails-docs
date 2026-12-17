# Track Database - .tdb File

The <route>.tdb file identifies all the track pieces used by a route.
It references track shapes and track sections in the [tsection.dat](TSection-Dat.md) file.

> This document is incomplete. It currently focuses on identifying the track (shape files) used by the route.

## Overview

The track database contains the following objects:

* Track Nodes: elements of the track, such as:
  * __TrVectorNode__: a stretch of track between junctions. Composed of TrVectorSections.
  * __TrJunctionNode__: a junction (points/switch/turnout).
  * __TrEndNode__: the start or end of a track. It is a marker, not actually a piece of track.
<br><br>
* Track Items: Representing object that are linked to to track, such as signals, speed-posts, stations, etc.
  * __SignalItem__: a railway signal.
  * __SpeedPostItem__: a speed post (speed limits)
  * __SidingItem__: identifies (names) a siding
  * __CrossoverItem__: a crossing of tracks (to be confirmed)
  * __PlatformItem__: identifies (names) a platform (station stop)
  * __LevelCrItem__: a level crossing (of track and road)
  * __PickupItem__: presumably a location where to pick up (or drop off) railcars
  * __HazzardItem__: (sic) ???
  * __SoundRegionItem__: a location to play a sound
  * __EmptyItem__: a placeholder

```text
TrackDB (
    Serial ( <serial-number> )     # ignored by ORTS
    TrackNodes ( <num-track-nodes> <list-of-track-node-blocks> )
    TrItemTable ( <num-track-items> <list-of-track-items-blocks> )
)
```

## Track Nodes

The track node list is contiguous (ie. no unused indices).

### Track Vector Nodes

```text
TrackNode ( <index>
    TrackVectorNode ( 
        TrackVectorSections ( <num-sections>
            <section-index> <shape-index> <wx> <wz> <wuid> <f1> <f2> <not-used> <tx> <tz> <x> <y> <z> <ax> <ay> <az>
            <next-section> ...
        )
        TrItemRefs ( <num-item-refs TrItemRef ( <tr-item-index> ) <next-ref> ... )
    )
    TrPins ( <num-in-pins> <num-out-pins> TrPin ( <tr-node-index> <side-of-node> ) <next-pin> ... )
)
```

* __shape-index__: reference to a TrackShape in the tsection.dat file. For visual presentation.
* __section-index__: reference to a TrackSection in the tsection.dat file. For track geometry.
* wx, wz, wuid: reference to a world file.
* f1, f2: flags.
* not-use: this string field, usually having the value "00" is ignored by ORTS
* tx, tz: reference to a terrain tile
* x, y, z: start location of the section within the tile.
* ax, ay, az: Starting angle of the section.

Note: X and Z refer to West->East and South->North respectively, Y represents elevation.

### Track Junction Nodes

```text
TrackNode ( <index>
    TrJunctionNode ( <not-used> <shape-index> <not-used> )
    UiD ( <wx> <wz> <wid> <not-used> <tx> <tz> <x> <y> <z> <ax> <ay> <az> )
    TrPins ( <num-in-pins> <num-out-pins> TrPin ( <tr-node-index> <side-of-node> ) <next-pin> ... )
)
```

* __shape-index__: reference to a TrackShape in the tsection.dat file. For visual presentation.
* UiD: location and angle offset of the junction shape. See above for details.
* TrPins: links to adjacent (connected) junction nodes. See below.

The track geometry is defined by the track sections that the referenced track shape refers to.

### Track End Node

```text
TrackNode ( <index>
    TrEndNode ( <not-used> )
    UiD ( <wx> <wz> <wid> <not-used> <tx> <tz> <x> <y> <z> <ax> <ay> <az> )
    TrPins ( <num-in-pins> <num-out-pins> TrPin ( <tr-node-index> <side-of-node> ) )
)
```
End nodes only have one pin. It seems that it always is the in-pin.

### TrPin - Track Node Links

A TrPin joins two track nodes. Vector nodes have two pins (one on each side).
Junction nodes have 3 or more pins. End nodes have a single pin.

```text
TrPins ( <num-in-pins> <num-out-pins> 
    TrPin ( <tr-node-index> <side-of-node> ) 
    ...
)
```

* __tr-node-index__: reference to the track node that is adjacent.
* __side-of-node__: the side of the adjacent node the connection is to. Also called _direction_.
  0 is the incoming side, 1 the outgoing side of the adjacent node.

## Track Items

The TrItemTable list is contiguous (ie. it has no unused indices). 
It contains any of the following tokens.

### Signal Item

```text
SignalItem (
    TrItemId ( 63 )
    TrItemSData ( 94.1494 00000002 )
    TrItemRData ( 494.819 933.385 -198.692 -12578 14766 )
    TrSignalType ( 00000001 1 1.18666 BNSF3Light )
    TrSignalDirs ( 1 TrSignalDir ( 446 1 1 0 ) )     # optional
)
```


## Example

to-be-added

---
_last updated: 2026-12-16_
