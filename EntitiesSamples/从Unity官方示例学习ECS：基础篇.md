# 从 Unity 官方示例学习 ECS：基础篇

> **导语**：这份文档是基于 [Unity 官方 ECS 示例仓库](https://github.com/Unity-Technologies/EntityComponentSystemSamples) 的学习笔记，是本人在学习官方代码（代码版本为 Unity6.0 前的提交最后一版）后，使用 Gemini 浓缩和发散的笔记，如果存在误导或问题请在评论区指正。本部分基于基础项目 `@HelloCube` 全面介绍官方仓库中 ECS 的各个底层模块及其具体的 API 使用细节，摒除复杂的业务逻辑干扰，直击核心要素。
>
> **在使用 ECS 时，请始终牢记一个铁律：我们操作的不再是堆内存中的对象（Object），而是紧密排列在连续内存块（Chunk）中的纯数据（Data）。**

---

## 0. SubScene：场景入口与实体的摇篮

### 核心概念

在传统的 Unity 开发中，我们将所有的 `GameObject` 直接放置在主场景（`.unity`）中。主场景通常会在游戏加载时一次性或通过异步方式整体加载到内存中。
由于其基于面向对象的引用关系图（Reference Graph），加载时需要进行大量的堆内存分配、JSON/YAML 反序列化以及繁重的组件初始化（调用 `Awake`、`Start` 等），因此加载时间长、内存开销极大。

而在 ECS 架构中，为了让引擎能够在后台极速异步加载并流式传输（Streaming）海量数据实体，引入了 `SubScene`（子场景）机制。它是连接传统编辑器与 ECS 纯数据世界的唯一合法桥梁。

### 常规用法

在日常开发中，使用 SubScene 的方式为：

1. 在 Hierarchy 面板右键选择 `New Sub Scene` 创建一个新的子场景。
2. 选中所有需要在运行时转换为子场景的 `Scene` 文件。
3. 选中该 SubScene，在 Inspector 面板中勾选“Auto Load”。这样当主场景加载时，该子场景会自动在后台进行流式加载。

> **架构师视角 (底层考量)**：为什么不直接在主场景里跑 ECS，而必须用 SubScene？
> 主场景依然与 Unity 的主线程生命周期强绑定。`SubScene` 本质上是一道数据屏障。在开发阶段（Editor Mode），你可以在 `SubScene` 里像往常一样摆放和编辑可视化的 `GameObject`。
> 但当你点击播放或打包成构建时，引擎会执行一整套叫做 **Entity Scene Conversion (实体场景转换)** 的流程。它会在后台启动一系列的 Baker 系统，把子场景里的所有 OOP 内容“拍碎”，打包成一块块极致紧凑的二进制数据（生成后缀为 `.entities` 的文件）。
> 这样在游戏运行时，ECS 引擎只需要“无脑”地把这些预先处理好的二进制文件直接从硬盘映射到物理内存中（Memory Mapped File 技术），这种加载方式完全绕过了所有的 C# 托管内存分配和垃圾回收（GC）。正是由于去除了反序列化开销，其加载速度是传统 GameObject 实例化速度的成百上千倍。

### 源码进阶

通过阅读 `SceneSystem.cs`（`com.unity.entities@1.2.0`），我们可以发现这不仅是一个单纯的系统，而是一个被 `[BurstCompile]` 高度优化的底层结构体 `partial struct SceneSystem : ISystem, ISystemStartStop`。

在复杂的无缝大世界中，通常需要手动控制场景加载与卸载以保证内存平稳：

- **精准加载参数**：你可以通过 `SceneSystem.LoadParameters` 控制加载策略，其内部包含 `AutoLoad` 与 `Flags`。`SceneLoadFlags.NewInstance` 允许场景被多次实例化；而 `DisableAutoLoad` 在源码层面是被 `AutoLoad` 属性内部直接修改和位运算处理的。
- **丰富的流式状态监控**：调用 `SceneSystem.GetSceneStreamingState` 和 `SceneSystem.GetSectionStreamingState`，可以返回极度细分的加载阶段，如 `LoadedSectionEntities`（只加载了实体但不加载内容）、`FailedLoadingSceneHeader` 或者 `LoadedWithSectionErrors`。
- **带有内存策略的卸载**：在 `SceneSystem.UnloadScene` 时，除了默认的卸载（只释放 Section 内容并保留元数据 Entity 以加速下一次重载外），你还可以传入 `UnloadParameters.DestroyMetaEntities` 来要求引擎彻底销毁场景和段的 Meta Entity，这在内存吃紧时尤为重要。

### 应用场景选型

在实际项目架构中，SubScene 的使用策略通常分为两类：

- **静态基础场景 (Static Base Scene)**：适用于主菜单、独立关卡或小体量地图。这类场景直接在 Inspector 中勾选 "Auto Load" 即可，无需编写代码，引擎会在主场景加载后自动且无缝地将其全部载入内存。
- **无缝大世界与动态区块 (Open World & Streaming)**：适用于大型 RPG 或沙盒游戏。这类场景绝不能勾选 "Auto Load"。你需要将大地图切割成多个独立的 `SubScene` 区块。在运行时，使用 `SceneSystem` 动态计算玩家周围的区块，利用 `SceneSystem.LoadSceneAsync` 预加载玩家即将进入的区域，并调用带有 `DestroyMetaEntities` 标志的 `UnloadScene` 及时释放远处的区块，以此保证巨大地图中的内存水位始终平稳。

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
            var loadParams = new SceneSystem.LoadParameters
            {
                Flags = SceneLoadFlags.NewInstance,
                AutoLoad = true // 内部会自动清除或增加 DisableAutoLoad flag
            };

            // 调用底层 SceneSystem 进行异步加载
            // LoadSceneAsync 返回的 sceneEntity 是一个包含 RequestSceneLoaded 的句柄
            Entity sceneEntity = SceneSystem.LoadSceneAsync(
                state.WorldUnmanaged, 
                sceneRef.ValueRO.SceneGUID, 
                loadParams
            );
            
            // 打上标记，防止下一帧重复提交加载请求
            ecb.AddComponent<SceneLoaderStatus>(entity);
            
            // 卸载场景时如果希望彻底销毁相关实体释放内存，可以调用：
            // SceneSystem.UnloadScene(state.WorldUnmanaged, sceneEntity, SceneSystem.UnloadParameters.DestroyMetaEntities);
        }

        ecb.Playback(state.EntityManager);
    }
}

