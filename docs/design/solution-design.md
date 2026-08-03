---
name: solution-design
description: 愤怒小鸟（Angry Birds）Web 版方案设计说明书 — 纯前端 2D 物理休闲游戏，覆盖总体架构、技术栈选型、核心模块详细设计（物理引擎/弹弓输入/关卡系统/碰撞破坏/计分/UI/音频/存档）、数据结构与关卡格式、模块接口与事件设计、关键算法、性能质量指标与验收标准
phase: design
type: deliverable
stage: TR2
status: draft
version: 1.0.0
updated: 2026-08-03
---

# 方案设计说明书 — 愤怒小鸟（Angry Birds）Web 版

> **[AI 读取引导]**
> 本文档是 TR2 方案设计阶段的结构化产物，承接"开发一个愤怒小鸟游戏"任务。每个模块给出明确的数据结构、输入输出与关键参数，可直接指导编码。
> **强制约束**：全文禁止使用模糊词（合理 / 适当 / 较好 / 尽量 / 性能好 / 适当考虑）；所有参数、阈值、验收指标必须量化；末尾"文档完成自检清单"须逐条给出结论。

---

## 高密度摘要

**文档类型**：TR2 方案设计说明书（产品版本 v1.0.0）

**本版本设计范围**：一款纯前端、单机、无后端的 2D 物理休闲游戏《愤怒小鸟》Web 版。玩家通过弹弓发射小鸟，利用物理碰撞摧毁绿猪与建筑，通关全部 12 个关卡。技术栈固定为 TypeScript 5 + Vite 5 + Matter.js 0.19（物理引擎）+ Canvas 2D（渲染）+ Web Audio API（合成音效）+ localStorage（本地存档），测试框架 Vitest。

**核心设计决策**：

- **纯前端单机架构**：v1.0 无后端、无账号体系、无在线排行；游戏数据（关卡进度/星级/设置）全部存 localStorage，规避服务器成本与联调复杂度。
- **物理引擎选型 Matter.js**：成熟 2D 刚体物理，内置重力/碰撞/摩擦/恢复系数/复合刚体，破坏判定基于碰撞冲量，无需自研物理内核。
- **固定时间步进游戏循环**：物理以 60 Hz 固定步长推进（每帧最多 8 次子步进），渲染按 requestAnimationFrame 可变帧率，避免物理表现随设备帧率漂移。
- **弹道预测用运动学方程**：拖拽弹弓时实时绘制 24 点抛物线轨迹（解析式，非模拟），帧成本 ≤ 0.5 ms，P95 帧时间 ≤ 16.7 ms（60 FPS）。
- **伤害计算基于碰撞冲量**：`damage = impulse × materialSensitivity / materialResistance`，冲量直接取自物理引擎碰撞事件，保证伤害与撞击速度单调相关。
- **v1.0 内容量**：12 个关卡、3 种小鸟（红/黄/黑）、3 种建材（木/石/冰）、2 种猪（普通/重型），单关卡对象数 ≤ 80。

**全局强约束（填写时必须遵守）**：

- **必须**：物理表现确定性——同一次发射在同一设备上结果可复现（固定步长 + 无随机物理参数）
- **必须**：性能达标——主流集成显卡 1080p 下 60 FPS，帧时间 P95 ≤ 16.7 ms，页面加载到首帧 ≤ 2 s
- **必须**：可玩性兜底——每关 3 种星级阈值均可达，失败后不限次数重试
- **必须**：数据可移植——存档 JSON 版本化（schema v1），可无损迁移
- **裁剪**：在线排行榜、账号体系、内购、关卡编辑器 UI（编辑器数据格式本期预留）
- **禁止**：使用"合理 / 适当 / 较好 / 尽量 / 性能好 / 适当考虑"等模糊词

---

## 1 设计目标与范围

### 1.1 产品目标

| 编号 | 目标 | 量化验收口径 |
|---|---|---|
| G-01 | 完成可玩的核心弹弓玩法闭环 | 拖拽→预测轨迹→发射→碰撞破坏→结算，全链路单次操作 ≤ 100 ms 响应 |
| G-02 | 提供 ≥ 12 个难度递增的关卡 | 每关首通成功率 ≥ 60%（内测 10 人采样），星级阈值在测试中全部可达 |
| G-03 | 主流设备 60 FPS 流畅运行 | 帧时间 P95 ≤ 16.7 ms，物理子步进 8 次内收敛无抖动 |
| G-04 | 本地进度持久化 | 刷新/重开浏览器后关卡进度与星级 100% 保留 |
| G-05 | 零外部资源依赖 | 图形全部 Canvas 矢量绘制、音效全部 Web Audio 合成，不加载任何图片/音频文件 |

### 1.2 设计范围

**本期范围（v1.0）**：

