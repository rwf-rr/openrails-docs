# tsection.dat - File that Defines available Track and Roads

The _tsection.dat_ file defines all the track pieces (and road pieces) available to the Open Rails Train Simulator (ORTS) and its associated editors.
It has its origin in the Microsoft Train Simulator (MSTS).

The latest version may be obtained from [TrainSim.com](https://trainsim.com/forums/), file-id [88841](https://trainsim.com/forums/filelib/search-fileid?fid=88841).
As of writing, the latest version is build 60.

There actually are two tsection.dat files, one in the GLOBAL folder and one in a route's folder.
The former defines the track available to all routes, and is the focus of this document.
The latter defines additional track used by a route. These days this is mostly dynamic track.


## Overview

The tsection.dat contains lists of TrackSection and TrackShape objects:
* __TrackSection__: Defines a piece of track for the purpose of __routing__ trains. 
  A track section is either a straight piece or a curved pieces.

  For legacy reasons, both left and right curves need to be defined, even though the other can be achieved by turning the piece by 180 degrees.

* __TrackShape__: Defines the __visual__ aspect of a piece of track (shape file) and references the track sections that combine to build the track piece.

  A complex track piece may consist of multiple track shapes.
  For example a double-slip switch may have one track shape for the fixed rails, and a track shape for each movable part.

The track database of a route will refer to track shapes to build the route and associated signalling circuits.
The world files refer to the track shapes to present the track on screen.
Route creators use the shape file name to place track pieces.

## Track Sections

```TrackSections ( max-index list-of-TrackSectionBlocks )```

The TrackSections token defines the list of track sections.
It includes the largest index and a list of TrackSection blocks.
The TrackSection indices do not need to be contiguous, and have no direct relationship to TrackShape indices.

```text
TrackShape ( index
    SectionSize ( gauge length )
    SectionCurve ( radius angle )    # conditional, for curves only
)
```
* __gauge__: The track gauge, in meters. When 0 (zero) the default gauge will be used. TODO: which default
* __length__: For straight track only, the length of the track in meters. 0 (zero) for curves.
* __radius__: For curves, the radius in meters.
* __angle__: For curves, the angle in degrees that the curve covers. Curves are defined by angle, not length.

A few legacy TrackSection blocks also include the following tokens, which are not used by ORTS:
* SectionSkew ( angle_d ) : Skews the piece of track by the defined angle.
* WaterScoop ( ) : Unknown purpose.

Furthermore, some legacy TrackSection blocks have track shape elements included, such as Filename, NumPaths, SectionIdx, etc.)
ORTS ignores these.

## Track Shapes

```TrackShapes ( max-index list-of-TrackShape-blocks )```

The TrackShape token defines a list of track shapes.
It includes the largest index and a list of TrackShape blocks.
The TrackShape indices do not need to be contiguous, and have no direct relationship to TrackSection indices.

```text
TrackShape ( index
    Filename ( shape-file-name )
    NumPaths ( number-of-paths )          # defaults to 1
    SectionIdx ( num-refs x y z angle section-idx-1 ... )    # repeated, number-of-paths times
    MainRoute ( index-of-main-path )      # conditional, when NumPaths is > 1
    ClearanceDist ( distance )            # conditional, for junctions and crossings
    TunnelShape ( )                       # optional, indicates that the track is in a tunnel
    RoadShape ( )                         # optional, indicates that the shape is a road, not a rail-tack.
    ORTSRackShape ( )                     # optional, indicates that the track has a rack for traction; ORTS only
)
```
* __shape-file-name__: The name of the shape (.s) file. Assumed to be in GLOBAL\Shapes.
* __number-of-paths__: The number of SectionIdx blocks. Complex track will have more blocks than there are paths through the track piece.
* __num-refs__: The number of track sections referenced.
* __x,y,z__: The location offset where the path is anchored. Relative to where the shape is placed in the world file.
* __angle__: The angle the start of the path is offset. For example for a 90 degree crossing, one path could have -45 and the other 45.
* __section-idx__: The index of the TrackSection that is part of the path. Repeated num-refs time.
* __index-of-main-path__: The index for the SectionIdx block that represents the main route. Usually 0 or 1.
* __distance__: The distance, in meter, until a train clears a diverging or crossing track.

TrackShap blocks also include MSTS-only tokens that are not used by ORTS.
* ManualJunctionShape ( ): presumably indicates that the switch cannot be thrown by the signaling system.
* CrossoverShape ( ): indicates that there are crossing tracks. Not needed for simple junctions.
* XoverPts ( num-points XoverPt ( x y z ) ... ): Defines the location offset where tracks cross.

Path and Route mean the same in this context, but do not necessarily reflect the path a train could take through a track piece.
Each SectionIdx block is a path. A path represents one or more TrackSection stitched together.

