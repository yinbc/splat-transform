# Level of Detail (LOD) Algorithm for Gaussian Splats

## Overview

The LOD (Level of Detail) algorithm in splat-transform enables hierarchical organization of 3D Gaussian splats for efficient rendering at different detail levels. This document explains the algorithm principle behind the command:

```bash
splat-transform lod0.ply --lod 0 lod1.ply --lod 1 lod2.ply --lod 2 scenes/lod-meta.json
```

## Algorithm Principle

### 1. Multi-Level Input Processing

The algorithm processes multiple input files, each tagged with a specific LOD level:

- `lod0.ply --lod 0`: Highest detail splats (Level 0)
- `lod1.ply --lod 1`: Medium detail splats (Level 1) 
- `lod2.ply --lod 2`: Lowest detail splats (Level 2)

Each input file gets processed and tagged with its corresponding LOD level by adding a `lod` column to the internal data table.

### 2. Spatial Data Structure: K-d Tree Construction

The algorithm constructs a **K-d tree (K-dimensional tree)** based on the 3D centroids of all Gaussian splats across all LOD levels:

```typescript
// Construct centroid table from x, y, z coordinates
const centroidsTable = new DataTable([
    dataTable.getColumnByName('x'),
    dataTable.getColumnByName('y'), 
    dataTable.getColumnByName('z')
]);

const bTree = new BTree(centroidsTable);
```

The K-d tree enables efficient spatial partitioning and hierarchical organization of the splats in 3D space.

### 3. Hierarchical Spatial Partitioning

The algorithm recursively subdivides space using two key criteria:

#### Subdivision Conditions
A node is subdivided if either condition is met:
- **Count threshold**: Node contains more than `binSize` (512K) splats
- **Spatial threshold**: Node's largest dimension > `binDim` (16 units)

```typescript
if (node.count > binSize || (node.aabb && node.aabb.largestDim() > binDim)) {
    // Subdivide into left and right children
    const children = [build(node.left), build(node.right)];
}
```

#### Leaf Node Processing
When subdivision stops, the algorithm creates a leaf node containing splats organized by LOD level.

### 4. LOD-Based File Organization

For each leaf node, splats are grouped by their LOD level and organized into file units:

```typescript
const bins = binIndices(node, lodColumn);

for (const [lodValue, indices] of bins) {
    // Organize splats into files by LOD level
    const filename = `${lodValue}_${fileIndex}/meta.json`;
    
    lods[lodValue] = {
        file: filenames.indexOf(filename),
        offset: fileSize,
        count: indices.length
    };
}
```

### 5. Bounding Box Calculation

Each node calculates tight bounding boxes considering the full 3D Gaussian ellipsoids:

- **Position**: `(x, y, z)` coordinates
- **Rotation**: Quaternion `(rot_0, rot_1, rot_2, rot_3)`
- **Scale**: Log-encoded scales `(scale_0, scale_1, scale_2)`

```typescript
const bound = calcBound(dataTable, allIndices);
```

This ensures accurate spatial queries and frustum culling.

### 6. Optimized File Storage

#### File Binning Strategy
- **Bin size**: ~512K splats per file for optimal I/O performance
- **Directory structure**: `{lod_level}_{file_index}/meta.json`
- **Format**: Compressed SOG (Super-compressed format) for efficiency

#### Morton Ordering
The algorithm applies **Morton ordering** (Z-order curve) within each file unit:

```typescript
generateOrdering(dataTable, indices.subarray(offset, offset + fileUnit[j].length));
```

This improves spatial locality and cache performance during rendering.

### 7. Output Metadata Structure

The final `lod-meta.json` contains the complete hierarchical structure:

```json
{
    "lodLevels": 3,
    "filenames": ["0_0/meta.json", "1_0/meta.json", "2_0/meta.json"],
    "tree": {
        "bound": {"min": [x,y,z], "max": [X,Y,Z]},
        "children": [
            {
                "bound": {"min": [x1,y1,z1], "max": [X1,Y1,Z1]},
                "lods": {
                    "0": {"file": 0, "offset": 0, "count": 1000},
                    "1": {"file": 1, "offset": 0, "count": 500}
                }
            }
        ]
    }
}
```

## Algorithm Benefits

### 1. **Efficient Level-of-Detail Rendering**
- Applications can selectively load appropriate detail levels based on distance from camera
- Reduces memory usage and improves rendering performance

### 2. **Spatial Coherency**
- K-d tree structure enables efficient frustum culling
- Morton ordering improves cache locality during GPU rendering

### 3. **Scalable File Organization**
- Large datasets are automatically partitioned into manageable file units
- Hierarchical loading supports streaming and progressive enhancement

### 4. **Compression Efficiency**
- SOG format provides superior compression ratios
- Quantization and clustering reduce storage requirements

## Use Cases

1. **Real-time Rendering**: Stream appropriate LOD levels based on viewing distance
2. **Progressive Loading**: Load coarse details first, refine progressively
3. **Memory Management**: Unload high-detail levels when not needed
4. **Bandwidth Optimization**: Transmit only necessary detail levels over network

## Implementation Details

The algorithm is implemented across several key modules:

- **`write-lod.ts`**: Core LOD generation logic and spatial partitioning
- **`process.ts`**: LOD tagging and data table processing
- **`write-sog.ts`**: Compressed file format generation
- **`ordering.ts`**: Morton curve spatial ordering
- **`utils/b-tree.ts`**: K-d tree spatial data structure

This hierarchical approach enables efficient rendering of large-scale 3D Gaussian splatting scenes with automatic level-of-detail management.