- 弹弓瞄准与发射、轨迹预测、发射力度/角度限制
- 3 种小鸟及各自主动技能（红鸟无技能 / 黄鸟冲刺 / 黑鸟爆炸）
- 3 种建材方块（木/石/冰）与 2 种猪（普通/重型）的物理与破坏
- 12 个关卡（JSON 数据驱动）、3 星级结算、失败重试、下一关解锁
- 主菜单 / 关卡选择 / 游戏中 / 暂停 / 结算 五态界面
- 粒子特效（破坏碎片、爆炸、猪死亡）、合成音效、背景与 UI 绘制
- 本地存档（进度 + 设置）

**裁剪范围（本期不做，预留接口）**：

- 在线排行榜、账号、云存档（存档接口已抽象为 `IStorage`，可替换实现）
- 关卡编辑器可视化 UI（本期仅定义关卡 JSON 格式，手工编写 12 关）
- 更多小鸟（蓝/白/大嘴）、更多道具（弹弓拉环/气球）、PVP 对战
- WebGL 渲染（Canvas 2D 无法达标时启用 PixiJS v8，渲染接口已抽象）

---

## 2 总体架构设计

### 2.1 架构分层

```
┌─────────────────────────────────────────────────────────┐
│ 表现层 UI Layer                                          │
│  菜单 / 关卡选择 / HUD / 结算 / 暂停     （DOM + Canvas） │
├─────────────────────────────────────────────────────────┤
│ 游戏逻辑层 Game Layer                                    │
│  状态机 / 关卡流程 / 计分 / 胜负判定 / 小鸟技能 / 存档    │
├─────────────────────────────────────────────────────────┤
│ 引擎服务层 Engine Layer                                  │
│  物理(Matter.js) / 渲染(Canvas 2D) / 粒子 / 音频(WebAudio)│
├─────────────────────────────────────────────────────────┤
│ 数据层 Data Layer                                        │
│  关卡 JSON（内置 bundle） / localStorage 存档（schema v1）│
└─────────────────────────────────────────────────────────┘
```

依赖方向自上而下单向；游戏逻辑层不直接触碰 DOM 与 localStorage，均通过引擎服务层接口访问，保证可测试性。

### 2.2 技术栈选型

| 领域 | 选型 | 版本 | 选型理由 |
|---|---|---|---|
| 语言 | TypeScript | 5.x | 强类型支撑关卡/事件/接口契约，减少运行时错误 |
| 构建 | Vite | 5.x | 秒级冷启动、tree-shaking、内置关卡 JSON 导入 |
| 物理 | Matter.js | 0.19.x | 2D 刚体物理成熟稳定，提供碰撞冲量事件、复合刚体、Raycast |
| 渲染 | Canvas 2D（原生） | — | 刚体为圆形/矩形，矢量绘制开销低；接口 `IRenderer` 可替换 WebGL |
| 音频 | Web Audio API（原生） | — | 合成音效零资源；接口 `IAudio` 可替换外部音频文件 |
| 状态管理 | 无框架，事件总线 | — | 游戏状态单向流转，模块间通过事件解耦，避免引入重框架 |
| 持久化 | localStorage | — | schema v1 JSON，无网络、读写 < 5 ms |
| 测试 | Vitest | 2.x | 纯逻辑（伤害/星级/弹道/关卡校验）单测覆盖 |
| 包管理 | pnpm | 9.x | 依赖安装确定性、节省磁盘 |

**依赖清单（生产）**：`matter-js`、`@types/matter-js`。其余均为构建期依赖。

### 2.3 模块划分与依赖关系

| 模块 | 职责 | 对外依赖 |
|---|---|---|
| `Game`（门面） | 组合各模块、启动/销毁、暴露 `IGame` 公开 API | 全部模块 |
| `GameStateMachine` | 五态（menu/levelSelect/playing/paused/result）流转与可见性切换 | 事件总线 |
| `PhysicsService` | 封装 Matter.js：世界/重力/步进/碰撞事件/刚体管理 | matter-js |
| `InputService` | 指针事件捕获、弹弓拖拽状态、点击/双击（技能触发） | 事件总线 |
| `SlingshotController` | 弹弓锚点/拖拽范围/力度换算/发射 | InputService, PhysicsService |
| `TrajectoryPredictor` | 解析式弹道预测、轨迹折线生成 | 无（纯函数） |
| `BirdManager` | 小鸟队列、加载/发射/技能/回收 | PhysicsService, 事件总线 |
| `ObjectManager` | 关卡对象（方块/猪/地面）生成、伤害结算、销毁 | PhysicsService, Scoring |
| `ScoringService` | 得分事件聚合、连击、星级阈值计算 | 事件总线 |
| `LevelManager` | 关卡数据加载/校验/重置、解锁进度 | DataSource, 存档 |
| `Renderer` | Canvas 绘制：场景/刚体/粒子/轨迹/HUD 图层 | Canvas 2D |
| `ParticleSystem` | 碎片/爆炸粒子（上限 200 个，池化） | Canvas 2D |
| `AudioService` | 合成音效（发射/碰撞/碎裂/猪叫/爆炸/结算） | Web Audio API |
| `StorageService` | localStorage 读写、schema 版本迁移 | localStorage |
| `EventBus` | 类型化事件订阅发布 | 无 |