// 对应的空组件，仅作为状态标记使用（Tag Component）
public struct SceneLoaderStatus : IComponentData {}
```

---

## 1. Authoring & Baking：数据转换与基建

### 核心概念

ECS 的核心哲学是**数据与逻辑的彻底分离**。
在 Unity 编辑器里，美术和策划依然需要可视化地拖拽、配置属性，因此他们操作的必然是基于 `MonoBehaviour` 的传统 `GameObject`。但在游戏运行时，我们需要将这些面向对象的数据彻底抛弃，只保留纯数据组成的实体（`Entity`）。

这个转化过程被称为 **Baking（烘焙）**，而挂载在 GameObject 上用于提供待转换数据的 MonoBehaviour 脚本，我们称之为 **Authoring Component（受权组件）**。

### 常规用法

要完成一次数据转换，你需要做三件事：

1. **定义数据组件**：创建一个继承自 `IComponentData` 的纯数据结构体（必须是 blittable 的值类型）。
2. **编写 Authoring 组件**：创建一个继承自 `MonoBehaviour` 的普通脚本，挂载到 GameObject 上，用于在 Inspector 中暴露参数。
3. **编写 Baker 类**：在 Authoring 脚本内部（或外部）创建一个继承自 `Baker<T>` 的类。在重写的 `Bake` 方法中，调用 `GetEntity()` 获取对应的实体，然后通过 `AddComponent()` 把从 MonoBehaviour 中读取到的数据塞入实体中。

**Baker 类的常规 API 用法**：
在 `Bake` 方法中，你可以使用以下核心内置 API 来完成工作：

- `GetEntity(TransformUsageFlags)`: 极其核心的方法。它返回当前 GameObject 在 ECS 世界中的主实体。并要求你声明 Transform 的使用标志（例如是否会动态移动，或者是否只做渲染），这直接决定了 ECS 引擎会给该实体分配什么矩阵组件。
- `AddComponent<T>()` / `SetComponent<T>()`: 给当前处理的实体添加或修改组件数据。
- `AddBuffer<T>()`: 给实体添加并返回一个 `DynamicBuffer<T>`，用于存储数组型的数据。
- `GetComponent<T>()` / `GetComponentsInChildren<T>()` 等: 替代原生的 `GameObject.GetComponent`。通过 Baker 专属 API 拉取组件，引擎才能自动将其纳入增量烘焙的依赖追踪。
- `AddBlobAsset()`: 添加并注册 BlobAsset 引用。
- `DependsOn(UnityEngine.Object)`: 显式声明外部依赖（如引用了某 `ScriptableObject`）。

> **架构师视角 (底层考量)**：为什么需要复杂的 Baker 管道，而不是直接 GetComponent 读取？
> 传统 `MonoBehaviour` 是大而全的：保存数据、处理逻辑、序列化统统包揽。它们离散地分布在托管堆（Heap）的各个角落。如果 CPU 试图遍历它们，会导致严重的**缓存未命中（Cache Miss）**，这也是为什么以前成千上万个 Update 会卡死游戏的原因。
> `Baker` 的作用就像是一个运行在 Editor 到 PlayMode 过渡阶段（或者打包阶段）的炼油厂。它在封闭的、独立的世界中确定性（Deterministically）地运行，将散乱的 OOP 数据榨取出最纯粹的结构体（Structs），并将它们分门别类塞进 ECS 特有的连续内存块（Chunk）中。一旦烘焙完成，原本的 GameObject 壳子就会被剥离抛弃。

### 源码进阶

通过审查 `Unity.Entities.Hybrid\Baking\Baker.cs`，`Baker<T>` 继承自更底层的抽象类 `IBaker`。在实际开发中，必须掌握以下深层机制：

**关于父子实体嵌套与销毁**：
在烘焙拥有复杂层级的预制体时，如何保证父物体销毁时，子物体也会跟着销毁？
在 Baker 中你不需要编写额外的清理代码。当父对象以及其所有子对象分别被烘焙为 Entity 之后，引擎会在后台生成一个 `LinkedEntityGroup`（动态缓冲区组件）。它会将当前实体以及挂载在它下面的所有子实体统一“捆绑”起来。
在运行时，当你调用 `EntityManager.DestroyEntity(entity)` 销毁父实体时，系统会自动检查它身上是否包含 `LinkedEntityGroup`，如果有，则会递归地销毁里面列出的所有子实体，从而完美模拟了传统 GameObject 层级的生命周期绑定。

> **架构辨析：LinkedEntityGroup vs Parent/Child**
> 既然有了 `LinkedEntityGroup` 关联，为什么实体上还会挂载 `Parent` 和 `Child` 组件？
> 在 ECS 的底层架构中，它们司职完全不同的底层系统：
>
> - `Parent` / `Child` (属于 Unity.Transforms)：**专职空间矩阵层级 (Spatial Hierarchy)**。它们维护了一棵严格的树状结构，仅供 `TransformSystemGroup` (如 `LocalToWorldSystem`) 使用。当父节点的 `LocalTransform`（如平移、旋转、缩放）发生变化时，系统借此递归计算出所有子节点的 `LocalToWorld` 世界矩阵。它只管“空间跟随”，不管“生死”。
> - `LinkedEntityGroup` (属于 Unity.Entities)：**专职生命周期管理 (Lifecycle Management)**。它是一个一维的、扁平化的实体数组（Buffer）。当调用 `EntityManager.Instantiate`（实例化）、`DestroyEntity`（销毁）或 `SetEnabled`（禁用/启用）时，引擎只认这个组件。只要是在这个 Buffer 里的实体，哪怕它根本没有 Transform 空间组件，也会被视为一个逻辑上的整体，同生共死。
> 在默认烘焙流程中，这两个系统是正交且并行的：烘焙一个带层级的 GameObject 预制体，既会生成用于空间计算的 `Parent`，也会生成用于生命周期的 `LinkedEntityGroup`。
>
> **应用场景实战：**
>
> - 只有 `Parent` 没有 `LinkedEntityGroup`：玩家捡起一把场景里原有的独立武器。只需要给武器加上 `Parent` 指向玩家的手部节点，武器会在空间上跟着手移动。但玩家死亡（销毁 Entity）时，武器只会掉落（移除 `Parent`），并不会跟随玩家被摧毁。
> - 只有 `LinkedEntityGroup` 没有 `Parent`：一个“任务系统实体”，它包含了十几个记录任务状态、目标参数的纯逻辑实体（纯数据，压根没有 Transform 组件）。将它们放进一个 `LinkedEntityGroup` 里，放弃任务时，只要销毁任务根实体，所有的子状态实体就会被瞬间一并销毁，避免内存泄露。

**Bake 函数的调用时机**：
Baker 类的 `Bake` 函数绝不会在游戏运行（PlayMode）过程中的每一帧被调用，它是高度确定性的预处理过程。它的调用时机由 `BakingSystem` 控制：

1. Editor 下的修改：当你在 Editor 下修改了场景中的 Authoring 数据、或是修改了其依赖的预制体或 ScriptableObject 时，后台的 `BakingSystem` 会触发增量烘焙（Incremental Baking），只针对改动的部分调用其 `Bake` 方法。
2. PlayMode 转换/打包时：点击 Play 按钮或者进行 Build 游戏时，如果还没有生成对应的二进制 `.entities` 缓存文件，引擎将触发一次完整的 Baking 流程。
3. 运行时无触发：在游戏真正运行后（对于预处理好的子场景），加载场景直接通过内存映射二进制数据（Memory Mapped File），完全绕过了 Baker。运行时的 GameObject 将不复存在，`Bake` 函数也不会有任何消耗。

**隐式依赖声明与增量烘焙管线**：
在 Baker 中，当我们调用类似 `GetComponent<T>()` 或者 `GetComponentInParent<T>()` 等内置拉取方法时，源码中 `_State.Dependencies->DependOnGetComponent(...)` 会自动为当前对象乃至整个父级 Transform 层级注册**隐式依赖**。这意味着当自身或者父节点发生变化时，引擎能自动侦测并触发极速的**增量重烘焙（Incremental Baking）**。

**显式依赖与外部资产绑定**：
如果你读取了一个与当前 GameObject 乃至其 Transform 层级无关的外部引用（例如全局 `ScriptableObject` 配置表，或者毫无关联的其他 GameObject），引擎的隐式依赖分析是无法追踪的！必须在 Baker 内部调用 `DependsOn(ScriptableObject)` 显式声明这条依赖网。

**预制体烘焙与位移标志**：
在 ECS 中没有 `GameObject.Instantiate`。若需动态生成子弹，需在烘焙阶段把拖进来的 `GameObject Prefab` 转换为 ECS 的 `Entity Prefab`。调用 `GetEntity(authoring.Prefab, TransformUsageFlags.Dynamic)` 时，`TransformUsageFlags` 是极其核心的参数：只有设定了 `Dynamic`（或者其它包含位移需求的标志），引擎才会为其分配 `LocalTransform` 和 `LocalToWorld` 矩阵数据，这是剥离传统 Transform 依赖的基石。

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
            // TransformUsageFlags.Dynamic 告诉引擎这个实体在运行时会发生位移或旋转，
            // 引擎才会为其生成 LocalTransform 等核心矩阵组件。
            var entity = GetEntity(TransformUsageFlags.Dynamic);

            // 【源码核心】：显式声明外部资产的烘焙依赖！
            // 如果修改了 WeaponSettingsSO，引擎会侦测到依赖并自动触发重新烘焙
            DependsOn(authoring.WeaponSettings);

            // 【隐式依赖注意】：
            // 当直接读取 authoring.SpawnPoint.localPosition 时，如果未使用 GetComponent 
            // 等内置方法拉取该组件，引擎不一定能侦测到变化，所以建议显式 DependsOn 保证正确增量烘焙。
            DependsOn(authoring.SpawnPoint);

            // 将拖入的 GameObject Prefab 转化为 Entity Prefab
            Entity prefabEntity = GetEntity(authoring.ProjectilePrefab, TransformUsageFlags.Dynamic);

            // 业务逻辑：混合本地和全局配置，提取出最终的纯数值
            float finalFireRate = authoring.FireRate;
            if (authoring.WeaponSettings != null)
            {
                finalFireRate *= authoring.WeaponSettings.FireRateMultiplier;
            }

            float3 offset = math.float3(0, 0, 0);
            if (authoring.SpawnPoint != null)
            {
                offset = authoring.SpawnPoint.localPosition;
            }

            // 将组装好的纯粹数据挂载给当前实体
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

## 2. ECS 核心数据容器体系 (IComponentData, IBufferElementData 等)

### 核心概念

ECS 的核心在于“Data-Oriented Design”。在面向对象编程中，数据是散落在各个类的实例（堆内存）中的；而在 ECS 中，数据必须被严格定义为纯值类型（Struct），并紧密排列在连续的内存块（Chunk）中，以此实现 CPU 缓存的极致命中率。

为了适应不同特征的数据，Unity ECS（基于 `IComponentData.cs` 等源码） 提供了多种主流的数据容器接口：

1. **`IComponentData`**：最基础的非托管组件。只能包含 Blittable 类型（不能包含任何类引用、托管数组、`string` 等）。它的数据是独占的，每个 Entity 的该组件都占据独立内存。
2. **`IBufferElementData` (DynamicBuffer)**：动态缓冲区组件。因为 `IComponentData` 无法保存变长数组，ECS 专门设计了此接口来提供类似 `List<T>` 的非托管数组功能。你可以通过加上 `[InternalBufferCapacity(N)]` 特性指定 Chunk 内部预留的元素个数。当元素数量超出 N 时，引擎会自动将其转移到 Chunk 外部的非托管堆内存中。
3. **`ISharedComponentData`**：共享组件。多个 Entity 如果拥有完全相同的共享组件数据，它们会被自动归类到同一个 Chunk 中。这非常适合用于对大量实体进行分组，但如果频繁修改其数值，会导致极为严重的 Chunk 结构转移（Structural Change）开销。
4. **`ICleanupComponentData`**（及其变种 `ICleanupSharedComponentData`、`ICleanupBufferElementData`）：清理组件。这是 ECS 架构中极其特殊的“生死契约”组件。当一个实体被销毁（DestroyEntity）时，如果它身上挂载了任何 Cleanup 组件，该实体不会被立刻彻底抹除，而是仅仅移除所有非 Cleanup 组件，保留该实体和 Cleanup 组件供系统进行“后事处理”。
5. **`IEnableableComponent`**：可开关组件。通过这个空接口，可以允许一个实体在不发生“结构转移（Structural Change）”的前提下，低成本地禁用或启用某个特定的组件逻辑。
6. **`BlobAsset` (BlobAssetReference)**：二进制大型对象。它是 ECS 中用于存储不可变（Immutable）复杂数据结构（如巨大的配置表、寻路网格、动画曲线、甚至是字符串和数组）的终极武器。

### 常规用法与源码剖析

**`IComponentData` 的限制与解法**：
由于 `IComponentData` 必须是 Blittable 的，这意味着你不能在里面写 `public float[] values;` 或 `public string name;`。

- 如果你需要数组，可以使用 `IBufferElementData`（DynamicBuffer）。
- 如果你需要字符串，可以使用官方提供的 `FixedString32Bytes`、`FixedString64Bytes` 等定长结构体。

**`IBufferElementData` / `DynamicBuffer<T>` 的运行时视图（`Unity.Entities/Iterators/DynamicBuffer.cs`）**：

- 运行时通过 `SystemAPI.GetBuffer<T>(Entity)` 或 Query 中的 `DynamicBuffer<T>` 拿到的是对 `BufferHeader` 的包装；`Length` 表示当前元素个数，`Capacity` 为可容纳上限。源码注释写明：当 `Capacity` 增长到超过 `[InternalBufferCapacity(N)]` 所决定的内部容量时，会通过 `BufferHeader.SetCapacity` 在 Chunk 外部的非托管堆上分配；容量缩回内部容量及以下时，外部内存可被释放。这与 §1 Baker 里 `AddBuffer<T>()` 写入的是同一套缓冲语义。
- 与 Transform 层级的配合：子实体上的 `Parent` 与父实体上的 `DynamicBuffer<Child>` 由 `Unity.Transforms` 维护空间树；用 `SystemAPI.GetBuffer<Child>(parentEntity)` 可遍历子实体引用。注意与 §1 的辨析一致：`Child` 缓冲只服务空间矩阵层级，不是 `LinkedEntityGroup` 那套实例化/销毁/整组启停的生命周期协议。

**`IEnableableComponent` 与启用掩码**：

- 禁用可启用组件是在 Chunk 元数据中翻转启用位，避免为“关技能/关碰撞”去 `RemoveComponent` 引发整块原型迁移。默认 `EntityQuery` 会忽略已禁用的可启用组件；若要在同一 Query 里连禁用态实体一并处理，需使用 `EntityQueryOptions.IgnoreComponentEnabledState`（在 `SystemAPI.Query` 上即 `.WithOptions(...)`）。
- 在 `IJobChunk` 中若 Query 仍可能命中“脏 Chunk”，会收到 `useEnabledMask` / `chunkEnabledMask`，需按位过滤或借助 `ChunkEntityEnumerator`。

**`BlobAsset` 构建与生命周期**：
`BlobAsset` 的核心优势在于**零反序列化开销**。传统的 JSON/ScriptableObject 加载时需要实例化对象，而 `BlobAsset` 的内部机制使其被加载进内存的瞬间就可以被 C# 乃至 Burst 编译器直接使用。

> **应用场景实战：**
>
> - `IComponentData`：适用于每个实体都不同、且每帧都在高频变化的数据。比如在万人同屏割草游戏中，几十万个怪物的 `LocalTransform`（坐标位置）、`Health`（当前血量）、`Velocity`（速度向量）。
> - `IBufferElementData`：适用于实体需要挂载可变长度集合的情况。比如怪物的当前 Buff 列表、寻路路径点（Path Waypoints）或多边形碰撞体的顶点数据。通过配置合理的 `[InternalBufferCapacity]`，只要数据没逃逸到 Chunk 外部，其缓存命中率和遍历速度能无限逼近普通的 `IComponentData`。
> - `ISharedComponentData`：适用于需要批量处理的分类标签。比如给同一阵营的士兵挂上 `new FactionShared { team = 1 }`。由于相同共享组件的实体会在内存上集中排列于同一个 Chunk 中，渲染系统在处理时，只需要拿到阵营1的 Chunk，就能通过极少量的底层渲染批次（DrawMeshInstanced）将成千上万个同色士兵极速画出。**切忌将其用于每个士兵都不同的独有数据**，否则会导致产生上万个细碎的 Chunk，引发极为严重的内存碎片化和遍历性能暴跌。
> - `ICleanupComponentData`：适用于需要释放非托管资源或播放“死亡特效”的系统。比如，实体身上挂有原生的联网套接字句柄或需要回收的对象池引用（这些是托管资源，不能自动释放）。当业务逻辑销毁此 Entity 时，普通组件被删光，但 Cleanup 组件保留，让该 Entity 成为一个“幽灵”。你需要写一个专门的“收尸系统（Cleanup System）”，去 Query 所有带有此 Cleanup 组件、但没有业务组件（如 `.WithNone<Health>()`）的实体。该系统执行释放逻辑或播放粒子爆炸后，再由它手动将该 Cleanup 组件 `.RemoveComponent` 掉，实体才会彻底从内存中消失。
> - `BlobAsset`：适用于全服共享、只读不可变的静态配置表或地图数据。比如一本拥有上万条武器属性字典、技能路线树的大型配置文件。如果在传统面向对象方案下，反序列化上万个节点会引发长达几秒的卡顿并占用大量托管堆内存。而在 ECS 中，你只需要构建一次 BlobAsset，然后让十万个怪物 Entity 的 `IComponentData` 里仅仅拿着同一个 8 字节大小的 `BlobAssetReference`。无论实体数量多庞大，内存中永远只有一份数据，且能在 Burst 并行线程中被绝对安全地无锁访问。

构建 `BlobAsset` 通常在 Baker 阶段使用 `BlobBuilder` 完成：

```csharp
using Unity.Entities;
using Unity.Collections;

