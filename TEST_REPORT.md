# 《烬城突围 / Ember Citadel》 v0.2 测试与构建报告

- **日期**：2026-12-30 (UTC+8)
- **项目目录**：`/workspace/ember-citadel-3d-v2`

## 1. Blender 4.3.2 资产导出验证

| 模型文件 | 体积 | 顶点数 | 三角面数 | glTF 2.0 校验 |
| :--- | ---: | ---: | ---: | :--- |
| `hero.glb` | 232.9 KB | 4,778 | 6,420 | PASS |
| `enemy_stalker.glb` | 142.6 KB | 2,802 | 3,936 | PASS |
| `enemy_acolyte.glb` | 136.3 KB | 2,855 | 3,764 | PASS |
| `enemy_charger.glb` | 107.8 KB | 2,438 | 2,956 | PASS |
| `boss_warden.glb` | 236.3 KB | 4,622 | 6,160 | PASS |
| `pillar.glb` | 67.1 KB | 1,452 | 1,840 | PASS |
| `brazier.glb` | 85.7 KB | 1,554 | 2,044 | PASS |
| `portal.glb` | 121.4 KB | 2,764 | 3,192 | PASS |
| `urn.glb` | 48.7 KB | 1,088 | 1,400 | PASS |
| **合计** | **1,178.7 KB (1.15 MB)** | **24,353** | **31,712** | **9/9 PASS (< 2.5 MB 预算)** |

## 2. Vitest 单元测试结果

执行命令：`npx vitest run`

- `tests/touch-controller.test.ts` — 2 passed
- `tests/combat.test.ts` — 5 passed
- `tests/rng-levelgen.test.ts` — 4 passed
- `tests/enemies-boss.test.ts` — 3 passed
- `tests/relics-restart.test.ts` — 3 passed
- `tests/polish.test.ts` — 6 passed
- `tests/chain-detonation-and-v2.test.ts` — 8 passed（涵盖 Room 1 5 怪配置、击杀留烬印、冲刺穿印引爆与 100ms 多米诺连锁、冲刺冷却返还、技能起手烙印、5 件连锁遗物叠加与保底抽取、150ms 输入缓冲、攻击后摇冲刺取消、重启清空状态、9 个 GLB 二进制头与体积校验）

**总计：7/7 测试文件通过，31/31 用例通过（0 失败）。**

## 3. TypeScript & Vite 生产构建结果

执行命令：`npm run build` (`tsc --noEmit && vite build`)

- **退出码**：`0`（0 TypeScript 错误，0 构建警告）
- **产物清单**：
  - `dist/index.html` — 7.68 kB (gzip: 2.53 kB)
  - `dist/assets/index-D5MHU-BT.css` — 10.66 kB (gzip: 3.05 kB)
  - `dist/assets/index-Nn8NmDbj.js` — 133.12 kB (gzip: 41.59 kB)
  - `dist/assets/three-DV8hp1N-.js` — 544.24 kB (gzip: 137.31 kB)
  - `dist/assets/models/*.glb` — 9 个 Blender 4.3.2 原创模型（1.15 MB）