### 2.4 运行时架构：游戏循环与状态机

**游戏循环**（`Game#start` 后常驻）：

```
requestAnimationFrame(timestamp):
  accumulator += clamp(timestamp - lastTimestamp, 0, 100)   // 防 tab 切回跳帧
  while accumulator >= FIXED_STEP (16.667ms) and steps < MAX_SUBSTEPS (8):
    physicsWorld.step(FIXED_STEP)                            // 固定 60Hz 物理
    gameLogic.update(FIXED_STEP)                             // 技能计时/粒子/音效衰减
    accumulator -= FIXED_STEP
  renderer.render(interpolation = accumulator / FIXED_STEP)  // 渲染插值，可变帧率
```

**状态机**（`GameState` 枚举）：

| 状态 | 进入条件 | 关键行为 | 退出条件 |
|---|---|---|---|
| `menu` | 启动 / 结算返回 | 显示标题与"开始游戏" | 点击开始 |
| `levelSelect` | 点击开始 | 显示 12 关网格，未解锁关卡置灰 | 点击关卡或返回 |
| `playing` | 选择关卡 | 可拖拽弹弓、可暂停 | 全部猪消灭（胜利）或小鸟耗尽且场景静止（失败）或点击暂停 |
| `paused` | 游戏中点击暂停 / 页面可见性丢失 | 冻结物理步进与计时 | 点击继续 / 重试 / 返回选关 |
| `result` | 胜利或失败 | 展示得分/星级/下一关按钮 | 点击重试/下一关/选关/菜单 |

非法流转（如 `menu` 直接到 `result`）由 `GameStateMachine.transition` 拒绝并抛错，防止状态穿越。

---

## 3 核心模块详细设计

### 3.1 物理引擎模块 `PhysicsService`

**世界参数**：

| 参数 | 值 | 说明 |
|---|---|---|
| 重力加速度 `GRAVITY` | 1800 px/s²（y 向下） | 在 Matter.js 中对应 `gravity.y = 0.0018`（内部单位换算），以 px/s² 为权威定义 |
| 固定步长 `FIXED_STEP` | 16.6667 ms | 60 Hz |
| 最大子步进 `MAX_SUBSTEPS` | 8 | 性能兜底，超限丢弃积压帧 |
| 速度迭代 `velocityIterations` | 8 | 碰撞速度收敛 |
| 位置迭代 `positionIterations` | 4 | 穿透修复 |
| 刚体上限 `MAX_BODIES` | 200 | 超出后新碎片不再生成（防雪崩） |
| 静止判定阈值 `SLEEP_SPEED` | 0.1 px/s 持续 2 s | 用于"失败判定：场景静止" |

**对外接口**：

```ts
interface PhysicsService {
  world: Matter.World;
  step(dtMs: number): void;
  addBody(body: Matter.Body): Matter.Body;
  removeBody(body: Matter.Body): void;
  addStaticBody(x: number, y: number, w: number, h: number, opts): Matter.Body;
  isWorldSettled(): boolean;          // 全部动态刚体速度 < 0.1 px/s 持续 2 s
  onCollision(handler: (pair: CollisionPair) => void): void;
}
```

**碰撞事件**：订阅 Matter.js `collisionStart`，对每个 `pair` 提取碰撞冲量 `impulse`（Matter 的 `pair.collision` 内含 `penetration`、`normalImpulse` 信息，v0.19 通过 `collisionStart` 的 `pair` 直接可得相对速度与质量），装配为 `CollisionPair { bodyA, bodyB, relativeSpeed, impulseMagnitude }` 广播给 `ObjectManager` 做伤害结算。

### 3.2 弹弓输入与弹道模块

**输入捕获（`InputService` + `SlingshotController`）**：

- 监听 canvas `pointerdown / pointermove / pointerup`（含 `pointercancel`），使用 Pointer Events，兼容鼠标与触屏。
- 判定拾取：`pointerdown` 位置距弹弓锚点 `anchor (x=160, y=groundY-80)` 的欧氏距离 ≤ 60 px 进入拖拽态；否则忽略（不误触）。
- 拖拽约束：释放点 `release` 相对锚点向量 `d = anchor - pointer`，模长 `|d|` 钳制在 `[0, MAX_DRAG=120]` px。
- 力度换算：发射初速 `v0 = d × LAUNCH_SCALE`，其中 `LAUNCH_SCALE = 19 px/s 每 px 拖拽`，即最大初速 `v0_max = 120 × 19 = 2280 px/s`；初速分量钳制后方向即 `d` 方向（弹弓拉向反方向弹出）。
- 发射：`pointerup` 且 `|d| ≥ 20 px` 视为发射（小于 20 px 视为取消，小鸟回弹弓原位）；发射瞬间播"whoosh"音效、广播 `bird.launched`。
- 触屏双指：`pointercancel` 回弹原位，不发射。

