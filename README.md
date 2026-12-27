# VariousClutter

VariousClutter 是一个 [Slimefun4](https://github.com/SlimefunGuguProject/Slimefun4) 附属插件，提供一批「杂项」物品与工具：奇异的传送门框架、按方块材质批量注册的伪装板、OP 专用的无限方块 / 破坏器 / 方块恢复器、还原剂，以及踩踏式发电机。

## 前置

- Java 21+
- Paper 服务端（`plugin.yml` 的 `api-version: 1.20`，编译目标为 Paper API 1.21.1）
- [Slimefun4](https://github.com/SlimefunGuguProject/Slimefun4)（`plugin.yml` 中声明为硬依赖）
- [GuizhanLibPlugin](https://github.com/balugaq/GuizhanLibPlugin)：代码直接调用其 `ItemStackHelper` 获取物品显示名，运行期实际也需要安装（`plugin.yml` 目前只声明了 `depend: [ Slimefun ]`）

## 物品

全部物品挂在 Slimefun 的「Various Clutter」分类（`various_clutter_main`）下，分为「杂项」与「伪装板」两个子分类：

| 物品 | Slimefun ID | 说明 |
| --- | --- | --- |
| 奇异的传送门框架 | `VARIOUS_CLUTTER_PORTAL_FRAME` | 魔法工作台合成，用于搭建不规则形状的下界传送门 |
| 伪装板（按材质批量注册） | `VARIOUS_CLUTTER_CAMOUFLAGE_PLATE_<材质名>` | 魔法工作台合成，基于 BlockDisplay 实体伪装成对应方块；非法/敏感材质会被 `ItemFilter` 过滤 |
| 无限方块 | `VARIOUS_CLUTTER_INFINITE_BLOCK` | 仅 OP 可用；手持物品右键可设置该方块显示的方块类型 |
| 无限方块破坏器 | `VARIOUS_CLUTTER_INFINITE_BLOCK_BREAKER` | 仅 OP 可用；拆除无限方块并回滚其替换的方块 |
| Slimefun 方块恢复器 | `VARIOUS_CLUTTER_SLIMEFUN_BLOCK_RESTORER` | 仅 OP 可用；修复丢失方块类型的 Slimefun 方块 |
| 还原剂 | `VARIOUS_CLUTTER_REDUCING_AGENT` | 还原物品 |
| 踩踏式发电机 | `VARIOUS_CLUTTER_PRESSURE_GENERATOR` | 强化合成台合成，玩家踩踏踏板产生能源 |

## 配置

`plugins/VariousClutter/config.yml`（缺失的键会在启动时按默认值补齐，已有值不覆盖）：

```yaml
auto-update: true                       # 预留键，当前代码未读取
debug: false                            # 输出调试日志（Debug.debug）
allow-all-types-camouflage-plate: false # 放开全部伪装板材质（默认关闭，全部放开不安全）
```

## 构建

```bash
./gradlew clean build
```

产物位于 `build/libs/VariousClutter-<version>.jar`（Shadow 打出的 fat jar）。版本由 `gradle.properties` 的 `version` 字段统一管理，并通过 `processResources` 注入 `plugin.yml` 的 `${version}` 占位符；依赖坐标集中在 `gradle/libs.versions.toml`。

- 编译目标：Java 21（`options.release = 21`，JDK 21 及更高版本 JDK 均可编译）
- 依赖均为 `compileOnly`（由服务端插件提供），不打入产物
- 构建脚本已移除 `repo.metamechanists.org` 等未使用或已下线的仓库，只保留 Maven Central、Paper 与 JitPack

### 依赖变更（Maven → Gradle 迁移时）

| 依赖 | 原版本 | 现版本 | 说明 |
| --- | --- | --- | --- |
| Lombok | 1.18.34 | 1.18.48 | 旧版注解处理器在 JDK 26 上初始化失败；代码无需改动 |
| Paper API | 1.21.1 | 1.21.1 | 不变 |
| Slimefun4 | 2024.3 | 2024.3 | 不变（JitPack） |
| GuizhanLibPlugin | 1.7.6 | 1.7.6 | 不变（Maven Central） |

## 兼容性

CI（`.github/workflows/test-compatibility.yml`）会在 Paper `1.20.1` 与 `26.2` 上启动服务端并检查插件能否正常启用；构建使用 JDK 21。

## 反馈

问题与建议：<https://github.com/balugaq/VariousClutter/issues>

## 许可

见 [LICENSE](LICENSE)（MIT）。
