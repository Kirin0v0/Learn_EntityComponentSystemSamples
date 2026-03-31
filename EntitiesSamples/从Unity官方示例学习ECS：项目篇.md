# 从 Unity 官方示例学习 ECS：项目篇

> **导语**：这份文档是基于 [Unity 官方 ECS 示例仓库](https://github.com/Unity-Technologies/EntityComponentSystemSamples) 的学习笔记，是本人在学习官方代码（代码版本为 Unity6.0 前的提交最后一版）后，使用 Gemini 浓缩和发散的笔记，如果存在误导或问题请在评论区指正。本部分以官方的高级项目 `@Firefighters` 和 `@Tanks` 为蓝本，详细分析从 `SubScene -> Baking -> Component -> System` 的标准工业化管线，并着重拆解具有实战意义的**群体 AI 系统**与**混合动画系统 (Hybrid Animation)** 的设计思想。
>
> **在使用 ECS 时，请始终牢记一个铁律：我们操作的不再是堆内存中的对象（Object），而是紧密排列在连续内存块（Chunk）中的纯数据（Data）。**

---

## 核心工作流：从 GameObject 到纯数据的转变管线

不论你的游戏是做 MMORPG、沙盒生存还是 RTS，任何 ECS 业务都离不开这一套标准的管线流转。可以说，理解了这条管线，就理解了 ECS 的半壁江山。

### 第一步：SubScene —— 跨越两个世界的传送门

传统游戏中，所有实体都在 `Scene` 文件里。但在 ECS 架构下，为了追求加载与内存的极致性能，我们必须让运行时脱离传统的 GameObject，这就引入了 `SubScene` 机制。

#### 为什么需要 SubScene？
在开发期，策划和美术需要可视化的界面（Inspector、Scene View）来摆放树木、敌人、坦克，调整材质和碰撞体积。如果我们让他们直接去填 JSON 或二进制数据，无疑是反人类的。
`SubScene` 扮演了“中间件”的角色。在 Editor 阶段，它内部装载的全是 `GameObject`；但在打包或者点击 Play 时，后台会立刻启动一个异步流将里面所有的信息“脱水”。
更深层次来说，传统 Scene 序列化时包含了大量的 MonoBehaviour 引用和冗余信息，反序列化极为缓慢。而 SubScene 转换后生成的是紧凑的实体内存块（Entity Chunks），这使得在运行时，引擎可以直接通过内存映射（Memory Mapped Files）极速将庞大的场景数据加载进内存，跳过了昂贵的实例化过程。

#### 架构实践：
- **场景切分策略**：绝对不要把整个游戏世界塞进一个 SubScene。对于开放大世界，应当按照区块（Chunk/Region）建立多个 SubScene，然后开启 `Auto Load` 甚至利用专门的流式加载系统动态装载 `.entities` 二进制块。这也是实现无缝大世界无缝衔接的基础。
- **混合摆放法则**：在 `@Tanks` 中，用于显示摄像机的 GameObject 和 UI 是不进入 SubScene 的，而是留在主 Scene 中；而所有的地形网格、坦克生成点全部放进 SubScene 进行脱水。区分哪些物体属于逻辑层（应进入 SubScene 被烘焙）哪些属于表现层（可保留在主 Scene 直接运行）是架构师的第一课。

---

### 第二步：Baking (烘焙) —— 数据的无情提纯器

将 GameObject 扔进 SubScene 并不意味着它就能被 ECS 使用。系统必须知道该提取 GameObject 的哪些数据，这个提取过程就是 Baking。

#### 为什么需要 Baking？
面向对象（OOP）的数据布局是极其散乱的（散布在堆内存中）。一个典型的 `MonoBehaviour` 上可能挂着很多无关紧要的参数，甚至包含复杂的方法指针。Baking 是一个不可逆的单向过程，它无情地提取出游戏运行所需的极限纯数据，丢弃所有的面向对象包装，使得转换后的数据在内存中能像数组一样连续排列，为后续的 SIMD 优化铺平道路。
Baking 系统运行在编辑期（或者说转换期），它允许开发者编写自定义逻辑来提取特定的属性。这个过程具有高度的确定性，同样的 GameObject 输入必定产生相同的 Entity 输出。

#### 架构实践：
以 `@Tanks` 为例，坦克包含炮塔的层级。在传统的 OOP 中，你会用 `Transform.GetChild()` 去寻找炮弹的发射口，在游戏运行时动态查找。在 ECS 中，运行时去遍历树形结构是一种灾难。
在 Baking 阶段，我们通过 `TurretAuthoring` 提前拦截数据：
```csharp
public class TurretAuthoring : MonoBehaviour
{
    public GameObject CannonBallPrefab;
    public Transform CannonBallSpawn;

    class Baker : Baker<TurretAuthoring>
    {
        public override void Bake(TurretAuthoring authoring)
        {
            // 声明当前实体的 Transform 特性
            var entity = GetEntity(TransformUsageFlags.Dynamic);
            
            // 提纯 1：把 Prefab (GameObject) 转换为用于实例化的 Entity ID
            // 提纯 2：把 Transform 引用转换为生成点位置的 Entity ID
            AddComponent(entity, new Turret
            {
                CannonBallPrefab = GetEntity(authoring.CannonBallPrefab, TransformUsageFlags.Dynamic),
                CannonBallSpawn = GetEntity(authoring.CannonBallSpawn, TransformUsageFlags.Dynamic)
            });
            
            // 依赖注入：告诉引擎，如果 CannonBallPrefab 这个预制体发生变化，需要重新烘焙当前实体
            DependsOn(authoring.CannonBallPrefab);
        }
    }
}
```
**核心设计思想**：**将运行时开销前置到编译期**。提前在编译期（Baking 阶段）做完所有的寻址、引用转换操作。到了运行时，系统只需读取一个非常轻量的整数 Entity ID 就能知道在哪个位置发射炮弹。所有基于字符串查找（`GameObject.Find`）或对象遍历（`GetComponentsInChildren`）的操作，都应强制转移到 Baking 阶段完成。

---

### 第三步：Component —— 定义事物的本质属性

在经历了 Baking 洗礼后，世界里只剩下 Entity（仅仅是一个整型的索引数字）和 Component（纯粹的数据本身）。

#### 架构实践：极限解耦与原子化拆分
面向数据设计的精髓在于：**永远不要描述“你是什么”，而要描述“你有什么数据”**。
在 `@Firefighters` 案例中，一个“消防机器人”并不是一个继承了各种父类的臃肿 `class Bot`。它被无情地原子化拆分成了：

- **`Bot` 组件**：仅仅记录自身的状态（状态机枚举）、目标位置坐标。它只包含最核心的业务逻辑状态，不关心自己长什么样。
- **`LocalTransform`**：仅仅记录自身的世界位置。这是 ECS 内置的标准化组件，所有需要空间位置的实体共用，方便物理系统统一处理。
- **`TeamMember`**：这是一个 `IBufferElementData`，挂在管理实体上，记录它从属于哪个队伍缓冲池。用于群体宏观调度的关系映射，而不是挂在自己身上。
- **`PhysicsCollider`**：独立组件，专门处理物理碰撞逻辑。

**为什么这样设计？**
通过极细粒度的数据拆分，不同的 System 可以根据关心的逻辑进行不同的 `Query`（查询）。比如底层的渲染系统只关心 `LocalTransform` 和 `RenderMesh`，它遍历时只会把这两种数据拉入 CPU 缓存，它绝对不会被 `Bot` 组件的数据变化所干扰。这种设计彻底避免了面向对象中“一人感冒全家吃药”（修改一个基类导致所有子类重编译、读取一个属性导致整个大对象被拉入缓存）的臃肿耦合，极大地提升了 CPU L1/L2 缓存的命中率（Cache Hit Rate）。

---

### 第四步：System —— 纯粹无情的数据处理引擎

当数据准备就绪，System 将作为纯粹的方法登场。没有任何业务状态会保存在 System 的实例中，它们只做一件事：定义一个 Query，抓取一块匹配的数据，处理计算，然后写回内存。

#### 架构实践：全面 Jobification（作业化）
当实体数量达到一定量级（比如几千只丧尸）时，主线程 `OnUpdate` 里的单线程 `foreach` 循环立刻会成为帧率瓶颈。我们需要将逻辑扔进 Job System，榨干多核 CPU 的性能。

```csharp
[BurstCompile]
public partial struct TankMovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        // 从单例中获取当前帧的增量时间
        var deltaTime = SystemAPI.Time.DeltaTime;
        
        // 利用 IJobEntity 隐式生成的 query 并行分发任务
        // MoveTankJob 是一个实现了 IJobEntity 接口的内部 struct
        var moveJob = new MoveTankJob 
        { 
            deltaTime = deltaTime 
        };
        
        // 将任务强行分发到 C# 的底层线程池，实现成百上千个实体的并行计算
        moveJob.ScheduleParallel();
    }
}
```

**多线程并发设计核心法则**：
1. **最小化共享状态**：Job 内尽量只处理自己被分发到的那一块数据，绝对避免与其他 Job 产生读写竞争（Race Condition）。如果你需要读取全局数据，尽量以 `[ReadOnly]` 的方式传入。
2. **压榨 Burst 编译器**：在 Job 结构以及其所有调用的方法上标记 `[BurstCompile]`，并且只使用 Unity Mathematics 库进行数学计算，让所有的运算享受 SIMD（单指令多数据流）级别的底层提速。
3. **延迟结构变更（Structural Change）**：在引入并行作业后，需要特别注意对 `EntityCommandBuffer`（ECB）的运用。例如在多线程并发状态下动态生成新的坦克或者销毁炮弹时，绝不可直接调用 `EntityManager.Instantiate` 或 `DestroyEntity`。因为这会立刻引发跨线程的内存碎片重组，导致底层报出并发修改异常直接崩溃。你必须调用 `ecb.AsParallelWriter()` 来获取一个线程安全的写入器，在这个写入器里安全地记录下这些“生成/销毁命令”，然后延后至下一帧的主线程同步点统一执行回放（Playback）。这是初学者最容易踩的坑。

---

## 深度案例解析一：@Firefighters 的群体 AI 与动画表现

在 `@Firefighters` 示例中，需求是：成群的机器人排成队列，从池塘（Pond）往火场（Heat）传递水桶（Bucket）。这个案例不仅展示了基础的逻辑循环，更展示了如何在 ECS 中优雅地处理“个体与群体”、“纯数据与渲染表现”之间的复杂关系。

### 1. 摒弃传统的树形 AI：数据驱动的扁平化状态机

在传统的面向对象（OOP）开发中，处理角色 AI 通常意味着庞大的代码结构。你会给每个机器人挂一个继承自 `MonoBehaviour` 的 `StateMachine` 组件。在它的 `Update` 循环里，你会写下大段的 `switch-case` 语句，甚至引入复杂的行为树（Behavior Tree）框架，并在各个状态中调用诸如 `MoveTo()`, `PlayAnimation()`, `PassItem()` 等方法。这种设计思路是以“对象”为中心的，它假设每个机器人都是一个独立的、有意识的个体。

然而，在 ECS 中，没有“方法”，没有“对象引用”，只有“数据泵”。

在 `BotSystem.cs` 中，`BotState` 是一个纯粹的 Enum（枚举）数据组件。
- **系统层面的路由**：系统（System）并不关心特定的“某个机器人”。它通过 `foreach` 或 Job 并行抓取所有携带了 `Bot` 组件的实体。系统会集中检查每一个实体的状态。如果发现某个实体的状态是 `BotState.MOVE_TO_BUCKET`，系统就会提取它的当前位置坐标，和它身上的 `TargetPos` 目标坐标做数学减法求出方向向量，然后更新它的位置。当数学运算判定到达终点后，系统直接修改这个实体身上 `BotState` 的枚举值为下一个状态。
- **底层优势**：为什么 ECS 要采用这种看似“反直觉”的扁平化处理？因为这种方式极其适合现代 CPU 的分支预测（Branch Prediction）和指令流水线（Instruction Pipeline）优化。所有的判断逻辑都是基于紧密排列在内存中的同质数据块（Chunks）。它不是一个个有意识的实体在进行散乱的自主思考，而更像是一条极其高效的工业流水线，机器（System）无情地把特定的组件（Component）放进去，统一加工，然后送出到下一个状态。这就避免了传统面向对象方法调用带来的庞大开销。

### 2. 从个体到群体的剥离：宏观指挥官模式

在传统的 AI 设计中，为了让一群机器人形成整齐的队列，通常面临着高昂的计算代价。机器人 A 需要不断调用 `FindObjectOfType` 或依赖复杂的物理射线检测来获取周围机器人（比如机器人 B 和 C）的坐标，互相避让并寻找合适的站位。如果场景中有 100 个甚至 1000 个机器人，这种“各人顾各人”的离散计算会产生 O(N^2) 级别的巨大计算浪费，导致帧率严重下降。

在 ECS 架构中，解决这一问题的核心架构思维是**引入一个宏观实体来接管全局计算**。在 `@Firefighters` 中，这就是 `LineSystem`（队列调度系统）的作用。这是一种典型的“上帝视角”或“指挥官”模式。

- **DynamicBuffer 的创新应用**：在场景中，存在一个专门代表“队伍”的抽象 Entity。请注意，这个实体上没有模型，没有 Mesh，不参与任何渲染。它仅仅挂载了一个名为 `Team` 的组件和一个 `DynamicBuffer<TeamMember>` 组件。这个 Buffer 在内存层面就像是一个高性能的指针数组，记录了队伍里所有从属 Bot 的 Entity ID。
- **集中化确定性计算**：`LineSystem` 每一帧只负责计算这几个少量的“队伍实体”，而不是成百上千个机器人个体。它抓取全局的池塘（水源）和火源的位置。然后，在一个集中的紧凑循环里，直接利用线性插值（`math.lerp`）等纯数学公式，硬算出一整条队伍中所有机器人的绝对空间坐标。算完之后，它直接将这些坐标“写死”进每一个对应 `Bot` 实体身上的 `TargetPos`（目标位置）字段里。
- **降维打击**：通过这种集中式计算，底层的个体 AI （`BotSystem`）不再需要任何复杂的群体寻路算法，也不需要任何防碰撞逻辑。对底层 Bot 来说，它甚至不知道自己在一个队伍里。它只知道一件事：“我要无脑走到自己身上的那个 `TargetPos` 坐标去”。这就是 ECS 架构中用“集中数据处理与硬性指令下发”代替“离散个体自主智能计算”的最佳范例。这种模式极大地降低了性能消耗，将 O(N^2) 的复杂度强行降维到了接近 O(N)。

### 3. 与外部表现世界的桥梁：Hybrid ECS 动画系统

纯血的 ECS 是基于无托管内存的，它只包含纯粹的值类型数据。因此，它没有原生的 Animator 组件，Burst 编译器也根本无法处理复杂的 UnityEngine 托管类。这是一个几乎所有 ECS 新手都会面临的迷茫问题：ECS 系统在底层高速计算出来的抽象坐标和逻辑状态，到底该如何跟美术制作的丰富多彩的骨骼动画对应起来？

`AnimationSystem.cs` 给了教科书级别的标准答案：**构建数据映射层 (Data Mapping Layer)**，这种混合使用 ECS 逻辑和 GameObject 表现的模式被称为 **Hybrid ECS**。

- **托管组件 (Managed Component) 的妥协与妙用**：系统首先创建了一个名为 `BotAnimation` 的特殊组件。它虽然实现了 `IComponentData` 接口，但被声明为 `class`。这在 ECS 里属于特例（托管类），意味着它会被垃圾回收器（GC）管理。在这个类中，存放着一个传统的 `GameObject`（包含 Animator）的直接引用。然后，我们在 ECS 烘焙或初始化阶段，把这个组件挂在负责纯逻辑运算的 ECS 实体上。
- **单向数据同步管线**：需要特别注意的是，因为涉及到对托管对象（GameObject）的操作，这个负责同步的系统（或者它的特定 Update 方法）绝不能加上 `[BurstCompile]` 标签，它必须运行在主线程上。在 `OnUpdate` 中，系统遍历所有同时带有 `Bot` 逻辑组件和 `BotAnimation` 引用的实体。它将 ECS 原生计算出的高速数据（例如 `LocalTransform.Position` 和 `Rotation`）提取出来，单向且强制性地覆盖给 `GameObject.transform`。这就完成了位置信息的“投影”。
- **动画参数投射**：同样在这个主线程循环中，系统通过判断 ECS 实体的瞬时速度向量、内部状态机枚举值等数据，去调用传统的 `animator.SetBool("IsMoving", bot.IsMoving())` 或者触发特定的动画 Trigger。
**架构哲学：MVC 模式的极致演绎**。在 Hybrid ECS 中，我们将最消耗 CPU、最需要规模化运算的业务逻辑（寻路、状态判断、碰撞）完全沉浸在“深海”（Burst 编译器 + 多线程 Jobs）中高速处理（这相当于 MVC 中的 Model 层）。然后，仅仅在“海面”上（主线程同步系统），用一层极薄的代码（Controller 层）将数据状态单向投射给传统的表现层（View 层，也就是 GameObject 和 Animator）。这不仅保住了 ECS 千军万马的极限运算性能，也完美保住了 Unity 既有的强大 Animator 生态和成熟的美术管线兼容性，是目前工业界最实用的落地解法。

---

## 深度案例解析二：@Tanks 的海量单位移动与系统时序管控

在 `@Tanks` 示例中，我们需要处理更为极端的场景：成千上万在地形上无规则穿梭的坦克，并且它们的炮塔会自动索敌并持续开火。这个案例的核心在于展示如何利用数学和 ECS 的底层调度机制来征服性能瓶颈。

### 1. 抛弃物理寻路：基于连续数学场的移动

如果你试图在场景中生成上万个带有传统 `NavMeshAgent` 或者复杂 `Rigidbody` 碰撞计算的单位，即使是最高端的 PC，主线程也会立刻瘫痪崩溃。在纯血 ECS 开发尤其是海量单位的设计中，一个核心的优化指标是：**“尽可能将逻辑数学化”**。

在 `TankMovementSystem.cs` 中，开发者为了追求极致性能，彻底放弃了传统的基于射线的物理检测与避障逻辑。取而代之的，是引入了 3D 柏林噪声（Perlin Noise）作为全局移动的流场驱动力。

```csharp
[BurstCompile]
public partial struct TankMovementSystem : ISystem
{
    [BurstCompile]
    public void OnUpdate(ref SystemState state)
    {
        var deltaTime = SystemAPI.Time.DeltaTime;
        var time = (float)SystemAPI.Time.ElapsedTime;
        
        // 我们不使用 for 循环，而是分配给 Job 处理
        new TankMovementJob
        {
            dt = deltaTime,
            time = time
        }.ScheduleParallel();
    }
}

[BurstCompile]
public partial struct TankMovementJob : IJobEntity
{
    public float dt;
    public float time;

    // ref 表示我们会修改 Transform 的位置和旋转，in 表示只读 Tank 组件属性
    void Execute(ref LocalTransform transform, in Tank tank)
    {
        var pos = transform.Position;
        
        // 技巧：根据实体的全局唯一 Index 获取一个独一无二的高度分层采样点。
        // 这相当于在 Y 轴上把每辆坦克放在了不同的逻辑层面上，从根源上防止了所有坦克的噪声采样值相同而重叠走成一条线。
        pos.y = (float)tank.Index;
        
        // 核心：通过 noise.cnoise 函数，基于空间位置和流逝时间，算出一个连续、平滑的转向角度。
        var angle = (0.5f + noise.cnoise(pos / 10f + time)) * 4.0f * math.PI;
        
        // 根据算出的角度构建朝向，并让坦克向前移动
        var dir = math.sincos(angle);
        transform.Rotation = quaternion.RotateY(angle);
        transform.Position += new float3(dir.cos, 0, dir.sin) * dt * tank.Speed;
    }
}
```

**设计思想探究**：`noise.cnoise` 这个噪声函数是一个绝对纯净的数学函数。它不需要预先烘焙庞大的导航网格（NavMesh），没有复杂的内部状态维护，也没有任何对外部其他实体对象的依赖。这意味着，计算 1 台坦克的转向角度和计算 10000 台坦克的转向角度，在底层看来本质上是一模一样的指令循环。
正因为没有任何状态耦合和对象依赖，这个计算 Job 可以被完美、毫无顾忌地丢给 16 个甚至 32 个工作线程组成的并行池中。更关键的是，因为 `Execute` 内部的代码纯粹是基础的数学运算（乘法、加法、三角函数），Burst 编译器在底层会自动将其进行 SIMD（Single Instruction Multiple Data，单指令多数据流）的极致向量化打包优化。CPU 可以用一个时钟周期，同时计算 4 台甚至 8 台坦克的坐标更新。
这给架构师带来的深刻启示是：在设计大规模群集移动（例如海量的丧尸潮、星际虫群、鸟群模拟、粒子流体力学）时，基于流场（Flow Field）或噪声场的纯数学并发运算，其执行效率是对基于个体状态机、射线投射避障的传统算法的降维碾压。在 ECS 的世界里，**数学才是最高效的寻路算法**。

### 2. 生命周期与系统执行时序的博弈

在一个典型的战斗系统中，不可避免地要高频发生生成（实例化）新子弹、销毁爆炸子弹等生命周期操作。然而，在 ECS 的底层内存模型中，创建实体并不是简单的 `new` 一个对象。它意味着引擎要去查找或申请新的 Archetype Chunk（对应组件组合的内存块），并将新数据填入。这个过程就是前文反复强调的致命操作：“Structural Change（结构性改变）”。
Structural Change 是一头性能巨兽。如果在系统正在进行大规模并行遍历（Job 读取内存块计算移动）的时候，突然插入一个生成实体的命令，会迫使引擎为了保证内存安全，强制暂停所有的多线程工作，锁死内存，进行碎片的重组。如果任由这种操作穿插在游戏主循环中随意发生，会让一切 CPU 缓存优化化为乌有，导致严重的掉帧甚至死锁。

在 `@Tanks` 的 `TurretShootingSystem.cs` 设计中，我们看到了精妙的系统级避坑与调度手段，这也是高级 ECS 架构师必须掌握的时序管控技能：

- **利用特性的时序强行推迟 (`[UpdateInGroup]`)**：
  架构法则规定：你绝不能在计算坦克大规模移动、炮塔复杂旋转的同时，去并发生成子弹实体。开发者利用了 ECS System Group 的强大威力，将开火系统在时间轴上进行了强行的后移和隔离：
  ```csharp
  // 强制把这个系统的 Update 扔到 LateSimulation 阶段
  [UpdateInGroup(typeof(LateSimulationSystemGroup))]
  public partial struct TurretShootingSystem : ISystem { ... }
  ```
  通过添加这行特性，该系统被移出了默认的主更新组。这表示所有的射击冷却时间判断、子弹实体的动态生成逻辑，都被强制推迟到了整帧的所有基础物理计算、常规位移逻辑全部执行结束之后的 `LateSimulation` 阶段执行。
- **构建同步点 (Sync Point) 隔离池**：
  这样做实际上是人为地在整个游戏引擎的单帧生命周期中，创造了一个绝对安全的“时间缓冲区”。在帧的前期（SimulationGroup），成百上千个多核线程正在疯狂地运算坐标和碰撞，此时整个 ECS 的内存地址被视为只读或部分锁死，绝对安全。等到了帧的后期，专门来处理这些高危的生成逻辑时，系统再集中处理那些延后记录在 EntityCommandBuffer (ECB) 中的指令。它最大限度地避开了生命周期变动对主游戏运行逻辑可能引发的数据碎片化冲击，保障了整个游戏渲染循环的丝滑流畅。这种“分离大量只读计算与少量副作用应用”的模式，是稳固 ECS 架构的基石。

---

## 最终总结：新项目设计与旧项目改造建议

当你想运用 ECS 架构从零开始设计一个新项目，或者试图重构你的旧项目时，请对照以下经过工业界验证的检查清单：

1. **思维转换：不要一比一照搬 OOP**：这是新手最容易犯的错误。不要把 `PlayerController.cs` 简单地翻译成一个庞大的 `PlayerSystem.cs`。你应该把它像拆解机械表一样，拆解为 `InputSystem`（采集输入并写回数据）、`MovementSystem`（读取输入数据并计算坐标）和 `AttackSystem`（读取坐标和碰撞并生成伤害数据）。系统之间唯一的通讯手段，也是最安全的通讯手段，就是改变 Entity 身上的 Component 数据。
2. **架构收束：抽象出宏观管理器**：如果你发现场景中有几十上百个实体在独立进行相似的、且需要全图视野的计算（比如互相躲避、寻找离自己最近的特定资源），立刻停止在个体组件上增加逻辑。你应该提取一个带有 `DynamicBuffer` 的全局单例实体，用一个中心 System（如上文的 `LineSystem`）进行统一的数据计算后，再通过写入组件数据下发给个体去执行。
3. **性能底线：严格隔离 Structural Change**：在 ECS 中，内存布局的变动是性能的第一大敌。始终警惕“生成实体”、“销毁实体”、“Add/Remove 组件”这三个操作。对于高频切换的状态（例如受击、死亡、昏迷），务必使用 `IEnableableComponent` 的位掩码开关来代替组件的添加/移除。对于必须进行的动态生成操作（例如发射子弹、掉落金币），坚决使用 `EntityCommandBuffer`（ECB），并利用 `[UpdateInGroup]` 或 `[UpdateAfter]` 特性，将这些操作控制在单帧生命周期的安全时间点（如 `LateSimulation`）统一回收执行。
4. **落地折中：Hybrid 开发妥协**：不一定要强求 100% 纯净的、无外部引用的 ECS。对于绝大多数中小团队而言，这反而会拖慢开发进度。保留 Unity 传统的 UI（UGUI/UI Toolkit）、丰富的粒子特效系统（Shuriken/VFX Graph）和成熟的动画系统（Animator），利用托管组件（Managed Component）作为数据投影的桥梁，是目前绝大多数成功商业化 ECS 游戏（包括《都市天际线2》、《V Rising》）能顺利落地的最佳折中方案。纯逻辑走 ECS，重表现走 GameObject，这是当代 Unity 开发者最该掌握的复合架构艺术。