**轨迹预测（`TrajectoryPredictor`，纯函数）**：

```ts
function predictTrajectory(
  anchor: Vec2, release: Vec2, g = 1800, dt = 1/60, maxPoints = 24
): Vec2[] {
  const d = clampVec(anchor - release, MAX_DRAG);
  const v0 = d * LAUNCH_SCALE;
  const pts: Vec2[] = [];
  let p = anchor, v = v0;
  for (let i = 0; i < maxPoints; i++) {
    pts.push(p);
    v.y += g * dt;
    p = p.add(v.mul(dt));
    if (p.y >= groundY) break;          // 落点截止，避免画到地下
  }
  return pts;
}
```

轨迹以折线点绘制，每帧调用一次，单次开销 ≤ 0.5 ms（24 次迭代）。拖拽期间轨迹实时跟随，仅当 `|d| ≥ 20 px` 显示。

### 3.3 小鸟模块 `BirdManager`

**小鸟参数表**：

| 属性 | 红鸟 Red | 黄鸟 Yellow | 黑鸟 Black |
|---|---|---|---|
| 半径（px） | 12 | 10（纵向椭圆 10×14） | 16 |
| 密度（kg/px²） | 0.002 | 0.0018 | 0.003 |
| 质量（kg） | ≈0.9 | ≈0.57 | ≈2.4 |
| 恢复系数 restitution | 0.4 | 0.4 | 0.2 |
| 技能 | 无 | 点击后速度 ×3（水平方向为主，速度向量 ×3 后方向不变） | 点击 0.5 s 延迟爆炸；或碰撞瞬间触发爆炸 |
| 爆炸参数 | — | — | 半径 80 px，对范围内物体施加冲量 0.02（kg·px/s 归一化）× 距离衰减，爆炸伤害 200 |
| 摧毁自身 | 撞击后静止即回收 | 撞击后静止即回收 | 爆炸后立即回收 |

**状态机（每只鸟）**：`waiting（在弹弓上）→ loaded（拖拽中）→ flying（已发射）→ skill（技能生效中）→ spent（静止或爆炸后回收）`。

**技能触发**：飞行中点击屏幕（`pointerdown` 距已发射小鸟屏幕位置 ≤ 30 px，或双击任意处）触发；技能一次性，触发后状态转 `spent`（黄鸟加速 0.3 s 后按普通碰撞结算；黑鸟爆炸）。技能不可再次触发，`skillUsed` 标志防重复。

**回收**：`spent` 状态且速度 < 0.1 px/s 持续 1 s，或超出世界边界（x < -200 或 x > 1440+200 或 y > 1080+300），移出物理世界并推进队列下一个 `waiting` 鸟加载到弹弓。

### 3.4 关卡与场景对象模块 `ObjectManager` / `LevelManager`

**建材参数表**：

| 材料 | 颜色/表现 | 密度（kg/px²） | 生命值 HP | 摩擦 | 恢复系数 | 伤害抗性 resistance | 破坏得分 |
|---|---|---|---|---|---|---|---|
| 木 wood | 棕 | 0.0004 | 40 | 0.4 | 0.1 | 1.0 | 500 |
| 石 stone | 灰 | 0.0012 | 120 | 0.6 | 0.05 | 2.2 | 300 |
| 冰 ice | 半透明蓝 | 0.0002 | 20 | 0.2 | 0.15 | 0.5 | 800 |

**猪参数表**：

| 类型 | 半径（px） | 密度（kg/px²） | HP | 破坏得分 | 备注 |
|---|---|---|---|---|---|
| 普通猪 pig | 14 | 0.001 | 30 | 5000 | 绿色圆体，附带眼睛/鼻子装饰 |
| 重型猪 pigHeavy | 20 | 0.0015 | 90 | 10000 | 更高 HP，关卡 8 起出现 |

**方块尺寸规格**（宽×高，px）：`block 30×30 / 30×60 / 60×30 / 30×90 / 60×60 / 120×30`，供关卡编辑器选用。地面为静态刚体（高 40 px 整屏宽），防穿透：物体静止速度阈值 + 位置迭代 4 次。

**关卡对象统一结构**（运行时）：