In a track shape with multiple paths, the paths do not necessarily have to connect.
An example of unconnected paths would be a dual track shape.

A simple junction shape has two paths, the straight path and the diverging path.
However, many junctions (and complex track shapes) are composed of more paths.
A junction could have two paths for the fixed rails, and an additional path for the points (moving part).

## Naming Convention

Kuju established a naming scheme for the original track shapes (shape files).
Much of the newer track shapes follow the same scheme.

Example straight: A2t10mStrtTun.s (A 2t 10m Strt Tun)
* A: track system (see below)
* 2t: two tracks (parallel)
* 10m: 10 meters long
* Strt: straight
* Tun: in tunnel (shape has tunnel walls)

Example curved: A1t1500r10d.s (A 1t 500r 10d)
* 500r: radius of 500 meters
* 10d: arc of 10 degrees

Example junction: A1tPnt10dLft.s (A 1t Pnt 10d Lft)
* Pnt: points (switch, turnout)
* 10d: diverging at 10 degrees
* Lft: diverging left

Junctions and more complex shapes are less consistent with the basic naming. Common items are:
* Yard: yard junction, usually a sharper curve for the diverging route
* SglSlip: single slip switch; a crossing with one additional diverging route
* DblSlip: double slip; a crossing with two additional diverging routes
* End: short track pieces to complete a junction to a length that fits standard track arrangements
* Xover: two tracks crossing (usually includes the angle)

## Track Systems

The original track system was created by Kuju. There are 250 TrackShape blocks (249 shape files) attributed to Kuju.
The MSTS release included additional third-party track shapes, totalling 11861 TrackShape blocks (11827 shape files).
Some newer track systems replace the existing track shapes, others add new shapes.

The most common track systems are:

__XTracks__:
* Original track systems developed in 2002-2007 to support new route development. 
* Most complete track system in terms of track sections offered, but also the least visually accurate.
  Most turnout pieces lack guards or frogs, the track spacing (5m) is too wide for most railroads, and the rail profile is a square box and ballast is flat.

__MTracks__:
* An extension of XTracks, but with more realistic track spacing (4m) and curve geometry. 
* Most turnouts have guards and frogs. The rail profile is a square box and ballast is flat.
* Shape files start with "m_".

__ATracks__:
* A 1:1 replacement for XTracks and MTracks, with is a more visually accurate rail profile and sloped ballast profile, with guards and frogs at turnouts.
* Uses open source scripts and Blender for generating new pieces.
* Version 2 is in the works (as of late 2026).

__Scalerail__:
* A standalone system developed in 2005-2007. Used by many MSTS routes.
* It has a more visually accurate rail profile and sloped ballast, with guards and frogs at turnouts, and many have working switchstands.
* There is a companion ScaleRoads package with roads.
* Shape files start with "SR_".

__USTracks__:
* Upgraded USA track shapes similar to some XTracks shapes. Highly detailed, including frogs, guards, etc. Some turnouts have working switchstands.
* Requires some advanced understanding of route building to execute the replacement, usually done after a route is completed.
* Shape files start with "US1_" or "US_3" (newer version).

__DBTracks__:
* Similar to USTracks, but for German track.

__YTracks__:
* German junctions (switches/points/turnouts) from the 1930s. Compatible with XTracks.
* Shape files start with "Y" and follow the original naming convention.

__ZTracks__:
* European metric track.
* Shape files start with "Z" or "M".


## Simple Example - A1tPnt10dLft.s

A1tPnt10dLft.s, TrackShape 72, is a simple junction diverging to the left.

![A1tPnt10dLft.s - Simple Left-Diverging Junction](./images/simple-junction-left.jpg)

```
TrackShape ( 72
  FileName ( A1tPnt10dLft.s )
  NumPaths ( 2 )
  MainRoute ( 1 )
  ClearanceDist ( 26 )
  SectionIdx ( 2 0 0 0 0 183 175 )
  SectionIdx ( 1 0 0 0 0 179 )
)

TrackSection ( 183
 SectionSize ( 1.5 1.51059 )
)

TrackSection ( 175
 SectionSize ( 1.5 0 )
 SectionCurve ( 164.0639 -10 )
)

TrackSection ( 179
 SectionSize ( 1.5 40 )
)
```
* The main route is a simple straight track of 40 meters length.
* The diverging route consists of two sections, a straight track of 1.5 meter, overlapping the main path, 
  and a curved track with a radius of 164 meters and turning 10 degrees left.

The following is a logical diagram of the junction. The lines represent the track center.

![Junction Schematic](./images/simple-junction-left-schematic.jpg)

Green is the main route. Red and orange is the diverging route.

<span style="color:grey">last updated: 2026-12-10</span>