// 定义 Blob 内部数据结构
public struct WeaponStatsBlob
{
    // 不能使用普通数组，必须使用 BlobArray
    public BlobArray<float> DamageTiers;
    public float BaseRange;
}

// 在 Entity 身上挂载的是它的引用
public struct WeaponData : IComponentData
{
    public BlobAssetReference<WeaponStatsBlob> StatsRef;
}

public class WeaponBaker : Baker<WeaponAuthoring>
{
    public override void Bake(WeaponAuthoring authoring)
    {
        // 1. 初始化 BlobBuilder
        using var builder = new BlobBuilder(Allocator.Temp);
        
        // 2. 构建根节点
        ref WeaponStatsBlob root = ref builder.ConstructRoot<WeaponStatsBlob>();
        root.BaseRange = authoring.Range;

        // 3. 构建 Blob 内的数组，并为其分配内存空间
        BlobBuilderArray<float> damageArray = builder.Allocate(ref root.DamageTiers, authoring.Damages.Length);
        for (int i = 0; i < authoring.Damages.Length; i++)
        {
            damageArray[i] = authoring.Damages[i];
        }

        // 4. 创建出最终的 BlobAssetReference
        var blobRef = builder.CreateBlobAssetReference<WeaponStatsBlob>(Allocator.Persistent);
        
        // 【源码规范】：必须将其纳入 Baker 的生命周期管理（储存在 BlobAssetStore 中）
        AddBlobAsset(ref blobRef, out var hash); 

        // 5. 将引用挂载给 Entity
        AddComponent(GetEntity(TransformUsageFlags.None), new WeaponData
        {
            StatsRef = blobRef
        });
    }
}
```

> **架构师视角 (底层考量)**：为什么 BlobAsset 里要用 `BlobArray` 而不是普通指针？
> 在底层实现中（如 `Unity.Entities/Blobs.cs`），`BlobArray<T>` 内部并不保存内存绝对地址，而是保存了一个 `int` 类型的**相对偏移量（Relative Offset）**。因为 BlobAsset 在运行时是直接从硬盘整体 Mapped（映射）到内存的一块连续空间，由于内存基址每次加载都不同，绝对指针会直接失效。相对偏移使得这块二进制数据在内存中可以随意整体搬迁，而内部的数组和字符串引用依然可以通过 `当前基址指针 + 相对偏移量` 高效且安全地访问，实现了真正意义上无需任何反序列化操作的零成本加载！

### IAspect、EnabledRef 与 Managed 组件

- `IEnableableComponent` 与 `RemoveComponent` 相比，关组件用启用位是 O(1) 且不搬 Chunk。在系统侧除 `SystemAPI.SetComponentEnabled<T>` 外，可在 Query 中直接使用 `EnabledRefRW<T>`，在循环里写 `ValueRW = false` 做批量关闭。需要遍历已禁用的实体时，使用 `EntityQueryOptions.IgnoreComponentEnabledState`。
- `IAspect`（`Unity.Entities/AspectTypes.cs`）：在 `readonly partial struct ... : IAspect` 中用多个 `RefRW<T>` / `RefRO<T>` 字段组合查询形状；源码生成器据此生成查询与访问代码。字段可标 `[Optional]`（`OptionalAttribute`）：组件不存在时对应 `RefRW<T>.IsValid` 为 false，避免为可选数据拆成多个 Query。字段可标 `[Unity.Collections.ReadOnly]`，使 Aspect 参与构成的 Query 对该组件为只读，此时应只用 `ValueRO`（若误用 `ValueRW` 会破坏安全检查）。

> **架构师视角**：Query 参数一多，业务代码难读；Aspect 把多组件打包成一层 API，底层仍是 Chunk 上的 `RefRW`/`RefRO`，属于 DOD 上的语法糖而非第二条存储路径。

- Managed 组件：实现 `IComponentData` 的 `class`，用于存放 `GameObject` 等托管引用；Chunk 侧以句柄形式关联托管对象。凡路径触及 `SystemAPI.ManagedAPI` 或托管组件访问的 `OnUpdate`，不能 对整段逻辑使用 `[BurstCompile]`（与上文 SystemBase 桥梁角色一致）。

**应用场景实战**：Aspect 封装 `Damageable` 一类多组件读写；Managed 仅保留在 Hybrid 网关（相机、UGUI、Animator 同步），核心模拟仍用 struct + Burst。

---

## 3. ISystem、SystemBase 与 SystemAPI：逻辑引擎

### 核心概念

系统（`System`）是业务逻辑的唯一载体。在最新的 ECS 规范中，我们拥有两种截然不同的系统形态：

1. **无托管系统（Unmanaged System）**：即 `ISystem` 接口。由于它是一个纯结构体（struct），它完全不涉及托管堆的分配，可以通过 Burst 编译器编译成极高效率的底层汇编机器码，是官方目前最推荐的绝对主力。
2. **托管系统（Managed System）**：即 `SystemBase` 抽象类。它是一个存在于 GC 托管堆上的普通 C# 类（class），虽然自身有一些调用开销，但它是连接纯数据 ECS 世界与传统面向对象（如 `GameObject`、`Camera` 等）的关键“托管避风港”。

### 常规用法与应用场景选型

**ISystem 的标准写法：**

1. 声明 `partial struct` 并继承 `ISystem`。
2. 为结构体和所有的生命周期方法（`OnCreate`, `OnUpdate`）打上 `[BurstCompile]` 标签以开启极限优化。
3. 在 `OnCreate` 中使用 `state.RequireForUpdate<T>()` 防止系统空转（即场景中不存在特定组件时不执行 Update）。
4. 所有的生命周期方法强制要求传入 `ref SystemState state`。在 `OnUpdate` 中，通过 `SystemAPI.Time.DeltaTime` 获取帧时间，并通过 `SystemAPI.Query<RefRW<T>, RefRO<U>>()` 在主线程安全地遍历和修改实体数据。

**SystemBase 的标准写法：**

1. 声明 `partial class` 并继承 `SystemBase`。
2. 重写 `protected override void OnCreate()` 和 `protected override void OnUpdate()`（不需要传入 `state` 参数，因为内部已有属性封装）。
3. 在 `SystemBase` 中不能给整个类打 `[BurstCompile]` 标签。
4. 过去在 `SystemBase` 中常使用 `Entities.ForEach` 语法，但现已强烈推荐统一使用 `SystemAPI`。

> **应用场景实战：**
> 在实际项目架构中，请明确两者的适用边界：
>
> - **`ISystem`（绝对主力）**：占据你项目中 95% 以上的核心计算（如移动、寻路、伤害判定、物理计算）。只要不需要和 `GameObject` 交互，追求零 GC 和极致多核 Burst 性能，无脑选它。
> - **`SystemBase`（托管桥梁）**：仅在以下情况作为特例使用：
>   1. 需要与 Unity 原生模块（`Camera.main`、UGUI、`AudioSource`、`Animator` 等）进行深度的每帧状态同步时。
>   2. 系统内部需要维护无法转为 Native 容器的复杂 C# 引用类型数据结构（如原生的 `Dictionary<string, string>` 或第三方托管 SDK 实例）时。

### SystemAPI：全能的魔法工具箱

在 Entities 1.0 中引入的 `SystemAPI` 是最核心的工具类。由于 `ISystem` 是静态、无状态的结构体，它无法像 `SystemBase` 那样拥有各种方便的内置属性。`SystemAPI` 填补了这一空白。通过阅读 `Unity.Entities/SystemAPI.cs` 源码可以发现，其内部所有方法几乎都会 `throw InternalCompilerInterface.ThrowCodeGenException()`。这是因为 **SystemAPI 并不是在运行时执行的普通代码**！Unity 的 Roslyn Source Generator 会在编译期拦截这些调用，并将其直接展开为底层最高效的指针与 Chunk 遍历代码。

以下是 `SystemAPI` 中最常用的 API 矩阵：

**1. 实体遍历 (Iteration)**

- `SystemAPI.Query<RefRW<T1>, RefRO<T2>>()`: 替代了旧版的 `Entities.ForEach`。这是主线程遍历实体的最标准写法，支持通过 `.WithAll<T>()`、`.WithNone<T>()` 和 `.WithEntityAccess()` 进行链式过滤。如果想忽略 Enableable 的掩码拦截，可附加 `.WithOptions(EntityQueryOptions.IgnoreComponentEnabledState)`。如果在 Query 中直接提取 `EnabledRefRW<T>`，还可以在循环内部把 `ValueRW` 置为 `false` 瞬间批量封杀状态。如果想忽略 Enableable 的掩码拦截，可附加 `.WithOptions(EntityQueryOptions.IgnoreComponentEnabledState)`。如果在 Query 中直接提取 `EnabledRefRW<T>`，还可以在循环内部把 `ValueRW` 置为 `false` 瞬间批量封杀状态。

**2. 单例数据访问 (Singletons)**
在 ECS 中，如果一个组件在整个场景中只有一个实体拥有（例如全局配置、当前回合时间、关卡状态等），我们称之为单例（Singleton）。

- `SystemAPI.GetSingleton<T>()` / `SystemAPI.GetSingletonRW<T>()`: 极速获取单例数据的值（只读/读写）。
- `SystemAPI.GetSingletonEntity<T>()`: 获取挂载了该单例组件的唯一 Entity 句柄。
- `SystemAPI.TryGetSingleton<T>()` / `SystemAPI.HasSingleton<T>()`: 安全地尝试获取单例或检查单例是否存在，防止因实体尚未加载完成而引发空引用报错。

**3. 直接组件访问 (Direct Component Access)**
当你在遍历 A 实体时，需要通过 A 身上的 TargetEntity 引用去随机访问 B 实体的数据时：

- `SystemAPI.GetComponent<T>(Entity)` / `SystemAPI.SetComponent<T>(Entity, T)`: 通过目标实体句柄直接读取或覆写组件数据。
- `SystemAPI.GetComponentRO<T>(Entity)` / `SystemAPI.GetComponentRW<T>(Entity)`: 获取组件的只读/读写引用（RefRO/RefRW），避免结构体发生值拷贝，效率更高。
- `SystemAPI.HasComponent<T>(Entity)`: 检查某实体是否拥有某组件。
- `SystemAPI.GetBuffer<T>(Entity)`: 获取某实体的 `DynamicBuffer` 数组结构。
- `SystemAPI.IsComponentEnabled<T>(Entity)` / `SystemAPI.SetComponentEnabled<T>(Entity, bool)`: 无性能开销地切换 `IEnableableComponent` 的启用状态。

**4. 批量查询与多线程上下文 (Lookup & Handles)**
当在主线程简单偶尔访问一个实体的组件时，可以直接使用 `SystemAPI.GetComponent<T>`。但如果需要在复杂的嵌套循环，或者在多线程 Job 中进行极高频的跨实体随机访问，必须在外部预先提取查找表（Lookup）以消除额外的调用开销：

- `SystemAPI.GetComponentLookup<T>(bool isReadOnly)`: 提取一个类似 Dictionary 的 O(1) 组件查找表，可以在多线程 Job 中安全使用。极其重要：传入 `isReadOnly = true` 能有效避免底层的读写锁冲突！
- `SystemAPI.GetBufferLookup<T>(bool isReadOnly)`: 提取动态缓冲区的查找表。
- `SystemAPI.GetComponentTypeHandle<T>(bool isReadOnly)`: 获取特定组件在内存结构中的类型句柄（Handle），这是在使用最高阶的 `IJobChunk` 进行原生内存块迭代时必不可少的钥匙。

**5. 逻辑切面 (Aspect)**

- `SystemAPI.GetAspect<T>(Entity)`: 提取实体的特定“切面”。Aspect 是一种将多个底层组件组合封装，向外提供类似面向对象的属性和方法的包装器，能极大提升业务代码的可读性。

**6. 托管数据访问 (Managed API)**

- `SystemAPI.ManagedAPI.GetComponent<T>(Entity)`: 这是一个极其特殊的通道！它允许你在 `SystemBase` 中，直接获取实体身上挂载的原生 `MonoBehaviour` 或 `UnityEngine.Transform` 实例（前提是在 Baker 中通过 `AddComponentObject` 将该类存入了实体）。

**7. 实用工具**

- `SystemAPI.Time`: 直接获取 `TimeData`（会被源码生成器翻译为拉取时间单例实体），包含 `DeltaTime` 和 `ElapsedTime`。
- `SystemAPI.QueryBuilder()`: 编程式地构建极其严苛复杂的 `EntityQuery` 规则（支持多个 `Any`、`All`、`None` 条件混合交织）。

### 结构性变更与 EntityCommandBuffer（ECB）

在遍历中、尤其是在并行 Job 中不能直接调用 `EntityManager.Instantiate`、`DestroyEntity`、增删组件等 **结构性变更（Structural Change）** 操作：Chunk 内实体会搬迁或失效，其它线程上的指针与迭代状态会立刻不安全。正确做法是把这些操作推迟到安全的同步点，由 `EntityCommandBuffer` 先记录命令，再在单线程 `Playback` 时统一执行。

> **架构师视角（Structural Change）**：实体不是堆对象，而是活在 Chunk 里的槽位；原型变化时底层可能搬迁内存并重排索引。若另一线程正按旧指针遍历同一 Chunk，就会越界或未定义行为。ECB 只追加命令；`Playback` 发生在 §4 里 `EntityCommandBufferSystem` 排定的时刻，与 Job 完成顺序共同构成引擎认可的同步点。

**常规用法（与 `EntityCommandBuffer.cs` 一致的设计）**：

- 挂接到 ECB 系统（推荐）：通过 `SystemAPI.GetSingleton<BeginSimulationEntityCommandBufferSystem.Singleton>()` 或 `EndSimulationEntityCommandBufferSystem.Singleton` 等取得单例，再 `CreateCommandBuffer(state.WorldUnmanaged)`。回放与缓冲池生命周期由对应 `EntityCommandBufferSystem` 在 §4 所示的组内顺序自动处理，无需手写 `Playback`/`Dispose`。
- 本段逻辑内立即生效：`new EntityCommandBuffer(allocator)` 记录命令后，在同一段主线程逻辑末尾调用 `ecb.Playback(state.EntityManager)`；若使用 `Allocator.Temp`，须遵守其寿命规则（与零章示例一致）。
- 并行写入：普通 ECB 非线程安全；并行 Job 中应使用 `ecb.AsParallelWriter()` 得到 `EntityCommandBuffer.ParallelWriter`。其 API 要求每条命令带 `int sortKey`（实践中常用 `[ChunkIndexInQuery] int chunkIndex`），以便回放前按 key 排序，保证多线程乱序记录下的 确定性（与 `IJobEntity.cs` 中对 `ChunkIndexInQuery` 与 ECB 的说明一致）。

**源码侧要点**：ECB 内部用 `EntityCommandBufferChain` 等结构按块链接命令，而非单一托管 `List`；并可通过 `ShouldPlayback` 在无法掌控回放点的场景下放弃回放（见 `EntityCommandBuffer` 类型上的属性注释）。

> **架构师视角**：ECB = 延迟结构性变更的流水账；回放发生在 §4 里各阶段 `Begin*ECB` / `End*ECB` 排定的时刻，从而与 Simulation / Initialization 的时序可控地咬合。
>
> **应用场景实战**：生成子弹/销毁敌人、在帧末统一加 `InvincibleTag` 等；选 `EndSimulation` 还是 `BeginSimulation` 的 ECB，取决于你希望结构性变更在 §4 中该大组内早于还是晚于其它系统生效。

### 源码进阶

**BurstCompile 的极限加速**：
底层使用了 LLVM 编译器进行深度的 AOT（提前编译）优化。Burst 不仅干掉了 C# 虚拟机，更强大的是它的**自动向量化（Auto-Vectorization）**能力。它能识别你使用 `SystemAPI.Query` 生成的底层 Chunk 循环，并利用 CPU 的 SIMD（单指令多数据流）指令集。在循环 100 个同类组件时，CPU 可以用一个时钟周期同时计算 4 或 8 个组件的数学运算。

**SystemBase 的隐式依赖树管理（Dependency Graph）**：
在 `ISystem` 中，如果你调度了一个多线程的 Job，你必须手动提取并传递系统的依赖链（详见后续 Jobs 章节的 `state.Dependency = job.Schedule(query, state.Dependency)`），这是一种硬核且极易出错的操作。
而 `SystemBase` 底层提供了一种“保姆级”的隐式依赖管理。其内部有一个隐藏的 `this.Dependency` 属性。当你在 `SystemBase` 中使用高级 API 调度 Job 时，引擎会自动扫描该 Job 中用到的组件读写权限，自动合并之前的依赖关系，并隐式赋给新的 Job，完全不需要开发者手动接管依赖链。虽然方便，但这种隐式追踪是有轻微运行时 CPU 调度开销的。

**系统执行时序控制**：
在默认情况下，系统会在 `SimulationSystemGroup` 中每帧按随机（或者依赖关系）顺序被调用。但你可以显式干预：

- `[UpdateInGroup(typeof(FixedStepSimulationSystemGroup))]`：将系统划入固定步长（类似 `FixedUpdate`）的逻辑组中。
- `[UpdateAfter(typeof(SystemA))]` 与 `[UpdateBefore(typeof(SystemB))]`：精确控制系统的串联顺序。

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
                    
                    // 【SystemAPI.SetComponent 运用】：通过实体直接修改对方的组件状态
                    // 注意：这里需要考虑线程安全和结构性改变，但在主线程 foreach 中可以直接用
                    SystemAPI.SetComponentEnabled<FrozenTag>(allEntities[i], true);
                }
            }
        }
        
        // 使用 Allocator.Temp 的数组，会在这个函数 return 的瞬间被引擎自动清理，十分安全。
    }
}

// 相关组件定义
public struct Velocity : IComponentData { public float3 Value; }

// 这个被称为“标签组件（Tag Component）”，内部为空，仅仅作为标记来开关逻辑查询，开销为 0
public struct FrozenTag : IComponentData, IEnableableComponent { }

// ==============================================================
// 【SystemBase 示例】：作为托管桥梁与原生 GameObject 交互
// ==============================================================
// 注意：SystemBase 内部不能带有全局 [BurstCompile]，以允许我们在主线程访问托管对象
public partial class CameraFollowSystem : SystemBase
{
    private UnityEngine.Camera mainCamera;

    protected override void OnStartRunning()
    {
        // 在系统启动时获取托管堆上的 Camera 引用
        // 这种操作在 ISystem 中是极其困难且违背设计原则的，但在 SystemBase 中非常自然
        mainCamera = UnityEngine.Camera.main;
    }

    protected override void OnUpdate()
    {
        if (mainCamera == null) return;

        // 假设我们有一个单例实体标记了玩家
        if (SystemAPI.TryGetSingleton<PlayerTag>(out var playerTag))
        {
            // SystemAPI：极速获取单例 Entity 并读取其坐标
            var playerEntity = SystemAPI.GetSingletonEntity<PlayerTag>();
            var playerTransform = SystemAPI.GetComponent<Unity.Transforms.LocalTransform>(playerEntity);

            // 在主线程直接操作传统面向对象实例
            var targetPos = playerTransform.Position;
            mainCamera.transform.position = new UnityEngine.Vector3(targetPos.x, targetPos.y + 10f, targetPos.z - 10f);
            mainCamera.transform.LookAt(targetPos);
        }
    }
}

// 示例玩家标签
public struct PlayerTag : IComponentData { }

[InternalBufferCapacity(8)]
public struct WaypointBufferElement : IBufferElementData
{
    public Unity.Mathematics.float3 Position;
}

// 业务自定义；此处仅示意 ECB 并行写入用法
public struct Spawner : IComponentData
{
    public Entity Prefab;
    public float NextSpawnTime;
    public Unity.Mathematics.float3 SpawnPosition;
}

[BurstCompile]
public partial struct SafeSpawnerSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var ecbSingleton = SystemAPI.GetSingleton<EndSimulationEntityCommandBufferSystem.Singleton>();
        var ecb = ecbSingleton.CreateCommandBuffer(state.WorldUnmanaged);
        var parallelEcb = ecb.AsParallelWriter();

        // ECB + 并行生成
        new SpawnJob
        {
            ECB = parallelEcb,
            CurrentTime = (float)SystemAPI.Time.ElapsedTime
        }.ScheduleParallel();
    }
}

[BurstCompile]
partial struct SpawnJob : IJobEntity
{
    public EntityCommandBuffer.ParallelWriter ECB;
    public float CurrentTime;

    void Execute(in Spawner spawner, [ChunkIndexInQuery] int chunkIndex)
    {
        if (CurrentTime > spawner.NextSpawnTime)
        {
            Entity newEntity = ECB.Instantiate(chunkIndex, spawner.Prefab);
            ECB.SetComponent(chunkIndex, newEntity, Unity.Transforms.LocalTransform.FromPosition(spawner.SpawnPosition));
        }
    }
}

```

