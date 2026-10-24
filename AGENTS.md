# AGENTS.md — VariousClutter

给在本仓库工作的 AI 编码代理（以及新人）的须知。

## 项目是什么

**VariousClutter** 是一个 Minecraft **Slimefun4 附属插件**（作者 balugaq），运行在 Paper 服务端上。提供一批"杂项"内容：

| 物品 | 类 | 说明 |
|---|---|---|
| 奇异的传送门框架 | `implementation/slimefun/items/PortalFrame` | 搭建不规则下界传送门 |
| 伪装板 ×N | `implementation/slimefun/tools/CamouflagePlate` | 按所有可用方块材质批量注册，基于 BlockDisplay 实体伪装 |
| 无限方块 / 无限方块破坏器 | `InfiniteBlock` / `InfiniteBlockBreaker` | OP 专用，右键设置方块类型，破坏器用于拆除 |
| Slimefun 方块恢复器 | `SlimefunBlockRestorer` | OP 专用，修复丢失方块类型的 Slimefun 方块 |
| 还原剂 | `ReducingAgent` | 还原物品 |
| 踩踏式发电机 | `machines/PressureGenerator` | 踩踏产生能源 |

## 技术栈与构建

- Java **20**，Maven，`maven-shade-plugin` 打 fat jar（输出在 `target/`）。
- 依赖（均为 `provided`，不打入 jar）：`paper-api 1.21.1`、`Slimefun4 2024.3`（jitpack）、`GuizhanLibPlugin 1.7.6`（汉化库）、Lombok。
- 构建命令：`mvn clean package`（pom 的 defaultGoal 就是它）。
- 源码编码 UTF-8；资源目录启用了 filtering（`.zip` 除外）。

## 目录结构

```
src/main/java/com/balugaq/variousclutter/
├── VariousClutter.java          # 主类，继承 BasePlugin；常驻任务也在这里
├── api/
│   ├── display/                 # BlockDisplay/ItemDisplay/TextDisplay 的模型构建器
│   ├── plugin/BasePlugin.java   # 插件基类
│   └── slimefun/                # AbstractItem / AbstractMachine / AbstractTool 等抽象
├── core/
│   ├── listeners/               # 事件监听器
│   └── managers/                # ConfigManager、ListenerManager
├── implementation/
│   ├── VariousClutterSetup.java # 物品/分组注册入口（setupGroups + setupItems）
│   └── slimefun/items/          # 具体物品实现
└── utils/                       # Debug、ItemFilter、KeyUtil、ReflectionUtil 等
src/main/resources/              # plugin.yml、config.yml
```

## 约定与注意点

1. **物品 ID 命名**：统一 `VARIOUS_CLUTTER_<名称>_<材质>` 大写下划线格式（如 `VARIOUS_CLUTTER_CAMOUFLAGE_PLATE_STONE`）。伪装板按材质遍历 `Material.values()` 批量注册，单个失败只记日志不中断。
2. **并发**：主类的 `camouflagePlates`（Set）与 `infiniteBlocks`（Map）会被定时任务和事件线程同时访问，读写必须放在 `synchronized` 块内，且先在块外收集失效项、块内删除——改这段代码时保持这个模式。
3. **常驻任务**：伪装板巡检每 60 tick、无限方块回滚每 1 tick。回滚任务通过 Slimefun 的 `StorageCacheUtils` 判断方块归属，别绕过它直接查。
4. **config.yml**：`debug` 开关控制 `Debug.debug()` 输出；`allow-all-types-camouflage-plate` 默认 false（放开全部伪装板材质不安全）。
5. **已知 TODO**：主类 `onDisable()` 尚未实现监听器/物品注销逻辑——改动关闭逻辑时留意这里。
6. **注释与文案**：代码注释用英文，游戏内物品名/描述用中文（Lore 带颜色代码）。
7. **Git 边界**：代理不 commit、不 push、不改历史，把工作区留到可验收状态即可。

## 验收

- 改动后跑 `mvn clean package`，编译零错误、jar 产出正常才算完成。
- 涉及运行时行为（监听器、定时任务）的改动，静态检查通过后仍需服务端实测，不能只看编译结果。
