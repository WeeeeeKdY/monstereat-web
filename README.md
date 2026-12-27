# 贪吃小怪物 · 网页版（离线复刻）

浏览器直接玩：`index.html`（GitHub Pages 根目录）。

- 需要 WebGL2 的桌面浏览器（Chrome / Safari / Edge）。**首次打开要加载约 110 MB 资源包**，等几秒到十几秒。
- 主菜单可以切换角色，三个模式：竞技 / 休闲 / **幸存者**（拼图大地图 + 小怪 + 多武器 + 升级三选一）。
- 操作：左下虚拟摇杆移动；技能按钮在右下；电脑上也能用 WASD / 方向键 + J 咬击。

## 改数值不用重打包

玩法数值全在 `StreamingAssets/survivor_config.json`（明文，带 `_字段` 注释说明每个字段）。

- **改了本地的**：改完直接把新的 `survivor_config.json` 提交到这个仓库的同名路径。
- **直接在 GitHub 网页上改**：点开 `StreamingAssets/survivor_config.json` → 编辑 → 提交，等 Pages 重新部署（约 1 分钟）。
- 然后**刷新页面**就生效：脚本拉配置时带 `?v=<时间戳>`，不会被浏览器缓存卡住。

字段速查（完整说明看文件里的 `_字段`）：

| 想调什么 | 字段 |
| --- | --- |
| 地图放大几倍 | `world.scale` |
| 拼哪几张岛 / 岛间海缝 / 出岛行为 | `world.maps`、`world.gap`、`world.exitMode` |
| 玩家血量 / 护甲格数 / 移速倍率 | `player.maxHp`、`player.hpPips`、`player.moveSpeed` |
| 每级经验 | `player.expPerLevel` |
| 小怪血量（按阶段 / 按怪物） | `stages`、`enemyHpByMonster`、`enemyHp` |
| 小怪数量 / 间隔 / 体型 / 伤害 | `spawn.*` |
| **小怪攻击范围** | `spawn.minionBiteRange`（1 = 只有它的碰撞体大小，0 = 原版动画嘴尖） |
| 时间（0 = 无限） | `time.limitSeconds` |
| 武器伤害 / 冷却 / 解锁等级 | `weapons[]` |
| 升级三选一 | `levelUp` |

## 这个仓库是什么

Unity 工程的 WebGL 打包产物，由本地上传。修改请改上面说的 `survivor_config.json`；其它文件是编译产物，不要手改。