---

## 4. SystemGroup 时序链与生命周期剖析

### 核心概念

在 ECS 中，所有的系统（System）并非散乱执行，而是被严格组织在各种**系统组（ComponentSystemGroup）**的树状层级中。

按照 `World.cs` 相关部分源码中的类定义、`[UpdateInGroup]`、`OrderFirst / OrderLast` 以及 `[UpdateBefore] / [UpdateAfter]` 等特性，我们可以还原出最严谨的 ECS SystemGroup 时序链，并将其与传统 `MonoBehaviour` 的生命周期做精确对比。

### 基于源码的每帧时序与包含关系

源码中定义了 3 个平级的顶级 Group，并且在 `SimulationSystemGroup` 中拆分出了多种子组（如 `FixedStep` 和 `VariableRate`）。其精确的执行时序和层级嵌套关系如下：

```text
每帧主循环 (PlayerLoop / World.Update)
 │
 ├─ 1. InitializationSystemGroup (源码: "The earliest of the default system groups")
 │      ├─ BeginInitializationEntityCommandBufferSystem  [OrderFirst = true]
 │      ├─ ... (属于 Initialization 的常规系统)
 │      └─ EndInitializationEntityCommandBufferSystem    [OrderLast = true]
 │
 ├─ 2. SimulationSystemGroup (源码: "update the simulated world for a new frame")
 │      ├─ BeginSimulationEntityCommandBufferSystem      [OrderFirst = true]
 │      │
 │      ├─ FixedStepSimulationSystemGroup              [OrderFirst = true, UpdateAfter(BeginSimulationECB)]
 │      │    ├─ BeginFixedStepSimulationEntityCommandBufferSystem [OrderFirst = true]
 │      │    ├─ ... (按固定时间步“catch up”追赶时间执行多次)
 │      │    └─ EndFixedStepSimulationEntityCommandBufferSystem   [OrderLast = true]
 │      │
 │      ├─ VariableRateSimulationSystemGroup           [OrderFirst = true, UpdateAfter(BeginSimulationECB)]
 │      │    ├─ BeginVariableRateSimulationEntityCommandBufferSystem [OrderFirst = true]
 │      │    ├─ ... (~15fps / 66ms 变量更新率执行)
 │      │    └─ EndVariableRateSimulationEntityCommandBufferSystem   [OrderLast = true]
 │      │
 │      ├─ ... (属于 Simulation 的常规系统，按依赖和默认顺序执行)
 │      │
 │      ├─ LateSimulationSystemGroup                   [OrderLast = true, UpdateBefore(EndSimulationECB)]
 │      │    └─ ... (收尾系统，紧贴在 Simulation 的最后)
 │      │
 │      └─ EndSimulationEntityCommandBufferSystem        [OrderLast = true]
 │
 └─ 3. PresentationSystemGroup (源码: "systems related to rendering the simulated world")
        ├─ BeginPresentationEntityCommandBufferSystem    [OrderFirst = true]
        └─ ... (属于 Presentation 的常规系统)
```

