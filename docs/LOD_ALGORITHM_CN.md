# 高斯点云的细节层级 (LOD) 算法

## 概述

splat-transform 中的细节层级 (LOD) 算法能够对 3D 高斯点云进行分层组织，以在不同细节级别下实现高效渲染。本文档解释以下命令背后的算法原理：

```bash
splat-transform lod0.ply --lod 0 lod1.ply --lod 1 lod2.ply --lod 2 scenes/lod-meta.json
```

## 算法原理

### 1. 多层级输入处理

算法处理多个输入文件，每个文件都标记有特定的LOD级别：

- `lod0.ply --lod 0`：最高细节点云（第0级）
- `lod1.ply --lod 1`：中等细节点云（第1级）
- `lod2.ply --lod 2`：最低细节点云（第2级）

每个输入文件被处理后，通过在内部数据表中添加 `lod` 列来标记其对应的LOD级别。

### 2. 空间数据结构：K-d 树构建

算法基于所有LOD级别的高斯点云的3D质心构建一个 **K-d 树（K维树）**：

```typescript
// 从 x, y, z 坐标构建质心表
const centroidsTable = new DataTable([
    dataTable.getColumnByName('x'),
    dataTable.getColumnByName('y'), 
    dataTable.getColumnByName('z')
]);

const bTree = new BTree(centroidsTable);
```

K-d 树能够在3D空间中进行高效的空间分割和分层组织点云。

### 3. 分层空间分割

算法使用两个关键标准递归细分空间：

#### 细分条件
如果满足以下任一条件，节点将被细分：
- **数量阈值**：节点包含超过 `binSize`（512K）个点云
- **空间阈值**：节点的最大维度 > `binDim`（16个单位）

```typescript
if (node.count > binSize || (node.aabb && node.aabb.largestDim() > binDim)) {
    // 细分为左右子节点
    const children = [build(node.left), build(node.right)];
}
```

#### 叶节点处理
当细分停止时，算法创建包含按LOD级别组织的点云的叶节点。

### 4. 基于LOD的文件组织

对于每个叶节点，点云按LOD级别分组并组织到文件单元中：

```typescript
const bins = binIndices(node, lodColumn);

for (const [lodValue, indices] of bins) {
    // 按LOD级别将点云组织到文件中
    const filename = `${lodValue}_${fileIndex}/meta.json`;
    
    lods[lodValue] = {
        file: filenames.indexOf(filename),
        offset: fileSize,
        count: indices.length
    };
}
```

### 5. 包围盒计算

每个节点计算考虑完整3D高斯椭球的紧密包围盒：

- **位置**：`(x, y, z)` 坐标
- **旋转**：四元数 `(rot_0, rot_1, rot_2, rot_3)`
- **缩放**：对数编码的缩放 `(scale_0, scale_1, scale_2)`

```typescript
const bound = calcBound(dataTable, allIndices);
```

这确保了精确的空间查询和视锥剔除。

### 6. 优化文件存储

#### 文件分箱策略
- **分箱大小**：每个文件约512K点云，以获得最佳I/O性能
- **目录结构**：`{lod_level}_{file_index}/meta.json`
- **格式**：压缩SOG（超压缩格式）以提高效率

#### 莫顿排序
算法在每个文件单元内应用 **莫顿排序**（Z序曲线）：

```typescript
generateOrdering(dataTable, indices.subarray(offset, offset + fileUnit[j].length));
```

这改善了渲染期间的空间局部性和缓存性能。

### 7. 输出元数据结构

最终的 `lod-meta.json` 包含完整的分层结构：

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

## 算法优势

### 1. **高效的细节层级渲染**
- 应用程序可以根据与相机的距离选择性加载适当的细节级别
- 减少内存使用并提高渲染性能

### 2. **空间相干性**
- K-d 树结构支持高效的视锥剔除
- 莫顿排序改善GPU渲染期间的缓存局部性

### 3. **可扩展的文件组织**
- 大型数据集自动分割为可管理的文件单元
- 分层加载支持流式传输和渐进增强

### 4. **压缩效率**
- SOG格式提供卓越的压缩比
- 量化和聚类减少存储需求

## 使用场景

1. **实时渲染**：根据观看距离流式传输适当的LOD级别
2. **渐进加载**：首先加载粗糙细节，然后渐进精化
3. **内存管理**：在不需要时卸载高细节级别
4. **带宽优化**：通过网络仅传输必要的细节级别

## 实现细节

该算法在几个关键模块中实现：

- **`write-lod.ts`**：核心LOD生成逻辑和空间分割
- **`process.ts`**：LOD标记和数据表处理
- **`write-sog.ts`**：压缩文件格式生成
- **`ordering.ts`**：莫顿曲线空间排序
- **`utils/b-tree.ts`**：K-d 树空间数据结构

这种分层方法能够高效渲染大规模3D高斯点云场景，并具有自动细节层级管理功能。

## 命令示例解释

对于命令：
```bash
splat-transform lod0.ply --lod 0 lod1.ply --lod 1 lod2.ply --lod 2 scenes/lod-meta.json
```

执行流程如下：
1. 加载 `lod0.ply` 并标记为LOD级别0（最高细节）
2. 加载 `lod1.ply` 并标记为LOD级别1（中等细节）  
3. 加载 `lod2.ply` 并标记为LOD级别2（最低细节）
4. 合并所有数据并构建K-d树空间索引
5. 按空间区域和LOD级别组织数据到文件中
6. 生成 `scenes/lod-meta.json` 元数据文件和相关的SOG压缩文件

这样生成的LOD结构可以被支持的渲染器（如SuperSplat）用于自适应细节渲染。