```ts
interface DamageableBody {
  id: number;
  kind: 'block' | 'pig';
  material: 'wood' | 'stone' | 'ice';   // 仅 block
  pigType?: 'pig' | 'pigHeavy';
  body: Matter.Body;
  health: number;          // 当前 HP
  maxHealth: number;
  destroyed: boolean;
}
```

`ObjectManager` 持有 `Map<number, DamageableBody>`（以 Matter body id 为键），碰撞事件到来时按 body id 查表结算伤害；HP ≤ 0 时 `destroy(body)`：移除刚体、播碎裂音效、生成 8~20 个碎片粒子、广播 `object.destroyed` / `pig.destroyed`、累计得分。

### 3.5 碰撞与破坏模块（伤害结算）

**伤害公式**：

```
damage = impulseMagnitude × sensitivity[kind] / resistance[material]
```

其中 `impulseMagnitude` 取碰撞对相对速度 × 两刚体约化质量（`reducedMass × relativeSpeed`，单位 kg·px/s）；`sensitivity`：block = 0.05，pig = 0.08（猪对撞击更敏感）。

**设计验证示例**：红鸟（m≈0.9 kg）以 1000 px/s 撞击木块（resistance=1.0）：
`damage = (0.9×1000) × 0.05 / 1.0 = 45 ≥ 40` → 木块一次性摧毁。同样撞击石块（resistance=2.2）：`damage = 45/2.2 ≈ 20.5 < 120` → 石块不碎，需多次或高速撞击。撞击速度与伤害单调相关，满足"重击碎、轻触不碎"的直觉。

**链式反应**：方块被摧毁或位移后被其他物体撞击，仍按同一公式结算；猪被倒塌建筑压死（`pig` 与任意刚体碰撞产生 ≥ 30 伤害）触发死亡，还原经典关卡策略。

### 3.6 计分模块 `ScoringService`

**计分规则**：

| 事件 | 分值 |
|---|---|
| 摧毁木块 | 500 |
| 摧毁石块 | 300 |
| 摧毁冰块 | 800 |
| 摧毁普通猪 | 5000 |
| 摧毁重型猪 | 10000 |
| 每只未发射小鸟剩余奖励 | 10000（结算时按队列剩余数量 ×10000） |
| 连击 | 2 s 内连续摧毁 ≥ 2 个对象，第二起每个 ×1.5 系数，得分取整 |

**星级阈值**（关卡 JSON 定义，`stars: {one, two, three}`）：设计原则——`three` 阈值 = 该关全部破坏得分 + 全部剩余鸟奖励的可达满分（至少 1 只鸟须发射才能破坏对象，故满分按"发射 1 只摧毁全部对象 + 剩余（鸟数−1）只 ×10000"计算）；`two` = 满分的 85%；`one` = 满分的 60%。结算 `stars = score ≥ three ? 3 : score ≥ two ? 2 : score ≥ one ? 1 : 0`；0 星即失败。每关阈值须通过 §6.3 静态校验且 3 星可达（§6.4 冒烟测试按结算得分断言）。

### 3.7 胜负判定

| 判定 | 条件 | 触发 |
|---|---|---|
| 胜利 | 本关全部猪 `destroyed == true` | 结算页展示星级/得分/下一关解锁（unlockedLevel +1） |
| 失败 | 小鸟队列空 + 无飞行中鸟 + `isWorldSettled()` 为 true | 结算页展示"重试" |

每 0.5 s 轮询一次胜负条件（而非每帧），结算逻辑幂等（仅触发一次，`resultShown` 标志防重复）。

### 3.8 渲染模块 `Renderer` + `ParticleSystem`

- 分层：场景层（地面/背景山丘渐变）→ 对象层（方块/猪/小鸟）→ 特效层（粒子/轨迹）→ HUD 层（DOM 元素：得分、剩余鸟、暂停按钮，非 Canvas）。
- 对象绘制：方块为圆角矩形 + 材质纹理（木纹 3 条横线、石块 2 条斜线、冰半透明叠加），预渲染到离屏 canvas（每材质尺寸一份，8 种）后 blit，避免每帧重复绘制；猪为圆 + 眼睛/鼻孔矢量绘制。
- 粒子系统：池化 200 个粒子，销毁事件产生碎片 8~20 个（受重力、随机速度 50~300 px/s、旋转），爆炸 40~60 个（径向 + 烟雾 10 个灰色大圆，缩放淡出）。粒子不参与物理（纯视觉），帧成本 ≤ 1 ms。
- 轨迹绘制：折线点半径 3 px 白色半透明圆点，越远越淡（透明度 0.8 → 0.3）。

### 3.9 音频模块 `AudioService`

Web Audio 合成，全部音效运行时生成（零资源）：