### 源码进阶（为什么是这个结构）

- **FixedStep 和 VariableRate 是 Simulation 的子组**：
源码中：`[UpdateInGroup(typeof(SimulationSystemGroup), OrderFirst = true)]` + `[UpdateAfter(typeof(BeginSimulationEntityCommandBufferSystem))]`。
这明确说明了它们都包在 `SimulationSystemGroup` 里，并且被强行排在 Simulation 组的最前面（只排在 `BeginSimulationECB` 之后）。
- **LateSimulation 也是 Simulation 的子组**：
源码中：`[UpdateInGroup(typeof(SimulationSystemGroup), OrderLast = true)]` + `[UpdateBefore(typeof(EndSimulationEntityCommandBufferSystem))]`。
它包在 Simulation 组的末尾，但保证在 `EndSimulationECB` 执行（并回放命令）之前运行。
- **每个大组都有一头一尾的 ECB 系统（Presentation 只有头）**：
`OrderFirst = true` 保证该 ECB 系统在同 Group 内最先运行；`OrderLast = true` 保证最后运行。

**与 §3「结构性变更与 ECB」的衔接**：在并行 Job 或任意线程上应 `CreateCommandBuffer` 只记录命令，由本节前述 `Begin*EntityCommandBufferSystem` / `End*EntityCommandBufferSystem` 在组内排定时刻做 `Playback`。选用 `BeginSimulation` 还是 `EndSimulation`（以及 Initialization / FixedStep 等变体）的单例 ECB，决定了结构性变更在本组其它系统之前还是之后落地，从而避免与物理、动画等读写顺序打架。

