# 从 Unity 官方示例学习 ECS：基础篇

> **导语**：这份文档是基于 [Unity 官方 ECS 示例仓库](https://github.com/Unity-Technologies/EntityComponentSystemSamples) 的学习笔记，是本人在学习官方代码（代码版本为 Unity6.0 前的提交最后一版）后，使用 Gemini 浓缩和发散的笔记，如果存在误导或问题请在评论区指正。本部分基于基础项目 `@HelloCube` 全面介绍官方仓库中 ECS 的各个底层模块及其具体的 API 使用细节，摒除复杂的业务逻辑干扰，直击核心要素。
>
> **在使用 ECS 时，请始终牢记一个铁律：我们操作的不再是堆内存中的对象（Object），而是紧密排列在连续内存块（Chunk）中的纯数据（Data）。**

---

## 0. 场景入口与实体的摇篮：SubScene

### 核心概念
在传统的 Unity 开发中，我们将所有的 `GameObject` 直接放置在主场景（`.unity`）中。主场景通常会在游戏加载时一次性或通过异步方式整体加载到内存中。
由于其基于面向对象的引用关系图（Reference Graph），加载时需要进行大量的堆内存分配、JSON/YAML 反序列化以及繁重的组件初始化（调用 `Awake`、`Start` 等），因此加载时间长、内存开销极大。

而在 ECS 架构中，为了让引擎能够在后台极速异步加载并流式传输（Streaming）海量数据实体，我们引入了 `SubScene`（子场景）机制。它是连接传统编辑器与 ECS 纯数据世界的唯一合法桥梁。

### 常规用法
在日常开发中，使用 SubScene 是极其简单的：
1. 在 Hierarchy 面板右键选择 `New Sub Scene` 创建一个新的子场景。
2. 选中所有需要在运行时转换为子场景的 `Scene` 文件。
3. 选中该 SubScene，在 Inspector 面板中勾选“Auto Load”。这样当主场景加载时，该子场景会自动在后台进行流式加载。

> **架构师视角 (底层考量)**：为什么不直接在主场景里跑 ECS，而必须用 SubScene？
> 主场景依然与 Unity 的主线程生命周期强绑定。`SubScene` 本质上是一道数据屏障。在开发阶段（Editor Mode），你可以在 `SubScene` 里像往常一样摆放和编辑可视化的 `GameObject`。
> 但当你点击播放或打包成构建时，引擎会执行一整套叫做 **Entity Scene Conversion (实体场景转换)** 的流程。它会在后台启动一系列的 Baker 系统，把子场景里的所有 OOP 内容“拍碎”，打包成一块块极致紧凑的二进制数据（生成后缀为 `.entities` 的文件）。
> 这样在游戏运行时，ECS 引擎只需要“无脑”地把这些预先处理好的二进制文件直接从硬盘映射到物理内存中（Memory Mapped File 技术），这种加载方式完全绕过了所有的 C# 托管内存分配和垃圾回收（GC）。正是由于去除了反序列化开销，其加载速度是传统 GameObject 实例化速度的成百上千倍。

### 源码进阶
在复杂的无缝大世界或重度场景中，我们往往不能依赖单纯勾选 Inspector 上的 "Auto Load"（自动加载）。你需要手动控制场景的加载和卸载以保证内存的平稳。

你可以利用 `SceneSystem` 这个 ECS 内置的核心系统，在运行时通过纯数据驱动的方式处理 `SubScene`。你可以获取到一个代表该子场景的 `SceneReference`，然后调用 `SceneSystem.LoadParameters` API 来制定加载策略（比如是新生成实例还是复用，是阻塞加载还是完全后台异步）。`SceneSystem.LoadSceneAsync` 会返回一个包含该场景元数据的 `Entity`，你可以把它当作句柄（Handle），随时监控它的加载状态，甚至销毁这个实体来直接释放整张地图的内存。

### 参考代码

```csharp
using Unity.Entities;
using Unity.Scenes;
using Unity.Collections;

// 这是一个专门用来在运行时动态流式加载子场景的系统
public partial struct DynamicSceneLoadSystem : ISystem
{
    private EntityQuery newSceneQuery;

    public void OnCreate(ref SystemState state)
    {
        // 查找所有包含了 SceneReference 并且还没有被处理过的加载请求实体
        newSceneQuery = SystemAPI.QueryBuilder()
            .WithAll<SceneReference>()
            .WithNone<SceneLoaderStatus>() // 这是一个自定义的标记组件
            .Build();
    }

    public void OnUpdate(ref SystemState state)
    {
        // 因为在遍历中不能做结构性改变，我们需要 ECB
        var ecb = new EntityCommandBuffer(Allocator.Temp);

        foreach (var (sceneRef, entity) in 
                 SystemAPI.Query<RefRO<SceneReference>>()
                 .WithNone<SceneLoaderStatus>()
                 .WithEntityAccess())
        {
            // 配置加载参数：
            // SceneLoadFlags.NewInstance 允许同一个场景被多次加载为不同的副本
            // SceneLoadFlags.BlockOnStreamIn 会阻塞直到加载完毕（为了不卡顿通常不写这个，这里仅做展示）
            var loadParams = new SceneSystem.LoadParameters
            {
                Flags = SceneLoadFlags.NewInstance 
            };

            // 调用底层 SceneSystem 进行异步加载
            // 返回的 sceneEntity 是一个极具价值的句柄，它身上挂载了 SceneData 等状态组件
            Entity sceneEntity = SceneSystem.LoadSceneAsync(
                state.WorldUnmanaged, 
                sceneRef.ValueRO.SceneGUID, 
                loadParams
            );
            
            // 打上标记，防止下一帧重复提交加载请求
            ecb.AddComponent<SceneLoaderStatus>(entity);
            
            // 你甚至可以将 sceneEntity 存下来，方便以后通过 ecb.DestroyEntity(sceneEntity) 直接卸载场景
        }

        // 立即执行缓冲池中的指令
        ecb.Playback(state.EntityManager);
    }
}

// 对应的空组件，仅作为状态标记使用（Tag Component）
public struct SceneLoaderStatus : IComponentData {}
```

---

## 1. 数据转换与基建：Authoring & Baking

### 核心概念
ECS 的核心哲学是**数据与逻辑的彻底分离**。
在 Unity 编辑器里，美术和策划依然需要可视化地拖拽、配置属性，因此他们操作的必然是基于 `MonoBehaviour` 的传统 `GameObject`。但在游戏运行时，我们需要将这些面向对象的数据彻底抛弃，只保留纯数据组成的实体（`Entity`）。

这个神圣的转化过程被称为 **Baking（烘焙）**，而挂载在 GameObject 上用于提供待转换数据的 MonoBehaviour 脚本，我们称之为 **Authoring Component（受权组件）**。

### 常规用法
要完成一次数据转换，你需要做三件事：
1. **定义数据组件**：创建一个继承自 `IComponentData` 的纯数据结构体（必须是 blittable 的值类型）。
2. **编写 Authoring 组件**：创建一个继承自 `MonoBehaviour` 的普通脚本，挂载到 GameObject 上，用于在 Inspector 中暴露参数。
3. **编写 Baker 类**：在 Authoring 脚本内部（或外部）创建一个继承自 `Baker<T>` 的类。在重写的 `Bake` 方法中，调用 `GetEntity()` 获取对应的实体，然后通过 `AddComponent()` 把从 MonoBehaviour 中读取到的数据塞入实体中。

> **架构师视角 (底层考量)**：为什么需要复杂的 Baker 管道，而不是直接 GetComponent 读取？
> 传统 `MonoBehaviour` 是大而全的：保存数据、处理逻辑、序列化统统包揽。它们离散地分布在托管堆（Heap）的各个角落。如果 CPU 试图遍历它们，会导致严重的**缓存未命中（Cache Miss）**，这也是为什么以前成千上万个 Update 会卡死游戏的原因。
> `Baker` 的作用就像是一个运行在 Editor 到 PlayMode 过渡阶段（或者打包阶段）的**炼油厂**。它在封闭的、独立的世界中确定性（Deterministically）地运行，将散乱的 OOP 数据榨取出最纯粹的结构体（Structs），并将它们分门别类塞进 ECS 特有的连续内存块（Chunk）中。一旦烘焙完成，原本的 GameObject 壳子就会被剥离抛弃。

### 源码进阶
`Baker<T>` 的底层实际继承自 `IBaker` 接口，并挂靠在引擎的 `BakingSystem` 中。在复杂的项目中，一个物体的烘焙数据往往不只来源于它自身的 `MonoBehaviour` 字段。

**依赖声明与增量烘焙管线**：
比如你读取了一个 `ScriptableObject` 配置表，或者读取了其子节点 Transform 的位置。如果不加以声明，当你只修改了配置表而没有修改当前 GameObject 时，引擎不会知道它需要重新烘焙！这时必须在 Baker 内部调用 `DependsOn(GameObject)` 或 `DependsOn(ScriptableObject)` 来主动声明依赖网。这样引擎就能做到极速的**增量重烘焙（Incremental Baking）**，而无需每次都重新烘焙整个大场景。

**预制体烘焙**：
在 ECS 中没有 `GameObject.Instantiate`。如果你想动态生成子弹，你必须在烘焙阶段把拖进来的 `GameObject Prefab` 先转换为 ECS 世界的 `Entity Prefab`。通过调用 `GetEntity(authoring.Prefab, TransformUsageFlags.Dynamic)`，引擎会递归地去烘焙那个预制体，并将其作为一个整数 ID 返回给你，供系统在运行时使用。

### 参考代码

```csharp
using UnityEngine;
using Unity.Entities;
using Unity.Mathematics;

// 1. 定义纯数据组件。注意，只能包含 blittable 的值类型！不能包含 string, 类或接口引用。
public struct TurretData : IComponentData
{
    public float FireRate;
    public Entity ProjectilePrefab; // ECS 世界的预制体句柄
    public float3 SpawnOffset;
}

// 2. Authoring MonoBehaviour：只负责在 Inspector 面板中展示，供开发人员配置
public class TurretAuthoring : MonoBehaviour
{
    [Header("Base Settings")]
    public float FireRate = 1.0f;
    public GameObject ProjectilePrefab; // 策划拖拽的普通 GameObject 预制体
    public Transform SpawnPoint; // 开火特效所在的子节点
    
    [Header("Global Overrides")]
    public WeaponSettingsSO WeaponSettings; // 全局的 ScriptableObject 配置文件

    // 3. 嵌套的 Baker 类负责具体的转换工作
    class Baker : Baker<TurretAuthoring>
    {
        public override void Bake(TurretAuthoring authoring)
        {
            // GetEntity 获取当前挂载了该组件的 GameObject 对应的实体。
            // TransformUsageFlags.Dynamic 极其重要：它告诉引擎这个实体在运行时会发生位移或旋转，
            // 引擎才会为它生成 LocalTransform 和 LocalToWorld 等核心矩阵组件。
            var entity = GetEntity(TransformUsageFlags.Dynamic);

            // 【架构关键】：声明烘焙依赖！
            // 如果策划在项目里修改了 WeaponSettingsSO 的数值，引擎会侦测到这个依赖，
            // 从而自动触发这个炮塔的重新烘焙，保证运行时数据始终是最新的。
            DependsOn(authoring.WeaponSettings);

            // 同样，如果拖拽的子节点 Transform 发生变化，也要重烘焙
            DependsOn(authoring.SpawnPoint);

            // 将拖入的 GameObject Prefab 转化为 Entity Prefab，并缓存为 ECS 引用
            Entity prefabEntity = GetEntity(authoring.ProjectilePrefab, TransformUsageFlags.Dynamic);

            // 业务逻辑：混合本地和全局配置，提取出最终的纯数值
            float finalFireRate = authoring.FireRate;
            if (authoring.WeaponSettings != null)
            {
                finalFireRate *= authoring.WeaponSettings.FireRateMultiplier;
            }

            // 提取局部坐标偏移，剥离对原 Unity Transform 组件的依赖
            float3 offset = math.float3(0, 0, 0);
            if (authoring.SpawnPoint != null)
            {
                offset = authoring.SpawnPoint.localPosition;
            }

            // 将计算好的最纯粹的数据组装并挂载给当前实体
            AddComponent(entity, new TurretData
            {
                FireRate = finalFireRate,
                ProjectilePrefab = prefabEntity,
                SpawnOffset = offset
            });
        }
    }
}
```

---

## 2. 逻辑引擎：ISystem 与 SystemAPI

### 核心概念
系统（`System`）是业务逻辑的唯一载体。在最新的 ECS 规范中，推荐使用无托管系统（Unmanaged System）即 `ISystem` 接口。由于它是一个纯结构体（struct），它完全不涉及托管堆的分配，可以通过 Burst 编译器编译成极高效率的底层汇编机器码。

### 常规用法
一个标准的系统通常需要：
1. 声明 `partial struct` 并继承 `ISystem`。
2. 为结构体和所有的生命周期方法（`OnCreate`, `OnUpdate`）打上 `[BurstCompile]` 标签以开启极限优化。
3. 在 `OnCreate` 中使用 `state.RequireForUpdate<T>()` 防止系统空转（即场景中不存在特定组件时不执行 Update）。
4. 在 `OnUpdate` 中，通过 `SystemAPI.Time.DeltaTime` 获取帧时间，并通过 `SystemAPI.Query<RefRW<T>, RefRO<U>>()` 在主线程安全地遍历和修改实体数据。

> **架构师视角 (底层源码与机制)**：为什么必须用 partial struct 还要加 ref SystemState？
> 如果系统是普通的 C# `class`，哪怕里面不写任何 new 操作，系统实例本身就活在 GC 托管堆上。而 `ISystem` 通过 `struct` 声明，使得它的实例直接存活在 ECS 引擎底层的非托管内存中。这里的 `ref SystemState state` 就像是一条“脐带”，它把引擎底层的实体管理器（`EntityManager`）、依赖图（`Dependency`）等全部句柄以引用的形式暴露给你。
> 
> **Source Generator（源码生成器）的黑魔法**：当你写下看起来像魔法一样的 `SystemAPI.Query<T>()` 时，底层并不是像 `GetComponent` 那样去运行时做低效的反射查找。Unity 的 Roslyn 编译器会在你敲代码保存的瞬间，拦截这段代码，并在后台为你生成一份极为晦涩的隐藏源码。它把这段 `foreach` 循环展开成了针对 `ArchetypeChunk`（原型块）指针的底层 `while` 和 `for` 嵌套循环，并自动生成和缓存好了对应的 `EntityQuery` 对象。
> 
> **BurstCompile 的极限加速**：底层使用了 LLVM 编译器进行深度的 AOT（提前编译）优化。Burst 不仅干掉了 C# 虚拟机，更强大的是它的**自动向量化（Auto-Vectorization）**能力。它能识别你的循环，并利用 CPU 的 SIMD（单指令多数据流）指令集。在循环 100 个同类组件时，CPU 可以用一个时钟周期同时计算 4 或 8 个组件的数学运算。

### 源码进阶
**SystemAPI 的隐藏机制**：你常用的 `SystemAPI.Time.DeltaTime`，并不是普通的全局静态变量。在源码层面，`SystemAPI` 会在背后隐式地调用 `state.EntityManager.GetComponentData<TimeData>(...)` 读取时间单例实体。

**系统执行时序控制**：
在默认情况下，系统会在 `SimulationSystemGroup` 中每帧按随机（或者依赖关系）顺序被调用。但你可以显式干预：
- `[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]`：将系统划入固定步长（类似 `FixedUpdate`）的逻辑组中。
- `[UpdateAfter(typeof(SystemA))]` 与 `[UpdateBefore(typeof(SystemB))]`：精确控制系统的串联顺序。

**复杂过滤查询与 QueryBuilder**：
针对实体的复杂条件筛选，我们有更多的 API：
- `.WithNone<T>()`：排除掉身上挂有某个特定组件的实体（ECS 中最廉价的 if 分支替代方案）。
- `.WithAny<T1, T2>()`：只要带有 T1 或者 T2 之一即可命中。
- `SystemAPI.QueryBuilder()`：当你需要动态构建严苛的查询对象（`EntityQuery`）时使用。
- `query.ToEntityArray(Allocator.Temp)` 与 `query.ToComponentDataArray<T>()`：把符合条件的实体打平为一个普通数组，方便做两层嵌套循环（例如求两个实体间的最近距离）。

### 参考代码

```csharp
using Unity.Burst;
using Unity.Collections;
using Unity.Entities;
using Unity.Transforms;
using Unity.Mathematics;

// 控制执行时序：必须在自带的 Transform 计算组之前执行
[UpdateBefore(typeof(TransformSystemGroup))] 
// 标记开启 Burst 优化
[BurstCompile]
public partial struct AdvancedMovementSystem : ISystem, ISystemStartStop
{
    private EntityQuery movementQuery;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        // 动态构建一个极其严苛的筛选器
        // 条件：具有读写权限的 LocalTransform，具有 Velocity，但绝对不能拥有 FrozenTag 标签
        movementQuery = SystemAPI.QueryBuilder()
            .WithAllRW<LocalTransform>()
            .WithAll<Velocity>()
            .WithNone<FrozenTag>()
            .Build();

        // 告诉引擎：除非场景里有满足这个 query 的实体，否则不要浪费 CPU 呼叫我的 OnUpdate
        state.RequireForUpdate(movementQuery);
    }

    [BurstCompile]
    public void OnStartRunning(ref SystemState state)
    {
        // 高级接口：当系统第一次满足 RequireForUpdate 条件，或者被重新启用时被调用
        // 适合在此处一次性分配某些长生命周期的 NativeArray 缓存
    }

    [BurstCompile]
    public void OnStopRunning(ref SystemState state)
    {
        // 当系统不再满足更新条件或被销毁时调用
        // 适合清理需要手动 Dispose 的底层内存，防止严重泄露
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        float dt = SystemAPI.Time.DeltaTime;

        // 【最常规的遍历】：主线程 foreach，编译器会自动翻译为 Chunk 循环
        // 注意 RefRW 和 RefRO 的精确声明，如果写错会导致底层读写锁冲突
        foreach (var (transform, velocity) in 
                 SystemAPI.Query<RefRW<LocalTransform>, RefRO<Velocity>>()
                 .WithNone<FrozenTag>())
        {
            transform.ValueRW.Position += velocity.ValueRO.Value * dt;
        }

        // ==============================================================
        // 【高级用法】：动态查询打平数组，供 O(N^2) 嵌套碰撞/距离检测使用
        // ==============================================================
        // 警告：将 Chunk 数据转换为连续原生数组有内存拷贝开销。
        // 只有在需要随机访问，或者两两多重嵌套对比时才使用这种策略！
        
        // 分配临时内存存放所有符合条件的位置和 ID
        var allPositions = movementQuery.ToComponentDataArray<LocalTransform>(Allocator.Temp);
        var allEntities = movementQuery.ToEntityArray(Allocator.Temp);

        foreach (var (transform, entity) in 
                 SystemAPI.Query<RefRO<LocalTransform>>()
                 .WithAll<Velocity>()
                 .WithEntityAccess())
        {
            // 内层嵌套循环遍历刚刚打平的数组
            for (int i = 0; i < allPositions.Length; i++)
            {
                if (entity == allEntities[i]) continue; // 避免与自己的位置进行对比

                // 使用 math.distancesq 使用平方计算以规避耗时的开方操作 sqrt
                float distSq = math.distancesq(transform.ValueRO.Position, allPositions[i].Position);
                if (distSq < 1.0f)
                {
                    // 检测到极其靠近的其他实体，执行躲避或碰撞处理...
                }
            }
        }
        
        // 使用 Allocator.Temp 的数组，会在这个函数 return 的瞬间被引擎自动清理，十分安全。
    }
}

// 相关组件定义
public struct Velocity : IComponentData { public float3 Value; }

// 这个被称为“标签组件（Tag Component）”，内部为空，仅仅作为标记来开关逻辑查询，开销为 0
public struct FrozenTag : IComponentData { }
```

---

## 3. 高性能并行计算：Jobs 系统 (IJobEntity & IJobChunk)

### 核心概念
ECS 的数据虽然已经极其紧凑，但如果拥有几十万个实体，单靠主线程的 `SystemAPI.Query` 进行串行遍历依旧会达到物理瓶颈。我们需要使用 Job System 把任务拆散，分发给所有闲置的 CPU 核心进行并行计算（Parallel Computing）。

ECS 为我们准备了两种不同维度的 Job 写法：
1. **基于实体的语法糖 `IJobEntity`**
2. **基于底层内存块的硬核架构 `IJobChunk`**

### 常规用法
在 ECS 中，常规的 Job 编写分为两派，它们在使用习惯上有显著差异：

**1. `IJobEntity` 的常规用法（最简单且最推荐）**：
- **定义**：声明一个 `partial struct` 继承自 `IJobEntity`，并打上 `[BurstCompile]` 标签。
- **参数声明**：编写 `Execute` 方法，**直接将你需要的组件作为参数**传入（`ref` 代表读写，`in` 代表只读）。
- **派发**：在系统的 `OnUpdate` 中实例化 Job，**无需传递任何查询或依赖**，直接调用 `job.Schedule()` 和 `job.ScheduleParallel()` 即可隐式派发到线程池。

**2. `IJobChunk` 的常规用法（面向底层内存块）**：
- **定义**：声明一个 `struct` 继承自 `IJobChunk`，并打上 `[BurstCompile]` 标签。
- **获取句柄**：必须在 System 的 `OnUpdate` 中，通过 `SystemAPI.GetComponentTypeHandle<T>()` 提前获取你需要访问组件的类型句柄，并赋值给 Job 结构体的字段。
- **固定参数**：它的 `Execute` 方法参数是固定的（传入 `ArchetypeChunk` 等），**无法直接传入组件参数**。需要在方法内部通过之前传入的句柄从 Chunk 中抓取 `NativeArray` 进行批量遍历。
- **显式派发**：调用 `Schedule` 和 `ScheduleParallel` 时，**必须显式传入 `EntityQuery` 和当前的系统依赖 `state.Dependency`**，并将返回值（新的 JobHandle）重新赋给 `state.Dependency` 以维系多线程执行链。

> **架构师视角 (多线程调度依赖图与锁的废弃)**：如何在不使用锁的前提下保证多线程安全？
> 在传统的 C# 多线程中，遇到读写冲突我们要用 `lock`，但这会使得并发退化为排队，性能暴跌。ECS 的做法是抛弃锁，建立一张极其严密的 **依赖图（Dependency Graph）**。
> 当一个系统要启动 Job 时，调度器（Job Scheduler）会扫描你传入的类型句柄。如果 Job A 和 Job B 都声明自己只是去读取 `[ReadOnly] LocalTransform`，调度器发现无写冲突，就会立即把它们同时推入不同的 CPU 线程；但如果接下来进入的 Job C 声明自己要读写（修改） `RefRW LocalTransform`，调度器就会在依赖图里加入一条“边”，强制挂起 Job C，让它老老实实等待 Job A 和 B 执行完毕后再开工。
> 这也是为什么我们一定要精确区分读和写！如果你本意只是去读取数据，但在参数里写成了 `ref` 或者忘了加 `[ReadOnly]`，调度器会粗暴地阻止后续的其他线程接入，引发“虚假死锁（False Dependency）”，导致性能暴跌。

### 源码进阶
**深入 Schedule 与 ScheduleParallel 的 API 底层**：
在 ECS 源码（`Unity.Entities`）中，`IJobEntity` 和 `IJobChunk` 的调度方式有着本质的区别。
- **`IJobEntity` 的调度**：基于源码生成器（Source Generator），其 `Schedule` 和 `ScheduleParallel` 扩展方法可以实现极简调用。如果在 `ISystem` 内部直接调用 `job.Schedule()` 和 `job.ScheduleParallel()`，编译器会自动为你隐式注入当前的 `SystemState.Dependency`，并根据你在 `Execute` 方法中声明的参数，自动反推构建出隐含的 `EntityQuery`。你也可以通过 `job.Schedule(EntityQuery query)` 和 `job.ScheduleParallel(EntityQuery query)` 显式传入自定义查询来覆盖默认行为。
- **`IJobChunk` 的调度**：`IJobChunk` 是面向底层内存块的接口，**完全不具备自动推导能力**。其 `Schedule` 和 `ScheduleParallel` 扩展方法强制要求显式传入 `EntityQuery`（告诉调度器处理哪些内存块）以及前置的 `JobHandle`。开发者必须手动捕获和传递系统的依赖链：`state.Dependency = job.ScheduleParallel(query, state.Dependency)`。

**Execute 函数的传参设置与特性（Attribute）查询支持**：
这两种接口在实现结构体的 `Execute` 方法签名上截然不同，决定了它们对特性和查询的支持度。
1. **`IJobEntity` 的灵活传参与查询特性**：
   `IJobEntity` 本身是一层高级语法包装，其 `Execute` 参数极其灵活。你不仅可以传入具体的组件（`ref` 代表读写，`in` 代表只读），甚至可以传入 `Entity` 实体本身。
   它支持强大的特性注入：
   - **参数级标签**：支持传入 `[EntityIndexInQuery] int entityIndex`（获取全局查询中的唯一递增索引，极度适合做并发安全的数组定点写入）和 `[ChunkIndexInQuery] int chunkIndex`（获取当前实体所在的块索引，专用于配合 ECB `ParallelWriter` 保障多核乱序创建实体时的确定性）。
   - **结构体级查询过滤特性**：除了传参，你还可以在 `IJobEntity` 结构体声明上方打上 `[WithAll(typeof(T))]`、`[WithNone(typeof(T))]`、`[WithAny(typeof(T))]` 或 `[WithOptions(EntityQueryOptions.IgnoreComponentEnabledState)]` 等特性，让编译器在自动生成隐含 `EntityQuery` 时直接带上这些严苛的过滤条件。

2. **`IJobChunk` 的硬核固定传参**：
   相比之下，`IJobChunk` 的工作线程直接抓取足足 16KB 的 `ArchetypeChunk`，其 `Execute` 签名被**严格焊死**：
   `void Execute(in ArchetypeChunk chunk, int unfilteredChunkIndex, bool useEnabledMask, in v128 chunkEnabledMask)`
   它不支持在参数上附加任何高级特性。它的查询过滤完全依赖于调度 `Schedule` 时传入的那个显式 `EntityQuery`。
   在 `Execute` 内部，你无法通过参数直接拿到实体的组件，而是必须在系统外围拿到 `ComponentTypeHandle<T>`，在方法内亲自通过 `chunk.GetNativeArray(ref handle)` 获取组件在内存中连在一起的首地址指针。这种遍历完全省去了对每个实体的解引用（Dereference）跳转开销，契合 CPU 的 L1/L2 缓存行，是真正的物理极限寻址。

> **架构师视角 (深层解惑：IJobChunk 的掩码之谜)**：
> **问题**：既然 `EntityQuery` 能够过滤被 Disable（禁用）的组件，为什么 `IJobChunk.Execute` 的签名里还要强行要求传入 `useEnabledMask` 和 `chunkEnabledMask`？
> 
> **解惑**：原因在于 **`EntityQuery` 的过滤精度最高只能到达“Chunk（块）”级别**，无法把 Chunk 内部的个别 Entity 剔除掉。
> 1. **避免 Structural Change**：`IEnableableComponent` 禁用组件只是在 Chunk 头部的元数据里将代表该实体的 Bit 从 1 翻转为 0，数据和实体依然在这个 Chunk 里。
> 2. **脏块的传递**：当 `EntityQuery` 扫描到一个 Chunk 时，只要这个块里**还有哪怕 1 个**符合条件的 Enabled 实体，Query 就会判定该块合法，并将包含（比如 99 个 Disabled + 1 个 Enabled 混合的）“脏块”一整块打包传给 `IJobChunk.Execute`。因为 Chunk 是物理连续的，没法切碎。
> 3. **开发者必须亲自过滤**：如果你在这个“脏块”里无脑写下 `for (int i=0; i<chunk.Count; i++)`，就会把那 99 个已经失效的实体全算进去。因此，引擎强制传给你 `useEnabledMask`（告诉你这个块里有没有混入内鬼）和 `v128 chunkEnabledMask`（128位宽的 SIMD 掩码）。一旦 `useEnabledMask` 为 `true`，你在遍历时就必须结合这个掩码进行位运算过滤，这也是为什么官方示例为了省事会写一句 `Assert.IsFalse(useEnabledMask)` 来断言保证安全。
> 4. **IJobEntity 的隐藏魔法**：`IJobEntity` 之所以不用写这堆掩码，是因为源码生成器在后台将其转译为 `IJobChunk` 时，自动帮你塞入了这坨用于判定掩码的 `if` 逻辑。

### 参考代码

```csharp
using Unity.Burst;
using Unity.Burst.Intrinsics;
using Unity.Collections;
using Unity.Entities;
using Unity.Transforms;

[BurstCompile]
public partial struct JobifiedMovementSystem : ISystem
{
    private EntityQuery movementQuery;

    [BurstCompile]
    public void OnCreate(ref SystemState state)
    {
        movementQuery = SystemAPI.QueryBuilder()
            .WithAllRW<LocalTransform>()
            .WithAll<Velocity>()
            .Build();
    }

    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        float dt = SystemAPI.Time.DeltaTime;

        // ==========================================
        // 【方案一：使用 IJobEntity (简单、高效且最受推荐)】
        // ==========================================
        var simpleJob = new SimpleMovementJob
        {
            DeltaTime = dt
        };
        // IJobEntity 不需要你操心依赖关系。它在内部隐式地读取 state.Dependency 
        // 并在执行后将新的 JobHandle 重新挂载回系统状态。
        simpleJob.ScheduleParallel();


        // ==========================================
        // 【方案二：使用 IJobChunk (硬核极致性能，适合极端重度运算)】
        // ==========================================
        var chunkJob = new ChunkMovementJob
        {
            // 获取底层句柄。注意：false 表示我需要读写！
            TransformTypeHandle = SystemAPI.GetComponentTypeHandle<LocalTransform>(false), 
            // true 表示我仅仅读取它！这是打破依赖堵塞的关键参数。
            VelocityTypeHandle = SystemAPI.GetComponentTypeHandle<Velocity>(true),         
            DeltaTime = dt
        };

        // 与 IJobEntity 不同，IJobChunk 必须显式传递并接管依赖树！
        // 这一句确保了当前 Job 链条不会在多系统混战中断裂
        state.Dependency = chunkJob.ScheduleParallel(movementQuery, state.Dependency);
    }
}

// ---------------------------------------------
// IJobEntity 示例：优雅的语法糖
// ---------------------------------------------
[BurstCompile]
partial struct SimpleMovementJob : IJobEntity
{
    public float DeltaTime;

    // ref 代表读写 (RW), in 代表只读 (RO)
    // 这里的 entityIndex 就是高级标签，它为你提供了 0 到 N-1 的全局绝对唯一序号
    void Execute(ref LocalTransform transform, in Velocity velocity, [EntityIndexInQuery] int entityIndex)
    {
        transform.Position += velocity.Value * DeltaTime;
    }
}

// ---------------------------------------------
// IJobChunk 示例：深入指针与连续内存块
// ---------------------------------------------
[BurstCompile]
struct ChunkMovementJob : IJobChunk
{
    // 组件类型句柄的缓存
    public ComponentTypeHandle<LocalTransform> TransformTypeHandle;
    
    // 【致命细节】：哪怕你在上面写了 true，这里依然必须硬性打上 [ReadOnly] 标签
    // 否则 Burst 和 Job 调度器会立刻判定存在数据竞争风险
    [ReadOnly] public ComponentTypeHandle<Velocity> VelocityTypeHandle;
    
    public float DeltaTime;

    // Execute 的入口是一整个包含了几十上百个实体的 Chunk 块
    public void Execute(in ArchetypeChunk chunk, int unfilteredChunkIndex, bool useEnabledMask, in v128 chunkEnabledMask)
    {
        // 抓取当前 16KB 内存块内，这两种组件排排坐的连续原生数组指针
        var transforms = chunk.GetNativeArray(ref TransformTypeHandle);
        var velocities = chunk.GetNativeArray(ref VelocityTypeHandle);
        
        // 开始基于 Chunk 内部实体数量的高密度循环
        // 注意：这里我们演示如何利用 useEnabledMask 和 chunkEnabledMask 进行硬核的安全过滤
        
        // 如果这个 Chunk 内部有被 Disable 的实体混合在里面
        if (useEnabledMask)
        {
            // 使用 ChunkEntityEnumerator 这个官方提供的轻量级迭代器，它可以快速解析 v128 掩码
            var enumerator = new ChunkEntityEnumerator(useEnabledMask, chunkEnabledMask, chunk.Count);
            
            // 它会自动跳过掩码为 0 的索引，只吐出合法启用的索引 i
            while (enumerator.NextEntityIndex(out int i))
            {
                transforms[i] = transforms[i].Translate(velocities[i].Value * DeltaTime);
            }
        }
        else
        {
            // 如果 useEnabledMask 为 false，说明这个块极其纯净，全部是合法的！
            // 直接全速全量遍历，享受最高级别的 SIMD 优化和缓存命中率！
            for (int i = 0, chunkEntityCount = chunk.Count; i < chunkEntityCount; i++)
            {
                transforms[i] = transforms[i].Translate(velocities[i].Value * DeltaTime);
            }
        }
    }
}
```

---

## 4. 运行时生命周期与层级管控：ECB 与 DynamicBuffer

### 核心概念
我们在写游戏逻辑时经常需要实例化敌人、发射子弹或是怪物阵亡。如果你在 `IJobEntity` 或系统遍历过程中直接调用 `state.EntityManager.Instantiate` 或 `DestroyEntity`，Unity 引擎会直接弹红字报错。因为所有针对实体增删的生命周期行为都必须被延迟执行，这就是 **EntityCommandBuffer (ECB)** 存在的原因。

另一方面，ECS 的组件大小是严格固定的，如果你需要在一个实体上保存变长列表（比如角色的路点列表或子实体引用），就必须使用特殊的缓冲器概念——**DynamicBuffer（动态缓冲）**。

### 常规用法
**ECB 的获取与执行**：
1. **通过系统单例获取（安全/推荐）**：使用 `SystemAPI.GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>().CreateCommandBuffer(state.WorldUnmanaged)`。它会在系统的特定阶段（如 Simulation 刚开始或结束时）自动帮你结算和销毁池子，完全无需手动干预。
2. **手动分配立即执行（适用于主线程轻量操作）**：直接 `new EntityCommandBuffer(Allocator.Temp)`，记录指令后，必须在当前逻辑末尾手动调用 `ecb.Playback(state.EntityManager)` 立即生效。

**父子层级与缓冲获取**：
在 ECS 中建立父子关系非常简单，直接在子实体上添加 `Parent` 组件指向父实体即可。底层系统侦测到后，会自动在父实体上生成一个包含所有子对象引用的 `DynamicBuffer<Child>` 列表。你可以通过 `SystemAPI.GetBuffer<Child>(parentEntity)` 获取并遍历该缓冲。

> **架构师视角 (Structural Change 结构性改变的恐怖代价)**：为什么绝对不能在遍历中直接销毁或生成实体？
> 在 ECS 中，实体并不是一个活在堆里的对象。它仅仅是住在 16KB Chunk 里的一段数据。当你给实体增加/移除组件，或者干脆销毁实体时，这个实体的“身份证”（Archetype 原型）发生改变。此时，引擎底层必须强行把它所在 Chunk 的内存进行物理深拷贝（memcpy），搬移到另一个符合它身份的全新 Chunk 中，并重排所有的全局索引。这被称为 **Structural Change (结构性改变)**。
> 试想一下：你的 Job 线程正通过指针开开心心地遍历着第 5 号 Chunk，结果另一个线程突然把中间的实体给杀了，内存块瞬间被抽空或移位。你的指针就会发生越界并引发游戏崩溃。
> **同步点（Sync Point）的智慧**：ECB 本质是一个“事件流水账”记录器。所有试图破坏内存结构的操作，都只在 ECB 里记录一条 Command 而不马上执行。等到一帧结束，所有闲杂人等（Job 线程）都下班了，引擎会安排一个单线程在这个绝对安全的“同步点”里，一次性、确定性地（Deterministically）把这笔账本里的操作全部回放生效。

### 源码进阶
**多线程乱序下的救星：ECB 并发写入器 (ParallelWriter)**
如果你在 `ScheduleParallel` 开启了多线程，连往 ECB 里记录命令也是不安全的！你需要调用 `ecb.AsParallelWriter()` 拿到一个支持并发写入的副本。写入命令时你必须传入 `[ChunkIndexInQuery] int sortKey` 作为首个参数。因为多核系统下谁先写账本是随机的，有了这个 `sortKey`，系统在最终结算回放时会重新将命令排好序，保证任何环境下多核乱序生成的实体其最终 ID 和顺序都高度确定。

**变长数组：DynamicBuffer<T> 的内部扩容奥秘**
继承自 `IBufferElementData` 的组件，最绝妙的地方是它的特性 `[InternalBufferCapacity(N)]`。如果你设定 N 为 8，那么只要存入的路点不超过 8 个，这 8 个结构体会非常紧凑地塞在 16KB 的 Chunk 内存中，不产生任何 GC，读取极快；而一旦第 9 个数据进入，ECS 引擎会**静默且透明地**去外部的非托管堆上分配一块大内存转移走所有数据，仅在 Chunk 里留下一个指针引用。

**内存分配器 (Allocator) 的生死规则**：
- `Allocator.Temp`：朝生夕死。仅存活在当前函数的 `{}` 周期内，主线程立即使用的 ECB 和临时数组专属。
- `Allocator.TempJob`：寿命稍长。专为传进 Job 设计，Job 跑完后你必须（系统允许最多存活 4 帧）手动调用 `.Dispose()` 将其释放。
- `Allocator.Persistent`：与天同寿。伴随长周期的系统存活，必须在 `OnDestroy` 极其严谨地释放，否则会造成永久内存泄漏。

### 参考代码

```csharp
using Unity.Burst;
using Unity.Collections;
using Unity.Entities;

// ==========================================
// 定义一个可以存变长数据的缓冲组件
// ==========================================
// 告诉引擎：如果路径点小于等于 8 个，放在 Chunk 里紧凑排列以追求极致速度；
// 如果多于 8 个，自动在外部分配堆内存，开发者无须操心。
[InternalBufferCapacity(8)]
public struct WaypointBufferElement : IBufferElementData
{
    public Unity.Mathematics.float3 Position;
}

// ==========================================
// 安全的并行实体生成系统
// ==========================================
[BurstCompile]
public partial struct SafeSpawnerSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // 获取挂靠在 Simulation 阶段尾部的全局 ECB。
        // 它的回放 (Playback) 和释放清理引擎在帧末会自动帮你做。
        var ecbSingleton = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>();
        var ecb = ecbSingleton.CreateCommandBuffer(state.WorldUnmanaged);

        // 为了在多核并行 Job 中安全写入且互不干扰，获取其并发副本 ParallelWriter
        var parallelEcb = ecb.AsParallelWriter();

        float currentTime = (float)SystemAPI.Time.ElapsedTime;

        var job = new SpawnJob
        {
            ECB = parallelEcb,
            CurrentTime = currentTime
        };

        // 将系统派发至所有 CPU 核心并行工作
        job.ScheduleParallel();
    }
}

[BurstCompile]
partial struct SpawnJob : IJobEntity
{
    public EntityCommandBuffer.ParallelWriter ECB;
    public float CurrentTime;

    // chunkIndex 的注入是核心灵魂，用于保障多线程下生成的实体顺序的确定性
    void Execute(in Spawner spawner, [ChunkIndexInQuery] int chunkIndex)
    {
        if (CurrentTime > spawner.NextSpawnTime)
        {
            // 注意看：在 ParallelWriter 的所有方法中，第一个参数都被强制要求传入 sortKey (即 chunkIndex)。
            // 引擎会拿着个 Key 去做结算期的排队整理。
            Entity newEntity = ECB.Instantiate(chunkIndex, spawner.Prefab);
            
            // 为新生的实体覆写它的 Transform，并安全记录进延迟缓冲区
            ECB.SetComponent(chunkIndex, newEntity, Unity.Transforms.LocalTransform.FromPosition(spawner.SpawnPosition));
        }
    }
}
```

---

## 5. 状态管控与代码封装：Enableable、Aspects 与 Managed Components

### 核心概念
ECS 由于严苛的底层数据布局，过去在编码时往往遇到“关闭状态开销大”、“组件入参太多代码杂乱”等痛点。为此 ECS 引入了三大解决方案：
1. **Enableable Component (可开关组件)**：让你可以极低开销地禁用或启用实体的某个行为。
2. **Aspect (切面)**：将多个数据组件“打包”为一个面向对象的虚拟结构体。
3. **Managed Component (托管组件)**：允许我们在纯净的 ECS 数据世界里，持有对传统 `GameObject` 或其它 C# 类的引用。

### 常规用法
- **Enableable 用法**：在声明组件时继承 `IEnableableComponent` 即可。你可以使用 `SystemAPI.SetComponentEnabled<T>(entity, false)` 进行开关。一旦设为 false，常规的 `SystemAPI.Query` 将再也匹配不到该实体，等同于该组件已被移除。
- **Aspect 用法**：定义 `readonly partial struct XXXAspect : IAspect`。在里面将关联的 `RefRW<T>` 和 `RefRO<U>` 字段组合起来，并提供类似面向对象的公开方法（如 `movement.Move()`）。
- **Managed 用法**：只需把 `IComponentData` 的 `struct` 改为 `class` 即可。此时你可以在里面放置 `GameObject`、`Transform` 等 Unity 原生对象的引用。

> **架构师视角 (各种妥协与进阶设计的考量)**：
> 1. **O(1) 的掩码魔法 (Enableable)**：在以往，我们要让一个巡逻 AI 进入眩晕状态，只能使用 `ecb.RemoveComponent<Patrol>`。这会触发高昂的 Chunk 数据物理搬移（Structural Change）。Enableable 机制直接在 16KB Chunk 的内部元数据头部放入了一个 128 位的位掩码（`v128 chunkEnabledMask`）。禁用组件仅仅是利用位运算反转了一个 Bit，时间复杂度为绝对的 O(1)！数据还是原原本本留在原地。
> 2. **找回面向对象的尊严 (Aspect)**：随着核心业务变重，`SystemAPI.Query` 的入参可能长达十几个变量。`Aspect` 利用 Source Generator 把零散的指针封装打包。它对外暴露了高内聚的业务函数，对内依然是干净利落的内存操作，这是面向数据编程（DOD）体系下最完美的 OOP 语法糖。
> 3. **痛苦的性能妥协 (Managed)**：为什么 ECS 那么快？因为没 GC！但在混合开发中我们必须控制原生的摄像机或 UGUI。托管组件（class）在 Chunk 底层只是存放了一个“整型句柄（Handle ID）”，暗中指向远端托管堆里的那个对象。**致命代价**是：一旦你的系统获取了托管组件（比如 `SystemAPI.ManagedAPI`），该系统（或者包含其操作的 OnUpdate）**绝对不能被标记为 `[BurstCompile]`**，它将立刻跌落神坛，退化成普通的 Mono C# 性能。

### 源码进阶
**高级 Enableable 操作**：如果你不想通过 Entity ID 去繁琐地查询和设置组件的启用状态，可以直接在 Query 中声明提取 `EnabledRefRW<T>`。然后在系统循环内部把 `ValueRW` 置为 `false`，这样就能批量瞬间封杀几十万个实体的状态而毫无延迟。如果在遍历时你想连带“处于关闭状态”的实体也一起查出来处理，需在 Query 后附加 `.WithOptions(EntityQueryOptions.IgnoreComponentEnabledState)` 以忽略掩码拦截。

### 参考代码（三个时代的代码进化史：传统 / Aspect / Enableable Aspect）

```csharp
using Unity.Burst;
using Unity.Entities;
using Unity.Transforms;
using Unity.Mathematics;

// ==== 1. 相关的组件定义：附带了可极速开关的接口 ====
public struct MovementSpeed : IComponentData, IEnableableComponent
{
    public float Value;
}

// ==== 2. 划时代的架构：将数据与逻辑高度聚合的 Aspect 切面 ====
public readonly partial struct MovableAspect : IAspect
{
    // 系统层无需再记忆要获取哪些乱七八糟的底层组件，由 Aspect 统一接管
    readonly RefRW<LocalTransform> m_Transform;
    readonly RefRO<MovementSpeed> m_Speed;
    
    // 【高级进阶】：我们甚至可以直接拿到组件启用状态的写权限指针！
    readonly EnabledRefRW<MovementSpeed> m_SpeedEnabled;

    // 对外暴露高内聚方法
    public void Move(float3 direction, float dt)
    {
        m_Transform.ValueRW.Position += direction * m_Speed.ValueRO.Value * dt;
    }

    public void CheckAndHalt(float3 targetPos)
    {
        // 到达目的地，瞬间封杀速度组件
        if (math.distancesq(m_Transform.ValueRO.Position, targetPos) < 1.0f)
        {
            // 通过直接改写 128 位掩码实现关闭！
            // 不产生任何 Structural Change 结构变动，没有内存跨 Chunk 搬移损耗！
            m_SpeedEnabled.ValueRW = false;
        }
    }
}

// ==== 3. 极度整洁与可维护的 System 逻辑层 ====
[BurstCompile]
public partial struct MovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        float dt = SystemAPI.Time.DeltaTime;
        float3 target = new float3(100, 0, 0);

        // ---【旧时代的繁琐写法（面条代码）】---
        // foreach (var (transform, speed, speedEnabled) in SystemAPI.Query<RefRW<LocalTransform>, RefRO<MovementSpeed>, EnabledRefRW<MovementSpeed>>())
        // { 
        //     transform.ValueRW.Position += speed.ValueRO.Value * dt;
        //     if (...) speedEnabled.ValueRW = false;
        // }

        // ---【新时代的 Aspect 优雅写法】---
        // 底层依然是极致的指针与 Chunk 遍历操作，毫无性能损耗。
        // 但上层已经找回了 OOP 的快乐。
        foreach (var movable in SystemAPI.Query<MovableAspect>())
        {
            movable.Move(new float3(1, 0, 0), dt);
            movable.CheckAndHalt(target);
        }
    }
}
```

> **阶段总结**：ECS 是一门以内存布局和缓存命中率为主导的底层科学。理解了 Chunk 和 Structural Change 的代价，熟练掌握 Burst、Job 的调度策略和 ECB 的命令缓冲，并妥善隔离托管组件，你就能开发出同屏几十万实体依然保持 60 帧的高性能奇迹。