| 音效 | 合成方式 | 触发 |
|---|---|---|
| whoosh 发射 | 白噪声 0.3 s 带通滤波 400→1200 Hz 扫频 | 发射 |
| thud 撞击 | 低频正弦 120→60 Hz 衰减 0.15 s + 短噪声 | 任意 ≥ 300 px/s 碰撞 |
| crack 碎裂 | 噪声簇 3 次短爆 + 方波 200 Hz 颤音 | 方块摧毁 |
| pop 猪死亡 | 三角波 600→150 Hz 0.2 s + 音量包络 | 猪摧毁 |
| boom 爆炸 | 噪声 0.4 s 低通 200 Hz + 正弦 80 Hz 衰减 | 黑鸟爆炸 |
| win 胜利 | 三音上行琶音（523/659/784 Hz） | 胜利 |
| lose 失败 | 双音下行（330/262 Hz） | 失败 |

总音量由设置项控制（`masterVolume ∈ [0,1]`，默认 0.7），`AudioContext` 在首次用户交互时 resume（满足浏览器自动播放策略）。

### 3.10 存档模块 `StorageService`

**schema v1**（localStorage key `ab.progress.v1`）：

```json
{
  "version": 1,
  "unlockedLevel": 3,
  "stars": { "1": 3, "2": 2 },
  "settings": { "masterVolume": 0.7, "sfxEnabled": true }
}
```

- 读取：解析失败（损坏/旧版本）时返回默认值（unlockedLevel=1，stars={}），并在控制台输出错误，不崩溃。
- 写入：每次结算后原子写入（单 key JSON.stringify），大小 < 2 KB，写入耗时 < 5 ms。
- 版本迁移：`version > 1` 时调用 `migrate(fromVersion)` 链式升级；未知高版本拒绝覆盖（只读旧数据并告警）。
- 抽象接口 `IStorage { load(): Progress; save(p: Progress): void; clear(): void }`，可替换为 IndexedDB/云端实现。

---

## 4 数据结构与关卡格式

### 4.1 关卡 JSON 格式（`src/levels/level-01.json` 等）

```json
{
  "id": 1,
  "name": "第一关 · 初试牛刀",
  "world": { "width": 1440, "height": 1080, "groundY": 940 },
  "slingshot": { "x": 160, "y": 860 },
  "birds": ["red", "red", "yellow"],
  "objects": [
    { "kind": "block", "material": "wood", "size": "60x30", "x": 720, "y": 925, "angle": 0 },
    { "kind": "block", "material": "wood", "size": "30x90", "x": 690, "y": 850, "angle": 0 },
    { "kind": "block", "material": "wood", "size": "30x90", "x": 750, "y": 850, "angle": 0 },
    { "kind": "block", "material": "wood", "size": "60x30", "x": 720, "y": 805, "angle": 0 },
    { "kind": "pig", "pigType": "pig", "x": 720, "y": 925, "radius": 14 }
  ],
  "stars": { "one": 16200, "two": 22950, "three": 27000 }
}
```

**坐标约定**：x/y 为对象中心点坐标（px），y 向下；`size` 取 3.4 节尺寸表枚举值；关卡加载时做静态校验（见 6.4），非法文件拒绝加载并回退默认关卡 1。

**关卡 1 星级计算示例**：破坏得分 = 4 木块 ×500 + 普通猪 5000 = 7000；可达满分 = 7000 + 剩余 2 只鸟 ×10000 = 27000（发射 1 只即摧毁全部）；故 `three`=27000（100%）、`two`=27000×85%=22950、`one`=27000×60%=16200。可达性验证（birds=[red, red, yellow]，用 k 只则剩余奖励 (3−k)×10000）：1 只鸟清场 = 7000+20000=27000 ≥ three；1 只鸟摧毁猪（±木块）= 25000~25500 ≥ two；2 只鸟摧毁猪 + ≥3 木块 = 10000+6500=16500 ≥ one。1/2/3 星阈值均可达（§6.4 冒烟测试按结算得分断言）。

### 4.2 核心 TypeScript 数据结构

```ts
type BirdType = 'red' | 'yellow' | 'black';
type Material = 'wood' | 'stone' | 'ice';
type GameState = 'menu' | 'levelSelect' | 'playing' | 'paused' | 'result';

interface LevelObject {
  kind: 'block' | 'pig';
  material?: Material;
  pigType?: 'pig' | 'pigHeavy';
  size?: string;
  x: number; y: number; angle: number;
  radius?: number;
}

interface LevelData {
  id: number; name: string;
  world: { width: number; height: number; groundY: number };
  slingshot: { x: number; y: number };
  birds: BirdType[];
  objects: LevelObject[];
  stars: { one: number; two: number; three: number };
}

interface GameEventMap {
  'bird.launched': { birdId: number; velocity: Vec2 };
  'bird.skill': { birdId: number; type: BirdType };
  'object.destroyed': { bodyId: number; kind: 'block' | 'pig'; material?: Material };
  'pig.destroyed': { bodyId: number; pigType: string };
  'score.changed': { delta: number; total: number; combo: number };
  'level.completed': { levelId: number; score: number; stars: number };
  'level.failed': { levelId: number };
  'state.changed': { from: GameState; to: GameState };
}
```

