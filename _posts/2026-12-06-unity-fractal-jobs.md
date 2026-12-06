---
title: "跟着 Catlike Coding 学 Unity 性能优化｜用分形追查 CPU、GPU、Jobs 和 Burst"
description: "跟着 Catlike Coding 的 Jobs 一章，用球形分形追查 CPU、GPU 和 Scene View 的渲染开销，并逐步实测程序化绘制、Burst 与多核的收益。"
date: 2026-12-06 00:00:00 +0800
categories: [游戏开发, Unity]
tags: [Unity, URP, Built-in, Jobs, Burst, GPU Instancing, 性能优化, Catlike Coding]
image:
  path: /assets/img/posts/unity-fractal-jobs/sphere.png
  alt: Unity 中用程序化实例绘制生成的球形分形
---

这是我跟着 Catlike Coding 的 Unity Basics **Jobs** 一章学习时的笔记。旋转球形分形出自 Jasper Flick 的教程。我在 Unity 6.6 里复现各个阶段，又和 Codex 围绕几个教程代码之外的问题做了对照实验。 [Catlike Coding · Jobs](https://catlikecoding.com/unity/tutorials/basics/jobs/)

做这一章时，我最早卡在一个判断上。分形从五层升到六层，FPS 掉得很明显。**同一个操作同时让 CPU 多更新几倍对象，也让 GPU 多画几倍几何。我凭什么判断卡在哪一边？** 后来这个问题又延伸成三个疑问：如果改成 Jobs，主线程还在等，那到底省了什么？如果加了 Burst，应该看哪条数据来确认它生效？为什么深度 8 的 GPU 数据在我把 Game View 最大化之后一下子少了将近 29 ms？

这篇笔记按我理解这些问题的顺序来写。代码摘录来自学习工程中用来复现和对照的实现，性能数字来自本机采样。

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

深度从 5 到 6 时，总数从 781 增到 3,906。只看 FPS，我没法知道这个变化让哪部分先到上限。即使换成一个几万面的角色也一样。如果增加的是绘制顶点，GPU 的几何处理可能更重。如果同时加了骨骼动画，CPU 的动画求值、GPU 或 CPU 的蒙皮都可能有额外开销，具体要看项目使用哪条路径。**模型面数给我一个排查方向，Profiler 里的实际工作和等待才是证据。**

### 我先看哪些 Profiler 数字

| 我想回答的问题 | 我会看什么 | 怎么读 |
| --- | --- | --- |
| 一帧为什么变长？ | CPU Usage 的 Timeline 和 GPU Usage | 在同一组稳定帧里看长条落在哪个线程或渲染阶段，先分清实际工作和等待。 |
| CPU 是不是在忙着算？ | 主线程上脚本、Transform、动画等采样 | 如果具体工作随深度增长，而且这段工作卡在帧的关键路径上，就有针对 CPU 优化的证据。 |
| CPU 是不是在等？ | 等待采样及其调用路径，例如 `WaitForGPU` | 等待是 CPU 采样里计入的时间；结合 GPU Usage 变长，才能说明这里在被 GPU 渲染拖住。也要留意帧率上限或垂直同步。 |
| GPU 在画什么？ | Game 相机、Scene 相机、阴影等 GPU 采样 | 先找最重的相机或 Pass，再固定其他条件，只改网格、阴影或分辨率中的一项做对照。 |

CPU 和 GPU 会流水执行。一帧里看到 65 ms CPU 等待和 72 ms GPU 工作时，不能相加得出 137 ms。两条时间线各自记录工作和等待，数值大的 CPU 样本也可能只说明它在等。后来在深度 8，我就是用这条线索找到 Scene View 的额外渲染。

为了让每次实验只动一项，我们在学习工程里保留了多种模式。数据从哪里算出来、最后由谁提交，可以这样读。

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

第一行找到逻辑上的父球。第二行取它已经计算好的朝向。第三行把局部偏移转到父球朝向，再加上父球位置。最后一行一起写回位置和旋转。### 为什么压平本来有机会变快？

在 `Nested` 模式，我改一个父球的局部旋转，它的子球位置也会跟着变。Unity 需要沿着真正的 Transform 父子层级更新世界变换。根球下挂了很多后代时，一次父节点变化可能影响整条分支。把球全挂到同一个根对象下，任意一个球旋转都不会再通过 Unity 的 Transform 父子链传给其他球。

但是**分形本身的父子关系一直都在**。上面的 C# 依然通过索引找到逻辑父球，依然先算父层，再算子层。变化是这次由脚本组合位姿，再把算好的位置和旋转一次写给 Transform。每个球还占一个 GameObject、Transform 和 MeshRenderer，渲染提交途径也照旧。既减少了 Unity 的层级传播，也增加了脚本手算和写回的工作。

所以我把“压平会省层级传播”当成机制解释，把“整帧有没有变快”当成待测的问题。复测深度 6，Built-in 的整帧中位数从 **5.565 到 6.076 ms**，URP 从 **4.748 到 5.657 ms**，两条管线都变慢了。Draw Calls 也没有变。程序化绘制比压平多走了一步，直接拿掉了每球一个 Transform 的更新和维护。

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

这三行是我开始分清**计算、上传、绘制**的地方。

1. `SetData(matrices, start, 0, buffer.count)` 从 CPU 数组的 `start` 开始读，把这一层的数据写到 GPU Buffer 的第 0 项起。矩阵怎样算出来，和这里怎样上传是两个问题。
2. `SetBuffer(MatricesId, buffer)` 把这一层的 Buffer 绑定到这次绘制用的属性块，Shader 才能按实例编号取到它的矩阵。
3. `RenderMeshPrimitives(parameters, sphere, 0, buffer.count)` 把绘制请求交给 Unity。依次传入绘制参数、共享球网格、子网格编号和实例数量。Unity 再按当前管线安排相机、阴影等绘制。

画面里有 3,906 个球时，Hierarchy 里只需要一个 `Fractal` 管理节点，球本身没有各自的 GameObject、Transform 或 MeshRenderer。**决定哪些网格要画的入口从 MeshRenderer 换成了显式提交。** 此时 C# 还在 CPU 上逐球算矩阵，GPU 根据矩阵画实例。到这里为止还没有用到 Jobs 或 Compute Shader。

深度 6 每帧调用这个函数 **6 次**，对应 1、5、25、125、625、3,125 个实例。最底下一层传入 3,125，只调用一次。Profiler 统计的是实际渲染事件，额外的阴影 Pass 等仍会增加 Draw Calls。 [Unity · RenderMeshPrimitives](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Graphics.RenderMeshPrimitives.html)

我接着问，球的缩放不一样，能不能合成一次？能。每个实例各自的矩阵已经包含缩放，绘制请求里共用的是网格和材质。既然各层矩阵已在同一个数组里，合并版只需要一次上传和一次提交。

```csharp
combinedBuffer.SetData(matrices, 0, 0, matrices.Length);
drawProperties.SetBuffer(MatricesId, combinedBuffer);
Graphics.RenderMeshPrimitives(parameters, sphere, 0, matrices.Length);
```

第一行从头上传完整数组。第二行给 Shader 绑定整批矩阵。第三行传总实例数 3,906。CPU 依然按层计算，提交时才把所有层合在一起。对于铺在大地图上的实例，合成一大批也会影响按区域剔除，所以这次结论先限定在聚在一起的分形。早期 Built-in 对照中，Profiler 的全场景 Draw Calls 从 22 降到 7，上传与提交从 30.1 µs 降到 24.0 µs。那一轮整帧没有提速。少做几次调用可以减轻 CPU 提交开销，GPU 仍要画同样数量的球。

## 4. Jobs 负责调度，Burst 负责机器码

### 把循环交给 Jobs，为什么没有快？

我最初把“交给 Job”理解成主线程把活交出去，就会更快。实际要问的是**交出去后，主线程在做什么？同一个 Job 的迭代有多少个同时执行？** 我们这一步把每个球的矩阵计算放进 `IJobFor.Execute(index)`，供 Job System 调度。矩阵放在 `NativeArray`，各层用偏移定位自己的区间。数据结构适合跨线程访问，也让 Unity 能检查读取和写入的依赖。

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

在早期单独对照中，深度 6 直接算矩阵的中位数是 **1.371 ms**，改为串行 Jobs 是 **1.377 ms**。这两项基本持平。调度提供了分工的入口，但当主线程立即等待、每层也没有分工时，整帧没有多少可省。可以把这里的执行顺序写成两条时间线。

```text
直接计算    主线程算第 2 层 → 算第 3 层 → … → 上传
串行 Jobs  主线程安排各层 → Complete 等整条链算完 → 上传
```

Job 有两种能改变这条时间线的用法。第一种是早点调度，主线程先做别的工作，到真正要读矩阵时再等。第二种是把同层的大量独立迭代分给多个 CPU 核心，让计算本身更早结束。现在的实现一帧就要用到矩阵，而且用的是串行 `Schedule`，所以先把调度和其他优化分开测。

### Burst 优化了哪段？我怎么确认？

Jobs 保留原来的计算公式时，Burst 可以换掉这段公式最终执行的机器指令。它能内联适合的函数，或把部分浮点操作组织成更适合 CPU 的向量指令。矩阵计算仍然发生在 CPU 上。判断生效与否，我保留相同的深度、同一种绘制路径和同一套 Job，只切 Burst 编译，再看这段更新在 Profiler 里的时间。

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

计时点放在矩阵更新函数里，从写根矩阵开始，到最后一次 `Complete()` 返回为止。上传和提交另外计时。这很重要：假如只计 `Schedule()`，量到的主要是排队开销，Job 本身的计算和等待就漏掉了。

```csharp
private static readonly ProfilerMarker UpdateMatricesMarker =
    new ProfilerMarker("Fractal.UpdateMatrices");

private void UpdateMatrices(Quaternion spin)
{
    using var sample = UpdateMatricesMarker.Auto();
    // 更新根矩阵、调度每一层，最后等待 Job 完成。
}
```

第一行给采样起名字，便于在 Profiler 单独查。进入函数时 `Auto()` 开始记录，退出作用域时结束。上传发生在函数外，所以改网格或渲染设置不会被误算成矩阵计算量。实测时也逐个读取 3,906 个矩阵，确认画出来的东西仍然对应同一组变换。这样既检查速度，也检查结果。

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

第一个参数是子球的局部偏移，第二个把初始朝向和动画旋转组合起来，第三个指定统一缩放。最后一行用 `math.mul` 组合父子矩阵。Unity Mathematics 里的向量、四元数和矩阵运算为 Burst 提供了适合内联和向量化的代码。两条路径仍然使用相同的调度顺序。 我第一次做对照时，两边都开启 Burst，各采 1,200 帧。矩阵更新中位数从 **0.0946 ms 降到 0.0550 ms**，但整帧仍约 **3.46 ms**。这个结果说明优化确实落到了矩阵计算上，同时也说明局部快了约 42% 并不会让整帧跟着快 42%。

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

环境为 Unity 6000.6.10f1 编辑器、Ryzen 9 7945HX 和 RTX 4060 Laptop GPU。只保留最大化的 Game View，1920 × 1080，同一台相机、相同网格和角度、开启阴影。两条管线使用各自的材质和现有管线配置。这组数据比较的是这个工程中的两套配置。每组分两次测，各丢弃 45 帧预热、保留 60 帧，总共 120 帧。整帧和 CPU 标记使用中位数，FPS 用平均帧时间换算。 我会先看局部指标是否按预期变化，再看重复采样时整帧变化是否同向。比如早期 Built-in 快速浮点实验里，矩阵更新在多次采样中从约 0.056 降到约 0.048 ms，整帧却有时高、有时低。这支持“矩阵更新改善”，还不足以支持“帧率提升”。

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

## 9. 深度 8 的 71 ms 花在哪？我漏看了 Scene View

把压缩矩阵从串行改为同层并行后，深度 8 的矩阵耗时从 **0.922 ms 降到 0.319 ms**，但整帧依然约 **71 ms**，帧率也维持在 **14 FPS** 左右。即使矩阵计算变成零，每帧也只能少不到 1 ms。我想知道剩下的几十毫秒去哪了。

我先保持原来的编辑器布局，在 Built-in 下抓了 80 帧。CPU Usage 里最大的等待项是 D3D12 的 `GfxDeviceD3D12.WaitForLastPresentation.WaitForGPU`。然后对照 GPU Usage，发现除了游戏相机，还有 **Scene View 的编辑器相机也在绘制分形**。两台相机都能看到这 97,656 个球，而之前我拿这次采样代表游戏画面。

| Profiler 读数，中位数 | Game View 和 Scene View 都显示 | 最大化 Game View 后 |
| --- | ---: | ---: |
| GPU 整体工作 | 72.1 ms | 43.0 ms |
| 游戏相机 `Camera.Render` | 43.0 ms | 约 43.1 ms |
| 编辑器相机 `SceneCamera.Render` | 28.7 ms | 没有该样本 |
| 主线程 `WaitForGPU` | 65.5 ms | 38.5 ms |
| 平均 FPS，约 | 14 | 23 |

这是我这次排查中最容易忽略的一点：**Scene View 增加的是一份 GPU 工作，它拉长了主线程在 Profiler 里显示的等待。** 最大化 Game View 后，游戏相机的时间仍是 43 ms 左右，而 Scene 相机消失了。主线程等待和整帧时间也一起下降。这三项一起变化，比只看到 CPU Timeline 上一条很长的样本更能说明原因。这里仍是编辑器中的 Game View，测实际游戏的预算时，可以再用同配置的 Development Player 验证。

## 10. 只看 Game View 后，怎么找真正值得优化的 GPU 开销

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

换网格之前，我还问过一个问题：是不是每个顶点都在算光照，所以帧率才掉得这么多？实际要分开看。顶点 Shader 会变换顶点位置和法线等属性，光栅化阶段确定三角形覆盖的像素并插值，常见的逐像素光照主要在像素 Shader 执行。阴影 Pass 也要处理参与投影的几何。这些阶段都会受到网格改变的影响，复杂度与整帧耗时没有固定比例。

因此，这次球和立方体的对照支持的判断是**原场景对网格复杂度非常敏感**。它还不能把省下的毫秒逐项分给顶点、光栅化和阴影。立方体也改变了轮廓与像素覆盖。在要保留球形时，我会做两个更贴近目标的实验：只给占总数约 80% 的末层换低面数球，再单独测只关闭末层投影。每次只动一项，用 Game View 或独立 Player、同一个相机位置重新采样。

这个练习中，最重要的是每次优化都看它对应的指标。层级压平看 Transform 开销，程序化绘制看提交和渲染对象数量，Burst 和 Jobs 看矩阵更新，压缩看每帧的字节数和上传耗时。最后看整帧是否真的变快。如果时间主要花在 GPU，继续把不到 1 ms 的 CPU 更新减半，对帧率帮助也有限。
