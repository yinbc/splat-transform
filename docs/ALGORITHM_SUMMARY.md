# Algorithm Summary: splat-transform LOD Command

## Command Explanation

The command `splat-transform lod0.ply --lod 0 lod1.ply --lod 1 lod2.ply --lod 2 scenes/lod-meta.json` demonstrates the Level of Detail (LOD) algorithm in splat-transform.

## What This Command Does

1. **Loads Multiple Detail Levels**: 
   - `lod0.ply` → Tagged as LOD level 0 (highest detail)
   - `lod1.ply` → Tagged as LOD level 1 (medium detail)  
   - `lod2.ply` → Tagged as LOD level 2 (lowest detail)

2. **Merges and Spatially Organizes**: Combines all splats and builds a K-d tree spatial index

3. **Creates Hierarchical Structure**: Generates a tree where each node contains different LOD levels for the same spatial region

4. **Outputs Organized Files**:
   - `scenes/lod-meta.json` - Main metadata with spatial hierarchy
   - `scenes/{lod}_{file}/meta.json` - Individual compressed SOG files per region/LOD

## Algorithm Flow

```
Input Files → LOD Tagging → Spatial Merge → K-d Tree Build → Spatial Partition → File Organization → Compressed Output
```

## Key Benefits

- **Adaptive Rendering**: Load appropriate detail based on viewing distance
- **Spatial Efficiency**: K-d tree enables fast spatial queries
- **Streaming Support**: Hierarchical file structure supports progressive loading
- **Memory Optimization**: Only load needed detail levels

## File Organization

The algorithm creates a directory structure like:
```
scenes/
├── lod-meta.json          # Main hierarchy metadata
├── 0_0/meta.json          # High detail region 0
├── 1_0/meta.json          # Medium detail region 0
├── 2_0/meta.json          # Low detail region 0
└── ...                    # Additional regions as needed
```

## Real-World Usage

This LOD system is particularly useful for:
- Large 3D scenes that need efficient streaming
- Real-time applications requiring adaptive detail
- Web-based 3D viewers with bandwidth constraints
- Mobile applications with memory limitations

For complete technical details, see:
- [English Documentation](LOD_ALGORITHM.md)
- [Chinese Documentation](LOD_ALGORITHM_CN.md)