---

## 5 接口与事件设计

### 5.1 公开游戏 API（`IGame`）

```ts
interface IGame {
  mount(container: HTMLElement): void;   // 初始化 Canvas 与事件监听
  startLevel(levelId: number): void;     // 加载关卡并进入 playing
  pause(): void;
  resume(): void;
  restart(): void;                       // 重载当前关
  backToMenu(): void;
  destroy(): void;                       // 卸载全部资源与监听
  on<K extends keyof GameEventMap>(event: K, handler: (p: GameEventMap[K]) => void): void;
  off<K extends keyof GameEventMap>(event: K, handler: (p: GameEventMap[K]) => void): void;
}
```

页面嵌入方式：`const game = new AngryBirdsGame(); game.mount(document.getElementById('game-root')); game.on('level.completed', saveProgress);`。

### 5.2 关键内部接口

```ts
interface IStorage { load(): Progress; save(p: Progress): void; clear(): void; }
interface IRenderer { init(canvas: HTMLCanvasElement): void; render(scene: SceneSnapshot): void; setLayers(...): void; }
interface IAudio { init(): void; play(name: SfxName): void; setMasterVolume(v: number): void; }

interface CollisionPair {
  bodyA: Matter.Body; bodyB: Matter.Body;
  relativeSpeed: number;      // px/s
  impulseMagnitude: number;   // kg·px/s = reducedMass × relativeSpeed
}
```

### 5.3 事件流示例（完整对局时序）

```
pointerdown(在锚点 60px 内)      → InputService → SlingshotController 进入 loaded
pointermove                    → 更新拖拽点 → TrajectoryPredictor 刷新轨迹
pointerup(|d|≥20)              → 发射：PhysicsService.addBody 初速 v0
                               → AudioService.whoosh
                               → EventBus.emit('bird.launched')
物理碰撞(collisionStart)        → PhysicsService → ObjectManager 伤害结算
  HP ≤ 0                       → destroy：粒子 + crack/pop + emit('object.destroyed'/'pig.destroyed')
                               → ScoringService 计分 → emit('score.changed')
黑鸟点击                       → BirdManager 技能 → 0.5s 后爆炸 → boom + 冲量作用
全部猪已摧毁                    → emit('level.completed') → StateMachine → result
```

---

## 6 关键算法与实现要点

### 6.1 弹道预测（见 3.2 伪代码）

解析式运动学（`v0` 由拖拽向量线性换算），与物理引擎同参数（g=1800 px/s²，dt=1/60），保证轨迹与实际落点偏差 ≤ 10 px（可对拍验证：模拟 50 次随机拖拽，预测落点与真实落点距离 P95 ≤ 10 px）。

### 6.2 伤害计算（见 3.5 公式）

碰撞事件内同步结算，事件处理耗时 P95 ≤ 0.3 ms（单帧最多结算 5 组碰撞）；结算幂等（同一 body 摧毁标志检查）。

### 6.3 关卡校验 `validateLevel(data: LevelData): string[]`

静态校验清单（错误返回可读原因，由 `LevelManager` 拒绝加载并 console.error）：

1. `id` 为 1~12 的整数且不重复
2. `birds` 长度 1~8，元素 ∈ 三种鸟
3. `objects` 长度 ≤ 80
4. 所有对象中心点 y 在 `[groundY-1000, groundY]` 范围内、x 在 `[0, world.width]` 内
5. 方块与方块、方块与猪的重叠面积 ≤ 各自面积 20%（防初始穿透）
6. 猪数量 ≥ 1
7. `stars` 满足 `one < two < three` 且 `one ≥ 10000`
8. 小鸟初始位置在弹弓锚点（仅加载第 1 只）

### 6.4 关卡测试难度保障

每关编写后运行自动化冒烟测试（Vitest + 无头物理模拟）：注入固定初速向量序列（3 组：直线、高抛、贴地），断言 ≥ 1 组在 30 s 模拟内摧毁全部猪且结算得分 ≥ 3 星阈值（按 3.6 计分）。不满足则该关阈值下调或结构调整，保证每关 3 星可达。

---

## 7 性能与质量指标

