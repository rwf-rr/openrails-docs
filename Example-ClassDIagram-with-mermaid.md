```mermaid
---
config:
    layout: grid
    grid:
        placements:
            TrackSections: {row: 1, columns: 1 }
            TrackShapes: { row: 1, column: 2 }
            TrackSection: { row: 1, column: 2 }
            TrackShape: { row: 2, column: 2 }
            ShapeIdx: { row:3, column: 2 }
---
%% the above config has no effect on the diagram            

classDiagram
    class TrackSections { 
        int maxIndex
    }
    class TrackSection {
        int index 
    }
    class SectionSize {
        float gauge_m
        float length_m
    }
    class SectionCurve {
        float radius_m
        float angle_d
    }
    class SectionSkew {
        float skew_angle_d
    }
    TrackSections "1" --> "0..*" TrackSection
    TrackSection "1" --> "1" SectionSize
    TrackSection "1" --> "0..1" SectionCurve
    TrackSection "1" --> "0..1" SectionSkew

    class TrackShapes {
        int maxIndex
    }
    class TrackShape {
        int index
        string Filename
        int NumPaths
        int MainRoute
        fload ClearanceDist_m
        bool TunnelShape
        bool RoadShape 
    }
    class ShapeIdx {
        int num_shape_refs
        float x_pos
        float y_pos
        float z_pos
        float initial_angle_d
        int-list section-index
    }
    TrackShapes "1" --> "0..*" TrackShape
    TrackShape "1" --> "1..*" ShapeIdx
    ShapeIdx --> TrackSection
```