### 与传统 MonoBehaviour 生命周期的对比

在传统 Unity 中，每帧的 PlayerLoop 被切分为 `FixedUpdate`、`Update`、`LateUpdate` 等。ECS 的设计灵感来源于此，但控制流的层级粒度存在明显的不一致性：

1. **InitializationSystemGroup**
  - Mono 对应点：`Update` 最开头的那一瞬间。
  - 一致性分析 (不一致)：`MonoBehaviour` 中没有专门针对“每帧最早初始化”的全体统一回调（`Awake`/`Start` 是单次调用）。ECS 的这个阶段是一个每帧必定执行的独立阶段，专门用来做帧准备、清除上帧状态等操作。
2. **FixedStepSimulationSystemGroup**
  - Mono 对应点：`FixedUpdate`
  - 一致性分析 (一致但层级不同)：两者的核心目的完全相同，都是根据 `Time.fixedDeltaTime`，在渲染帧率不稳定的情况下通过多次循环来“追赶（catch up）”时间。但在传统 Mono 中，`FixedUpdate` 和 `Update` 是平行的；但在 ECS 中，固定步更新被“降级”嵌套在了主 `SimulationSystemGroup` 的内部开头。
  - 源码底层机制 (Catch-up 追赶逻辑)：官方源码中它底层依赖于 `FixedRateCatchUpManager`。如果主线程出现卡顿导致积攒了较长的时间未执行，该 Group 会在一个物理帧内**连续派发和执行多次**其子系统，直到把欠下的时间步补齐。这保证了极强的确定性（Determinism）。
