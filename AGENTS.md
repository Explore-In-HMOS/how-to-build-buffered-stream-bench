# How to Build Buffered Stream Bench

HarmonyOS smart watch codelab ("Collections Core Methods Lab") for the ArkTS container library. Despite the repository name, it has nothing to do with streams: the home list opens one page per container (Queue, Deque, Stack, ArrayList, LinkedList + List, HashSet, LightWeightSet, TreeSet, LightWeightMap, TreeMap, PlainArray, `collections.BitVector`), each with compact Add/Peek/Remove/Has/Get/Reset style buttons, a contents preview and an inline result line. A seeded "checkpoint board" service shows the same containers used together in a small domain model. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (`@Provide('pathStack')`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkTS (`Queue`, `Deque`, `Stack`, `ArrayList`, `LinkedList`, `List`, `HashSet`, `LightWeightSet`, `TreeSet`, `LightWeightMap`, `TreeMap`, `PlainArray`, `collections.BitVector`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Home: seed summary, one button per container page, "Reset Seed Data", route builder |
| `entry/src/main/ets/pages/*Page.ets` | One page per container; each owns its own container instance and resets it on `aboutToAppear` |
| `entry/src/main/ets/pages/Workflow.ets` | Queue/Deque/Stack/ArrayList/LinkedList/List used together on the checkpoint board; pushes `Registry` |
| `entry/src/main/ets/pages/Registry.ets` | Sets, maps, PlainArray and BitVector used together on the checkpoint board |
| `entry/src/main/ets/services/CheckpointBoardService.ets` | Singleton `checkpointBoardService`: holds every container, `reseed()`, snapshots, method notes, `revision` counter |
| `entry/src/main/ets/data/CheckpointSeedData.ets` | `createCheckpointSeed()`: checkpoint items (CP-101 ...), slots, zones, tags |
| `entry/src/main/ets/models/CheckpointModels.ets` | `CheckpointItem`, `CheckpointSeed`, `ShiftSummary`, `WorkflowSnapshot`, `RegistrySnapshot` |
| `entry/src/main/ets/components/StatCard.ets` | Title/value card |

## Gotchas

- `Workflow` and `Registry` are registered in the route builder, but no button on the home page pushes `Workflow`, so neither page is reachable in the running app.
- The service is a plain class, not observed state. Pages bump a local `@State refreshToken` from `getRevision()` after each call to force a rebuild; keep that pattern when adding actions.
- Container calls are wrapped in `try/catch` and errors go to the result line; keep that, since several containers throw on empty access.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
