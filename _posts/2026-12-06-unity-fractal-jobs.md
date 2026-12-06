---
title: "Unity 分形性能实测｜从 GameObject 层级到 Jobs、Burst 和多核"
description: "用 Catlike Coding 的球形分形，逐步对照 Unity Built-in 与 URP 中的层级、实例化、Burst、矩阵压缩和并行优化。"
date: 2026-12-06 00:00:00 +0800
categories: [游戏开发, Unity]
tags: [Unity, URP, Built-in, Jobs, Burst, GPU Instancing, 性能优化, Catlike Coding]
image:
  path: /assets/img/posts/unity-fractal-jobs/sphere.png
  alt: Unity 中用程序化实例绘制生成的球形分形
---

跟着 Catlike Coding 的 Jobs 一章，我做了一个由球组成、每层都在转动的分形。这个场景有个好处：画面对不对一眼就能看出来，球的数量又能通过深度大幅增加。它很适合把三件事情分开测：**CPU 怎么更新变换、Unity 怎么提交绘制、GPU 要画多少几何**。本篇用 Unity 6.6 实现，绘制入口换成了 `Graphics.RenderMeshPrimitives`。 [Catlike Coding · Jobs](https://catlikecoding.com/unity/tutorials/basics/jobs/)

## 1. 从三层到六层，球的数量怎么涨

每个球在自己的局部空间里生成 5 个更小的球，方向是上、左、右、前、后。子球缩到一半，中心偏移 0.75 个父球单位。每次加深一层，新增数量就是上一层的 5 倍。

```csharp
for (int level = 0, count = 1; level < depth; level++, count *= 5)
{
    for (int index = 0; index < count; index++)
    {
        Transform parent = level == 0 ? root : levels[level - 1][index / 5];
        part.SetParent(parent, false);
        part.localPosition = level == 0 ? Vector3.zero : 0.75f * directions[index % 5];
        part.localScale = Vector3.one * (level == 0 ? 1f : 0.5f);
    }
}
```

这是创建层级的核心摘录，`part` 代表内层循环刚创建的节点。外层从 1 个根球开始，每层乘 5。`index / 5` 找父球，`index % 5` 找这个孩子在父球周围的方向。`SetParent(..., false)` 让接下来的位置和缩放以父节点为基准。旋转时，每个孩子还有一个初始朝向，再叠加绕自身 Y 轴的旋转。

| 深度 | 最末层球数 | 总球数 |
| ---: | ---: | ---: |
| 3 | 25 | 31 |
| 4 | 125 | 156 |
| 5 | 625 | 781 |
| 6 | 3,125 | 3,906 |
| 7 | 15,625 | 19,531 |
| 8 | 78,125 | 97,656 |

我把所有模式留在同一个场景。数据路径可以这样读。

```text
Nested / Flat     → 写入 Transform → MeshRenderer 交给管线绘制
Procedural        → CPU 算矩阵 → GraphicsBuffer → 实例化绘制
Jobs + Burst      → CPU Job 算矩阵 → GraphicsBuffer → 实例化绘制
```

## 2. 把 Transform 层级压平

`Flat` 把所有生成的球挂到同一个根对象下。代码仍然按层算出它们相对于根节点的位置和旋转，随后把结果写给各自的 Transform。

```csharp
Transform parent = parents[index / directions.Length];
Quaternion parentRotation = parent.localRotation;
Vector3 position = parent.localPosition
    + parentRotation * (directions[branch] * (1.5f * scale));
children[index].SetLocalPositionAndRotation(position, parentRotation * rotation);
```

第一行找到逻辑上的父球。第二行取它已经计算好的朝向。第三行把局部偏移转到父球朝向，再加上父球位置。最后一行一起写回位置和旋转。这样减少了 Unity Transform 层级传播的工作，代价是脚本自己组合变换。每个球依然有 Transform 和 MeshRenderer，所以实际收益要看这两边的开销谁更大。

## 3. 去掉每球一个节点，直接画实例

程序化版本把球的状态放进一块矩阵数组。父矩阵乘子球的局部矩阵，就能得到子的世界变换。矩阵已经包含每个球自己的缩放，所以不同大小的球可以共享一个网格和材质。

```csharp
Matrix4x4 local = Matrix4x4.TRS(
    0.75f * directions[branch], orientations[branch] * spin, Vector3.one * 0.5f);
matrices[start + index] = matrices[parentStart + index / 5] * local;
```

`TRS` 把位移、旋转和缩放组成局部矩阵。`parentStart + index / 5` 指向父层数组中的父球。乘完的矩阵写入当前球的位置。GPU 用实例编号找到对应矩阵。

```csharp
buffer.SetData(matrices, start, 0, buffer.count);
drawProperties.SetBuffer(MatricesId, buffer);
Graphics.RenderMeshPrimitives(parameters, sphere, 0, buffer.count);
```

第一行把这批矩阵复制到 GPU Buffer。第二行把 Buffer 绑定给当前绘制的 Shader。第三行共用一个球体网格，最后的参数指定绘制多少个实例。深度 6 逐层提交 6 次，对应 1、5、25、125、625、3,125 个实例。Profiler 的 Draw Calls 还会受到管线和阴影 Pass 影响。 [Unity · RenderMeshPrimitives](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Graphics.RenderMeshPrimitives.html)

我也做了一个合并版。矩阵仍按层计算，但上传时连续传 3,906 份矩阵，绘制时只提交一次。早期 Built-in 对照中，Profiler 的全场景 Draw Calls 从 22 降到 7，上传与提交从 30.1 µs 降到 24.0 µs。那一轮整帧没有提速。少做几次调用可以减轻 CPU 提交开销，GPU 仍要画同样数量的球。

## 4. 先调度 Job，再打开 Burst

Jobs 版把每个球的计算移进 `IJobFor.Execute`。矩阵存在 `NativeArray` 中，各层用偏移找到自己的区间。

```csharp
JobHandle dependency = default;

for (int level = 1; level < depth; level++)
{
    var job = new UpdateFractalLevelJob
    {
        Matrices = matrices,
        Start = levelOffsets[level],
        ParentStart = levelOffsets[level - 1]
    };
    dependency = job.Schedule(levelCounts[level], dependency);
}

dependency.Complete();
```

这是调度部分的摘录，省略了朝向和旋转参数。`Start` 和 `ParentStart` 分别指向当前层和父层。每次 `Schedule` 把上一个 JobHandle 当作依赖，所以父层写完之后子层才能读。最后的 `Complete` 等整条依赖链完成，然后主线程才上传 Buffer。这里每层内部仍顺序执行，而且主线程马上需要结果。

在早期单独对照中，深度 6 直接算矩阵的中位数是 **1.371 ms**，改为串行 Jobs 是 **1.377 ms**。这两项基本持平。调度提供了分工的入口，但当主线程立即等待、每层也没有分工时，整帧没有多少可省。

```csharp
[BurstCompile(CompileSynchronously = true)]
private struct UpdateFractalLevelJob : IJobFor
{
    public void Execute(int index)
    {
        // 用父矩阵和当前球的局部变换生成世界矩阵。
    }
}
```

`BurstCompile` 把 Job 编译成针对 CPU 优化的机器码。`CompileSynchronously` 让编辑器首次执行时等编译完成，测量时仍预热并丢弃第一批帧。一次独立 Built-in 对照里，同一个 Job 在关闭和开启 Burst 时，矩阵更新中位数分别为 **1.953 ms** 和 **0.096 ms**。切回关闭组时我重新进入了 Play Mode，避免继续走已编译的路径。这组数值和前面的 Job 接入实验来自不同版本与采样轮次，分别读即可。

我另外在开启 Play Mode 之前关掉 Burst，固定为深度 6 并只显示 Game View，单独补测了一次 Jobs 调度本身。每组 300 帧，单位是 ms，矩阵耗时已包含调度和等待。

| 管线 | 主线程直接算矩阵 | 串行 Jobs，Burst 关闭 |
| --- | ---: | ---: |
| Built-in | 1.904 | 1.943 |
| URP | 1.949 | 1.997 |

两条管线的矩阵耗时相近。把串行循环交给调度器后，计算量仍然一样，主线程也马上等待结果。 [下载关闭 Burst 的帧数据](/assets/img/posts/unity-fractal-jobs/jobs-no-burst.csv)

## 5. 换 Mathematics，再放宽浮点运算顺序

```csharp
float4x4 local = float4x4.TRS(
    0.75f * branchDirections[branch],
    math.mul(branchOrientations[branch], spin),
    new float3(0.5f));

matrices[start + index] = math.mul(matrices[parentIndex], local);
```

第一个参数是子球的局部偏移，第二个把初始朝向和动画旋转组合起来，第三个指定统一缩放。最后一行用 `math.mul` 组合父子矩阵。Unity Mathematics 里的向量、四元数和矩阵运算为 Burst 提供了适合内联和向量化的代码。两条路径仍然使用相同的调度顺序。

```csharp
[BurstCompile(FloatPrecision.Standard, FloatMode.Fast, CompileSynchronously = true)]
private struct UpdateFractalLevelFastJob : IJobFor
{
    public UpdateFractalLevelMathJob Calculation;
    public void Execute(int index) => Calculation.Execute(index);
}
```

这里复用同一段计算，只用不同的 Burst 编译选项。`FloatMode.Fast` 允许重排或融合某些浮点运算，影响最后几位的舍入。对照中，3,906 个矩阵和默认模式的最大元素差约 `1.8 × 10⁻⁷`。需要严格重现浮点结果的项目，应按实际精度要求验证。

## 6. 压掉矩阵固定的一行

位置、旋转和缩放组成的仿射矩阵最后一行固定是 `(0, 0, 0, 1)`。从 4×4 变成 3×4 后，每实例从 **64 字节变成 48 字节**。深度 6 每帧少传 62,496 字节。

```csharp
float3x3 parentBasis = new float3x3(parent.c0, parent.c1, parent.c2);
float3x3 basis = math.mul(parentBasis, localBasis);
float3 position = math.mul(parentBasis, localPosition) + parent.c3;
packedMatrices[index] = new float3x4(basis.c0, basis.c1, basis.c2, position);
```

第一行取父变换的三个基向量。第二行组合父子的旋转和缩放。第三行变换子球的局部偏移并加上父球位置。最后一行把三个基向量和位置写进 Buffer，Shader 读取时补回固定的一行。压缩同时改变了矩阵计算实现，表里会分别看 CPU 更新和上传两列。

## 7. 把同一层的球分给多个 CPU 核心

```csharp
dependency = job.ScheduleParallel(count, 32, dependency);
```

`count` 是当前层的球数，`32` 是这次实验选的内层批大小，最后一个参数继续保证父层先算完。同一层中的球只读父层，各自写自己的矩阵，所以可以分工。教程也比较了批大小，最终在作者的版本中用了 5。批大小和球量会改变任务分发的成本。 [Catlike Coding · Using Multiple Cores](https://catlikecoding.com/unity/tutorials/basics/jobs/#using-multiple-cores)

在较早的 Built-in 深度对照中，两种模式都使用 3×4 压缩矩阵。深度 6 的多核版本反而慢，深度 7 开始收回调度成本。这个试验包含 Scene View，整帧数字和后面仅 Game View 的实验条件不同。

| 深度 | 球数 | 串行更新中位数 | 并行更新中位数 |
| ---: | ---: | ---: | ---: |
| 6 | 3,906 | 0.055 ms | 0.093 ms |
| 7 | 19,531 | 0.293 ms | 0.177 ms |
| 8 | 97,656 | 0.922 ms | 0.319 ms |

## 8. Built-in 和 URP 同条件实测

环境为 Unity 6000.6.10f1 编辑器、Ryzen 9 7945HX 和 RTX 4060 Laptop GPU。只保留最大化的 Game View，1920 × 1080，同一台相机、相同网格和角度、开启阴影。两条管线使用各自的材质和现有管线配置。这组数据比较的是这个工程中的两套配置。每组分两次测，各丢弃 45 帧预热、保留 60 帧，总共 120 帧。整帧和 CPU 标记使用中位数，FPS 用平均帧时间换算。

### 深度 3 至 6 的整帧耗时

每格依次给出 Built-in / URP，单位为 ms。

| 阶段 | 3 层 | 4 层 | 5 层 | 6 层 |
| --- | ---: | ---: | ---: | ---: |
| Nested · 层级节点 | 1.409 / 1.830 | 1.451 / 2.015 | 2.294 / 2.445 | 5.565 / 4.748 |
| Flat · 压平层级 | 1.378 / 1.827 | 1.495 / 1.958 | 2.392 / 2.609 | 6.076 / 5.657 |
| Procedural · 逐层提交 | 1.400 / 1.815 | 1.491 / 2.091 | 1.848 / 2.417 | 3.367 / 3.811 |
| Combined · 合并提交 | 1.382 / 1.845 | 1.404 / 1.858 | 1.785 / 2.112 | 3.409 / 3.779 |
| Burst · 串行 Jobs | 1.401 / 1.802 | 1.433 / 1.969 | 1.454 / 1.848 | 2.428 / 1.934 |
| Mathematics · 默认浮点 | 1.420 / 1.916 | 1.408 / 1.943 | 1.478 / 1.936 | 2.406 / 1.920 |
| Fast · 快速浮点 | 1.464 / 1.959 | 1.426 / 1.879 | 1.470 / 1.925 | 2.462 / 1.999 |
| Packed · 3×4 压缩 | 1.372 / 1.857 | 1.454 / 1.946 | 1.462 / 1.831 | 2.467 / 2.013 |
| Parallel · 同层并行 | 1.359 / 1.868 | 1.439 / 1.802 | 1.489 / 1.853 | 2.475 / 2.060 |

### 深度 6 的 CPU 和绘制数据

每格依次给出 Built-in / URP。前两种模式通过 Transform 更新，表中矩阵与上传标记从程序化绘制开始。

| 阶段 | 矩阵更新 ms | 上传与提交 ms | Draw Calls | 平均 FPS |
| --- | ---: | ---: | ---: | ---: |
| Nested · 层级节点 | — | — | 11,722 / 7,816 | 178.2 / 208.5 |
| Flat · 压平层级 | — | — | 11,722 / 7,816 | 164.7 / 168.2 |
| Procedural · 逐层提交 | 1.8313 / 1.8343 | 0.0249 / 0.0262 | 22 / 16 | 290.9 / 262.2 |
| Combined · 合并提交 | 1.8271 / 1.8388 | 0.0205 / 0.0204 | 7 / 6 | 291.2 / 264.3 |
| Burst · 串行 Jobs | 0.0985 / 0.1001 | 0.0250 / 0.0247 | 22 / 16 | 426.9 / 495.2 |
| Mathematics · 默认浮点 | 0.0580 / 0.0576 | 0.0252 / 0.0249 | 22 / 16 | 429.2 / 501.1 |
| Fast · 快速浮点 | 0.0506 / 0.0498 | 0.0253 / 0.0249 | 22 / 16 | 427.9 / 485.8 |
| Packed · 3×4 压缩 | 0.0556 / 0.0551 | 0.0218 / 0.0212 | 22 / 16 | 428.2 / 463.8 |
| Parallel · 同层并行 | 0.0744 / 0.0722 | 0.0249 / 0.0255 | 22 / 16 | 428.6 / 479.1 |

- **压平层级。** 深度 6 两条管线都变慢，Built-in 从 5.565 到 6.076 ms，URP 从 4.748 到 5.657 ms。脚本接管了父子变换计算，还要写回所有节点。这里测到的是整体结果，不能从这张表单独算出 Unity 的层级传播省了多少。
- **程序化绘制和合并。** 深度 6 从数千次 Draw Calls 降到几十次，整帧也明显下降。进一步合并后，上传与提交又省约 0.004–0.006 ms，两条管线的整帧中位数变化都不到 0.05 ms。
- **Burst 和 Mathematics。** 从直接算矩阵的 1.83 ms 左右，降到串行 Burst 的 0.10 ms 左右，随后用 Mathematics 降到约 0.058 ms。这一列反映的是计算、调度和等待。旧版不带 Burst 的 Jobs 对照见前文。
- **Fast 和压缩。** Fast 在两条管线都把矩阵更新降到约 0.050 ms。压缩后，矩阵更新比 Fast 略慢，上传和提交约省 14%–15%。几十微秒的局部收益在整帧波动里很难稳定辨认。
- **同层并行。** 深度 6 的矩阵更新在两条管线都变慢。前面的深度对照显示，球数上到深度 7 后，才开始在这台机器上收回并行调度成本。
- **管线差异会随阶段改变。** 深度 6 的 Nested 和启用 Burst 后的阶段在这组设置下 URP 更快，纯 C# 的程序化阶段则是 Built-in 更快。两个管线的光照、阴影和材质实现都有差别，Draw Calls 较少也不能单独预测整帧。

[下载深度 3–6 的原始帧数据](/assets/img/posts/unity-fractal-jobs/frames.csv)

## 9. GPU 成为瓶颈后，换网格比继续调 Job 更有效

在只显示 Game View 的 Built-in GPU Profiler 捕获里，球体深度从 7 增到 8，帧率约从 **107 降到 23 FPS**，GPU 中位数从 **9.37 ms 增至 43.00 ms**，其中深度 8 的阴影约 **14.35 ms**。主线程在深度 8 等 GPU 约 **38.49 ms**，矩阵更新和上传提交合计约 **0.62 ms**。CPU 等待时间和 GPU 工作时间不能相加。

我随后保留深度 8、材质、阴影和程序化提交，把球换成 Unity 的立方体。内置球有 **515 个网格顶点、768 个三角形**，立方体只有 **12 个三角形**。在这台机器的 Built-in Game View 里，GPU 中位数从 **43.0 ms 降到 2.9 ms**，帧率从约 **23 升到 289 FPS**。

![URP 中相同深度下的立方体分形](/assets/img/posts/unity-fractal-jobs/cube.png)

我还在同一个固定角度下补抓了两条管线的 GPU Usage。每组捕获 65 帧，分析 64 帧，没有 Scene View 相机的 GPU 样本。GPU 耗时使用中位数。这里的复测和上面的首次 Built-in 捕获是独立采样。

| 网格与深度 | Built-in GPU | URP GPU | Built-in 平均 FPS | URP 平均 FPS |
| --- | ---: | ---: | ---: | ---: |
| 球体 · 深度 7 | 8.93 ms | 5.49 ms | 111.4 | 180.4 |
| 球体 · 深度 8 | 41.77 ms | 26.41 ms | 24.0 | 38.0 |
| 立方体 · 深度 8 | 3.29 ms | 2.00 ms | 293.9 | 288.1 |

深度 8 的球体配置中，URP 的 GPU 中位数比 Built-in 低约 37%。此处 Material、Shader、阴影实现和管线设置均随管线变化。图中的 URP 色彩来自当前 Shader Graph，它和 Built-in 的单色 Surface Shader 是两套实现。

![URP 里的深度 8 球形分形](/assets/img/posts/unity-fractal-jobs/sphere-urp.png)

[下载两条管线的 GPU Profiler 汇总](/assets/img/posts/unity-fractal-jobs/gpu-results.jsonl)

少了大量顶点和三角形，顶点变换、光栅化及阴影几何的工作都会受影响。这个对照能证明原场景对网格复杂度非常敏感，但单凭网格替换，没法把收益精确分到顶点、像素和阴影。立方体也改变了视觉形状。想保留球的外观，可以用末层低面数球和末层关闭投影做两次独立对照。

这个练习中，最重要的是每次优化都看它对应的指标。层级压平看 Transform 开销，程序化绘制看提交和渲染对象数量，Burst 和 Jobs 看矩阵更新，压缩看每帧的字节数和上传耗时。最后看整帧是否真的变快。如果时间主要花在 GPU，继续把不到 1 ms 的 CPU 更新减半，对帧率帮助也有限。