3. **SimulationSystemGroup (常规系统)**
  - Mono 对应点：`Update`
  - 一致性分析 (一致)：这是游戏主逻辑（移动、战斗、AI、伤害）的栖息地，执行频率跟随渲染帧（或覆盖逻辑），与 `Update` 高度一致。
4. **VariableRateSimulationSystemGroup**
  - Mono 对应点：无直接对应。
  - 一致性分析 (不一致)：传统 Mono 没有原生的“每 66ms 左右执行一次的协程型 Update”生命周期节点，通常需要手写计时器。ECS 原生提供了一个组来处理低频非关键逻辑。
  - 源码底层机制 (Throttling 限流逻辑)：官方源码中它底层默认挂载的是 `VariableRateManager`。与 `FixedStep` 的“疯狂追赶”完全相反，它不存在帧追赶逻辑。即便主线程卡顿积攒了大量时间，它在一帧内也绝对只执行 1 次。它的核心作用是降频/限流，把积攒的时间差一次性作为 `DeltaTime` 喂给系统，非常适合处理小地图雷达扫描、远景 AI 状态切换等不需要每帧紧凑刷新的边缘逻辑。
5. **LateSimulationSystemGroup**
  - Mono 对应点：`LateUpdate` 的逻辑收尾部分。
  - 一致性分析 (半一致)：用来处理“所有的主体 Simulation 都做完了，现在补点收尾逻辑”。不过 Mono 的 `LateUpdate` 是全局大阶段；而 ECS 的这里依然是 `SimulationSystemGroup` 的子节点。
6. **PresentationSystemGroup**
  - Mono 对应点：`LateUpdate` 中控制相机、同步 Transform 的部分，以及 `WaitForEndOfFrame` 之前。
  - 一致性分析 (一致)：从主逻辑（Simulation）里彻底独立出来的平级大阶段。只有等所有的 Simulation（包括回放）都死锁固化后才开始跑，单纯驱动画面刷新、动画传递和渲染同步。

> **架构师视角 (总结核心差异)**：
> 传统 `MonoBehaviour` 是完全平铺的一维时间线 (`FixedUpdate` -> `Update` -> `LateUpdate`)。 
> 而这套 ECS 源码展示的是**树状嵌套的时间线**：主逻辑大包 `SimulationSystemGroup` 在自己内部硬生生吞下了 `FixedStep` 和 `LateSimulation`，只让出 `Initialization` 和 `Presentation` 在两头护法。

---

## 5. Jobs 系统 (IJobEntity & IJobChunk)：高性能并行计算

### 核心概念

ECS 的数据虽然已经极其紧凑，但如果拥有几十万个实体，单靠主线程的 `SystemAPI.Query` 进行串行遍历依旧会达到物理瓶颈。我们需要使用 Job System 把任务拆散，分发给所有闲置的 CPU 核心进行并行计算（Parallel Computing）。

ECS 为我们准备了两种不同维度的 Job 写法：

1. **基于实体的语法糖 `IJobEntity`**
2. **基于底层内存块的硬核架构 `IJobChunk`**

### 常规用法

在 ECS 中，常规的 Job 编写分为两派，它们在使用习惯上有显著差异：

1. **`IJobEntity` 的常规用法（最简单且最推荐）**：

- 定义：声明一个 `partial struct` 继承自 `IJobEntity`，并打上 `[BurstCompile]` 标签。
- 参数声明：编写 `Execute` 方法，直接将你需要的组件作为参数传入（`ref` 代表读写，`in` 代表只读）。
- 派发：在系统的 `OnUpdate` 中实例化 Job，无需传递任何查询或依赖，直接调用 `job.Schedule()` 和 `job.ScheduleParallel()` 即可隐式派发到线程池。

2. **`IJobChunk` 的常规用法（面向底层内存块）**：