| 指标 | 目标值 | 测试方法 |
|---|---|---|
| 帧率 | 60 FPS（1080p，集成显卡） | Chrome Performance 面板采样 60 s，帧时间 P95 ≤ 16.7 ms |
| 物理步进 | 60 Hz 固定，子步进 ≤ 8 | 长按高负载关卡（第 12 关）模拟，无穿透 |
| 页面加载到首帧 | ≤ 2 s | Lighthouse / Performance 导航计时 |
| 关卡加载 | ≤ 500 ms | `startLevel` 到首帧渲染 |
| 单次输入响应 | ≤ 100 ms | 拖拽轨迹跟随、点击技能触发 |
| 内存 | 峰值 ≤ 150 MB | Chrome Memory 面板，连续 20 关 |
| 存档读写 | ≤ 5 ms | localStorage 单次读写计时 |
| 预测轨迹误差 | P95 ≤ 10 px | 6.1 对拍测试 |
| 初始化崩溃率 | 0（100 次冷启动无异常） | 自动化回归 |

**浏览器兼容**：Chrome ≥ 88、Edge ≥ 88、Firefox ≥ 88、Safari ≥ 15（Pointer Events + Web Audio + Canvas 2D 均支持），不支持环境显示静态提示页。

---

## 8 验收标准

### 8.1 功能验收

| 编号 | 验收项 | 通过条件 |
|---|---|---|
| A-01 | 弹弓玩法 | 拖拽→轨迹预测→发射全链路可用，力度/角度钳制生效，发射 ≤ 100 ms 响应 |
| A-02 | 物理破坏 | 3 材料方块均可被摧毁；伤害与撞击速度单调相关（对拍验证表 3.5 示例数值） |
| A-03 | 小鸟技能 | 黄鸟点击 3 倍速、黑鸟点击 0.5 s 爆炸（半径 80 px、伤害 200）均生效 |
| A-04 | 关卡流程 | 12 关可顺序游玩，胜利解锁下一关，失败可无限重试 |
| A-05 | 星级结算 | 阈值判断正确（3.6 规则），满分可拿 3 星 |
| A-06 | 本地存档 | 刷新页面后进度/星级/音量 100% 保留；损坏存档自动回退默认值不崩溃 |
| A-07 | 音效 | 7 类音效在对应事件触发，音量设置即时生效 |
| A-08 | 暂停 | 手动暂停与切 tab 自动暂停，恢复后物理/计时无跳变 |

### 8.2 性能验收

| 编号 | 验收项 | 通过条件 |
|---|---|---|
| B-01 | 帧时间 | 1080p 集成显卡连续 60 s，帧时间 P95 ≤ 16.7 ms |
| B-02 | 加载 | 页面加载到首帧 ≤ 2 s，关卡加载 ≤ 500 ms |
| B-03 | 内存 | 峰值 ≤ 150 MB，20 关连续游玩无泄漏（每关销毁后对象数归零） |
| B-04 | 物理稳定性 | 第 12 关（最多对象关）无刚体穿透/抖动 |

### 8.3 质量验收

| 编号 | 验收项 | 通过条件 |
|---|---|---|
| C-01 | 单元测试 | 伤害计算/星级/弹道/关卡校验/存档迁移 5 类纯逻辑单测覆盖率 ≥ 90%，全绿 |
| C-02 | 冒烟测试 | 每关 3 组固定初速模拟 ≥ 1 组 30 s 内通关且结算得分 ≥ 3 星阈值（6.4） |
| C-03 | 可玩性 | 10 人内测：12 关首通成功率 ≥ 60%，无玩家卡死反馈 |
| C-04 | 兼容性 | Chrome/Edge/Firefox/Safari 4 浏览器全功能通过 |

---

## 文档完成自检清单

| 检查项 | 结论 |
|---|---|
| 设计范围与裁剪边界明确 | 通过：§1.2 明确 12 关/3 鸟/3 建材/2 猪为范围，排行榜等明确裁剪 |
| 技术栈与选型理由完整 | 通过：§2.2 每项给出版本与理由 |
| 全部核心玩法有模块级设计 | 通过：§3 物理/弹弓/小鸟/关卡/破坏/计分/胜负/渲染/音频/存档 10 模块逐一定稿 |
| 数据结构与关卡格式可编码 | 通过：§4 给出完整 JSON 示例与 TS 类型 |
| 模块接口与事件契约明确 | 通过：§5 `IGame`/`IStorage`/`IRenderer`/`IAudio`/`GameEventMap` 全部类型化 |
| 关键算法给出公式或伪代码 | 通过：§6 弹道预测伪代码、伤害公式、关卡校验 8 项清单 |
| 性能指标全部量化 | 通过：§7 帧时间/加载/内存/误差等 9 项均有数值 |
| 验收标准可执行、可验证 | 通过：§8 功能 8 项 / 性能 4 项 / 质量 4 项，全部给出量化通过条件 |
| 无模糊词（合理/适当/较好/尽量/性能好/适当考虑） | 通过：全文复查未使用 |
| 与任务目标"开发一个愤怒小鸟游戏"对齐 | 通过：本设计可直接支撑编码落地，产出物为 `docs/design/solution-design.md` |
