# Potassium（钾）

> 钠（Sodium）优化渲染，锂（Lithium）优化逻辑，钾（Potassium）补齐剩下的空白。
>
> 命名沿袭 CaffeineMC 的碱金属家族：**Na（11）→ Li（3）→ K（19）**。

适用于 **Minecraft 1.21.11（Fabric）** 的轻量性能优化模组，定位是钠 / 锂 / Iris 的**互补品**——不重复它们已覆盖的大项，专攻被忽略的细枝末节。
[模组纯AI编写]
---

## 优化内容

| 功能 | 说明 | 与三大模组的关系 |
|---|---|---|
| 粒子距离裁剪 | 超过配置距离（默认 40 格）的粒子不再生成 | 钠只管区块渲染，不碰粒子实体，互补 |
| 雨雪粒子降密 | 雨点 / 雪花按倍率（默认 0.65）概率丢弃 | Iris 在 shader 侧渲染雨幕，此处在 CPU 侧减负，互补 |
| 经验球合并节流 | 每 N 刻把玩家附近密集经验球合并，单轮有上限 | 纯服务端逻辑，锂不含此项，互补 |
| 生物 AI 跳刻 | 周围无玩家时，远处生物每 N 刻才跑一次 AI | **自动模式下检测到锂会关闭**，避免重复优化 |

## 自动模式（默认）

启动时自动探测已安装的模组并调整档位：

- 检测到 **锂** → 关闭「生物 AI 跳刻」（锂的 AI 优化更全面，且避免影响刷怪塔）
- 粒子裁剪与天气降密对钠 / Iris 始终互补，保持启用
- 启动日志会打印最终档位，例如：
  `[Potassium] auto-profile: lithium detected -> AI culling OFF, particles ON, weather thinning ON, xp merge ON [sodium] [iris]`

## 配置文件

`config/potassium.properties`，首次启动自动生成。

```properties
mode=auto                    # auto = 自动探测 / manual = 手动逐项
particleCulling=true         # 粒子距离裁剪
particleMaxDistance=40.0     # 粒子最大可见距离（格）
weatherParticleThinning=true # 雨雪粒子降密
weatherDensityMultiplier=0.65
xpMergeThrottling=true       # 经验球合并节流
xpMergeCheckInterval=20      # 每 N 刻检查一次
entityAiCulling=true         # 生物 AI 跳刻（auto 模式下锂在场时自动关闭）
entityAiMaxDistance=48.0
entityAiSkipDivisor=2        # 超距离后每 N 刻跑 1 次
debugLog=false
```

## 构建

需要 **JDK 21**。

```bash
./gradlew build
# 产物：build/libs/potassium-1.0.0.jar
```

无 wrapper 环境可用全局 Gradle（本项目在 **Gradle 9.5** + **Loom 1.17.21** 下验证通过）。

## 版本要求

| 组件 | 版本 |
|---|---|
| Minecraft | 1.21.11 |
| Fabric Loader | ≥ 0.20.1 |
| Fabric API | ≥ 0.139.5（0.141.6 已验证） |
| Java | ≥ 21 |

## 开发说明

- 编译使用 Yarn 映射 `1.21.11+build.6`
- Mixin 配置 `defaultRequire: 0`：注入目标若因版本变动失效，只输出警告、不会崩溃游戏
- 所有 Mixin 注入点均已用重映射后的 Minecraft jar 通过 `javap` 核对
  

## 许可证

MIT