- 定义：声明一个 `struct` 继承自 `IJobChunk`，并打上 `[BurstCompile]` 标签。
- 获取句柄：必须在 System 的 `OnUpdate` 中，通过 `SystemAPI.GetComponentTypeHandle<T>()` 提前获取你需要访问组件的类型句柄，并赋值给 Job 结构体的字段。
- 固定参数：它的 `Execute` 方法参数是固定的（传入 `ArchetypeChunk` 等），无法直接传入组件参数。需要在方法内部通过之前传入的句柄从 Chunk 中抓取 `NativeArray` 进行批量遍历。
- 显式派发：调用 `Schedule` 和 `ScheduleParallel` 时，必须显式传入 `EntityQuery` 和当前的系统依赖 `state.Dependency`，并将返回值（新的 JobHandle）重新赋给 `state.Dependency` 以维系多线程执行链。

> **架构师视角 (多线程调度依赖图与锁的废弃)**：如何在不使用锁的前提下保证多线程安全？
> 在传统的 C# 多线程中，遇到读写冲突我们要用 `lock`，但这会使得并发退化为排队，性能暴跌。ECS 的做法是抛弃锁，建立一张极其严密的 **依赖图（Dependency Graph）**。
> 当一个系统要启动 Job 时，调度器（Job Scheduler）会扫描你传入的类型句柄。如果 Job A 和 Job B 都声明自己只是去读取 `[ReadOnly] LocalTransform`，调度器发现无写冲突，就会立即把它们同时推入不同的 CPU 线程；但如果接下来进入的 Job C 声明自己要读写（修改） `RefRW LocalTransform`，调度器就会在依赖图里加入一条“边”，强制挂起 Job C，让它老老实实等待 Job A 和 B 执行完毕后再开工。
> 这也是为什么我们一定要精确区分读和写！如果你本意只是去读取数据，但在参数里写成了 `ref` 或者忘了加 `[ReadOnly]`，调度器会粗暴地阻止后续的其他线程接入，引发“虚假死锁（False Dependency）”，导致性能暴跌。

### 源码进阶

通过审查 `Unity.Entities/IJobEntity.cs`，我们可以发现这两个接口背后的巨大差异和隐藏的魔法特性：

**深入 Schedule 与 ScheduleParallel 的 API 底层**：

- `IJobEntity` 的调度：基于源码生成器（Source Generator）。我们在源码中可以看到大量的扩展方法 `Schedule<T>(this T jobData)`。如果在 `ISystem` 内部直接调用它，编译器会自动为你隐式注入当前的 `SystemState.Dependency`，并根据你在 `Execute` 方法中声明的参数，自动反推构建出隐含的 `EntityQuery`。
- `IJobChunk` 的调度：这是面向底层内存块的接口，**完全不具备自动推导能力**。其 `Schedule` 扩展方法强制要求显式传入 `EntityQuery` 以及前置的 `JobHandle`。开发者必须手动捕获和传递系统的依赖链：`state.Dependency = job.ScheduleParallel(query, state.Dependency)`。

**内存分配器 (Allocator) 在 Jobs 中的生死规则**：

- `Allocator.Temp`：朝生夕死（仅存活在 `{}` 内），绝对不能传给后台异步 Job。
- `Allocator.TempJob`：专为传进 Job 设计，寿命稍长。Job 跑完后你必须（系统允许最多存活 4 帧）手动调用 `.Dispose()` 将其释放。
- `Allocator.Persistent`：与天同寿。伴随长周期的系统存活，必须在 `OnDestroy` 极其严谨地释放，否则会造成永久内存泄漏。

**Execute 函数的高级传参与过滤特性（Attributes）**：

1. **`IJobEntity` 的灵活传参与查询特性**：
  你可以直接在 `IJobEntity` 结构体声明上方打上过滤特性，如 `[WithAll(typeof(T))]`、`[WithNone(typeof(T))]`、`[WithAny(typeof(T))]`、`[WithDisabled(typeof(T))]` 或 `[WithOptions(EntityQueryOptions.IgnoreComponentEnabledState)]`，让编译器生成严苛的过滤条件。
   同时，`Execute` 方法支持传入特殊的参数级标签获取底层信息：
  - `[EntityIndexInQuery] int entityIndex`: 获取全局查询中 0 到 N-1 的唯一递增索引。极度适合用作多线程定点写入外部原生数组的下标。
  - `[ChunkIndexInQuery] int chunkIndex`: 获取当前实体所在的块索引。在向 `EntityCommandBuffer.ParallelWriter` (ECB) 发送乱序指令时，必须传入此参数作为 `sortKey`，以保证结果的确定性。
  - `[EntityIndexInChunk] int entityInChunkIndex`: 当前实体在 Chunk 内部的索引（0 ~ 127等）。
2. **`IJobChunk` 的硬核固定传参**：
  相比之下，`IJobChunk` 的工作线程直接抓取足足 16KB 的 `ArchetypeChunk`，其 `Execute` 签名被严格焊死：
   `void Execute(in ArchetypeChunk chunk, int unfilteredChunkIndex, bool useEnabledMask, in v128 chunkEnabledMask)`
   在 `Execute` 内部，你必须亲自通过 `chunk.GetNativeArray(ref handle)` 获取组件在内存中连在一起的首地址指针。这种遍历完全省去了对每个实体的解引用跳转开销，是真正的物理极限寻址。

> **架构师视角 (深层解惑：IJobChunk 的掩码之谜)**：
> 问题：既然 `EntityQuery` 能够过滤被 Disable（禁用）的组件，为什么 `IJobChunk.Execute` 的签名里还要强行要求传入 `useEnabledMask` 和 `chunkEnabledMask`？
>
> 解惑：原因在于 `EntityQuery` 的过滤精度最高只能到达“Chunk（块）”级别，无法把 Chunk 内部的个别 Entity 剔除掉。
>
> 1. 避免 Structural Change：`IEnableableComponent` 禁用组件只是在 Chunk 头部的元数据里将代表该实体的 Bit 从 1 翻转为 0，数据和实体依然在这个 Chunk 里。
> 2. 脏块的传递：当 `EntityQuery` 扫描到一个 Chunk 时，只要这个块里还有哪怕 1 个符合条件的 Enabled 实体，Query 就会判定该块合法，并将包含（比如 99 个 Disabled + 1 个 Enabled 混合的）“脏块”一整块打包传给 `IJobChunk.Execute`。因为 Chunk 是物理连续的，没法切碎。
> 3. 开发者必须亲自过滤：如果你在这个“脏块”里无脑写下 `for (int i=0; i<chunk.Count; i++)`，就会把那 99 个已经失效的实体全算进去。因此，引擎强制传给你 `useEnabledMask`（告诉你这个块里有没有混入内鬼）和 `v128 chunkEnabledMask`（128位宽的 SIMD 掩码）。一旦 `useEnabledMask` 为 `true`，你在遍历时就必须结合这个掩码进行位运算过滤，这也是为什么官方示例为了省事会写一句 `Assert.IsFalse(useEnabledMask)` 来断言保证安全。
> 4. IJobEntity 的隐藏魔法：`IJobEntity` 之所以不用写这堆掩码，是因为源码生成器在后台将其转译为 `IJobChunk` 时，自动帮你塞入了这坨用于判定掩码的 `if` 逻辑。

**应用场景实战：**

- `IJobEntity`：日常业务逻辑的首选（占比 90% 以上）。比如更新所有怪物的移动、应用全场中毒 Buff、重置所有冷却时间。由于其出色的代码可读性和免依赖管理的特性，能大幅降低多线程开发的心智负担。
- `IJobChunk`：当你要开发最底层、最极限性能的基础设施时使用。比如你需要亲自编写一个空间划分（Spatial Partitioning）网格系统，或者你需要将数万个组件的数据极速拷贝/传递到另一个外部图形 API 数组中时。因为 `IJobChunk` 可以让你直接拿到未经任何包装的连续指针数组（`NativeArray`），在结合 Burst 的高级 SIMD 操作时，能榨干 CPU 的最后一滴性能。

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

# **阶段总结**

ECS 是一门以内存布局和缓存命中率为主导的底层科学。理解了 Chunk 和 Structural Change 的代价，熟练掌握 Burst、Job 的调度策略和 ECB 的命令缓冲，并妥善隔离托管组件，你就能开发出同屏几十万实体依然保持 60 帧的高性能奇迹。