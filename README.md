# Potassium

>中文(README.zh-CN.md)
>English(README.md)

> Sodium optimizes rendering. Lithium optimizes logic. Potassium fills in the gaps.
>
> Named after the alkali metal family from CaffeineMC: **Na (11) → Li (3) → K (19)**.

A lightweight performance mod for **Minecraft 1.21.11 (Fabric)**, designed as a **complement** to Sodium / Lithium / Iris — it does not re-implement what they already cover, and instead targets the overlooked details.

---

## Features

| Feature | Description | Relation to the big three |
|---|---|---|
| Particle distance culling | Particles beyond the configured distance (default 40 blocks) are not spawned | Sodium only touches chunk rendering, never particle entities — complementary |
| Weather particle thinning | Rain / snowflakes are probabilistically dropped at the configured rate (default 0.65) | Iris renders rain via shaders; this cuts CPU load — complementary |
| XP orb merge throttling | Periodically merges clustered XP orbs near players, with a per-pass cap | Pure server-side logic, not included in Lithium — complementary |
| Mob AI tick skipping | When no players are nearby, distant mobs run AI only once every N ticks | **Auto-disabled when Lithium is detected**, to avoid duplicated optimization |

## Auto Mode (default)

On startup, Potassium detects installed mods and adjusts its profile:

- **Lithium detected** → mob AI tick skipping is turned **OFF** (Lithium's AI optimizations are more thorough, and this avoids breaking mob farms)
- Particle culling and weather thinning remain **ON**, as they are complementary to Sodium / Iris
- The final profile is printed to the log, e.g.:
  `[Potassium] auto-profile: lithium detected -> AI culling OFF, particles ON, weather thinning ON, xp merge ON [sodium] [iris]`

## Configuration

Generated automatically on first launch at `config/potassium.properties`.

```properties
mode=auto                    # auto = detect installed mods / manual = per-feature control
particleCulling=true         # particle distance culling
particleMaxDistance=40.0     # max visible particle distance (blocks)
weatherParticleThinning=true # rain/snow particle thinning
weatherDensityMultiplier=0.65
xpMergeThrottling=true       # XP orb merge throttling
xpMergeCheckInterval=20      # check every N ticks
entityAiCulling=true         # mob AI tick skipping (auto-disabled when Lithium is present)
entityAiMaxDistance=48.0
entityAiSkipDivisor=2        # run AI once every N ticks beyond the distance
debugLog=false
```

## Building

Requires **JDK 21**.

```bash
./gradlew build
# Output: build/libs/potassium-1.0.0.jar
```

Without a wrapper, a global Gradle works too (this project was verified with **Gradle 9.5** + **Loom 1.17.21**).

## Requirements

| Component | Version |
|---|---|
| Minecraft | 1.21.11 |
| Fabric Loader | ≥ 0.20.1 |
| Fabric API | ≥ 0.139.5 (0.141.6 verified) |
| Java | ≥ 21 |

## Development Notes

- Compiled against Yarn mappings `1.21.11+build.6`
- Mixin configs use `defaultRequire: 0` — if an injection target disappears in a future version, it only logs a warning instead of crashing the game
- All mixin injection points were verified with `javap` against the remapped Minecraft jar

## Compatibility

Works alongside Sodium, Lithium, and Iris. Tested for compile-time compatibility with:

- Sodium 0.8.14 / 0.8.15-beta.2
- Lithium 0.21.4
- Iris 1.10.8

## License

MIT
