# reNFS-assets

reNFS 系列游戏资源仓库：存放从零重建的可编辑 3D 游戏资源工程（Blender 源文件 + 脚本 + 文档 + 游戏导出产物）。当前包含五台车，以及一套车内驾驶员角色（设计中），目录约定按「可扩展为多车 + 角色 + 地图」的方式组织。

## 目录结构

```
reNFS-assets/
├── README.md                 # 本文件：仓库总览与目录规范
├── .gitignore
├── assets/                   # 所有可交付的游戏资源工程
│   ├── vehicles/             #   车辆（跨车统一规范与审计见 vehicles/README.md）
│   │   ├── README.md         #     跨车统一规范 + 五车实测审计（先读这个）
│   │   ├── 911_gt1/          #     保时捷 911 GT1（速度黄，无品牌标识）
│   │   ├── 996_turbo/        #     保时捷 996 Turbo（青金石蓝，无品牌标识）
│   │   ├── f40/              #     法拉利 F40（1987 红色，无品牌标识；无原模型参考套件）
│   │   ├── tesla_model_y/    #     特斯拉 Model Y（2020 冷光银，无品牌标识；无原模型参考套件）
│   │   └── santana_2003/     #     大众桑塔纳 2003（魔力黑，无品牌标识；无原模型参考套件）
│   ├── characters/           #   角色（统一规范与挂点约定见 characters/README.md）
│   │   ├── README.md         #     角色类统一规范 + 挂点（Anchor）约定
│   │   └── driver_casual/    #     车内驾驶员（便装 + 头盔，设计评审中）
│   └── maps/                 #   地图（当前为空，规范见 assets/maps/README.md）
└── shared/                   # 跨资产复用的脚本库、材质、贴图与约定
    └── scripts/              #   驾驶位人体工学工具（ergonomics.py + 五个脚本，见 shared/README.md）
```

每个资产目录使用统一骨架：

```
assets/<category>/<asset_name>/
├── README.md        # 一页索引：资产概况、关键参数、命令、文档入口
├── source/          # 可编辑源文件（.blend）+ 生成脚本 scripts/
├── renders/         # 验证渲染图（命名 00_…、01_…、02_…）
├── docs/            # 说明文档与清单（游戏使用说明、PARTS_MANIFEST、CSV）
├── exports/         # 游戏用导出产物（FBX / GLB / 烘焙贴图），可重新生成
└── preview/         # 临时预览/调试图（.gitignore 忽略，不提交）
```

## 命名约定

| 项目 | 约定 | 示例 |
|---|---|---|
| 资产目录 | 小写蛇形，车辆 `<厂商>_<型号>[_<版本>]`（单车型无版本可省略型号前缀），地图 `<地名>_<特征>` | `911_gt1`、`996_turbo`、`f40`、`tesla_model_y`、`santana_2003`、`alpine_pass` |
| 源文件 | 保留可读名称 | `source/Porsche_911_GT1.blend`、`source/Porsche_996_Turbo.blend`、`source/Ferrari_F40.blend`、`source/Tesla_Model_Y.blend`、`source/Volkswagen_Santana_2003.blend` |
| 脚本 | 入口脚本 `build_*.py`，其余模块化 | `source/scripts/build_gt1.py`、`source/scripts/build_996.py`、`source/scripts/build_f40.py`、`source/scripts/build_model_y.py`、`source/scripts/build_santana.py` |
| 导出产物 | `<asset>_game.fbx` / `<asset>_game.glb` | `exports/GT1_game.fbx`、`exports/996_game.fbx`、`exports/F40_game.fbx`、`exports/ModelY_game.fbx`、`exports/Santana_game.fbx` |
| 渲染图 | 两位序号 + 视角 | `renders/01_front_three_quarter.png` |
| 对象/节点 | 英文语义前缀，轮组用 `Root` 空物体作枢轴 | `Wheel_FL_Root`、`Wheel_FL_Tire` |

## 当前资产

跨车统一规范（世界比例/坐标轴、目录骨架、影棚与机位、轮组与零件约定、材质与无品牌标识、导出规范）与五车实测审计对照表见 **[`assets/vehicles/README.md`](assets/vehicles/README.md)**。

| 资产 | 路径 | 状态 | 关键参数 |
|---|---|---|---|
| 911 GT1（NFS5 赛车版 · 速度黄，无标识） | `assets/vehicles/911_gt1/` | 建模/材质/渲染/文档完成；游戏导出流程已实测；**温室已抬高 0.25 m 以容纳驾驶员** | 2.071 × 4.883 × 1.271 m（比 NFS5 参考 1.075 高 0.196 m），286 零件，270 Mesh，136,760 三角面（+16 曲线后 146,428） |
| 996 Turbo（NFS5 宽体版 · 青金石蓝，无标识） | `assets/vehicles/996_turbo/` | 建模/材质/渲染/文档完成；游戏导出流程已实测 | 1.952 × 4.467 × 1.275 m，294 零件，273 Mesh + 21 Curve，150,446 三角面（转曲线后 161,554） |
| 法拉利 F40（1987 红色，无标识） | `assets/vehicles/f40/` | 建模/材质/渲染/文档完成；游戏导出流程已实测（按公开尺寸校准，无原模型参考套件） | 1.978 × 4.440 × 1.227 m（公开 1.972 × 4.358 × 1.124，温室顶棚抬高 0.105 m），297 零件，268 Mesh + 29 Curve，145,666 三角面（转曲线后 164,934） |
| 特斯拉 Model Y（2020 冷光银，无标识） | `assets/vehicles/tesla_model_y/` | 建模/材质/渲染/文档完成；游戏导出流程已实测（按公开尺寸校准，无原模型参考套件） | 2.078 × 4.778 × 1.628 m（公开 1.921 × 4.750 × 1.624，宽不含后视镜），220 零件，198 Mesh + 22 Curve，128,404 三角面（转曲线后 140,180） |
| 大众桑塔纳 2003（普桑 · 魔力黑，无标识） | `assets/vehicles/santana_2003/` | 建模/材质/渲染/文档完成；游戏导出流程已实测（按公开尺寸校准，无原模型参考套件） | 2.014 × 4.564 × 1.792 m（公开 1.710 × 4.546 × 1.427，宽不含后视镜、高含车顶天线），259 零件，237 Mesh + 22 Curve，127,882 三角面（转曲线后 141,330） |
| 车内驾驶员（便装 + 头盔，无标识） | `assets/characters/driver_casual/` | 设计评审中，尚未建模 | 静态坐姿不带骨骼；头盔 + 便装上衣；五车通用挂点；目标 1.7 万三角面；方案见 [`assets/characters/driver_casual/docs/DESIGN.md`](assets/characters/driver_casual/docs/DESIGN.md) |

## 新增一个资源（标准流程）

1. 参考素材只用于建模阶段的轮廓/尺寸测量，放本机目录即可、不提交进仓库，也不直接导入成品。
2. 用统一骨架创建 `assets/<category>/<asset_name>/`，把源 `.blend` 与脚本放 `source/`。
3. 入口脚本内路径相对脚本自身解析（`ASSET_DIR = 上两级`），产物分别写入 `source/`、`renders/`、`docs/`、`exports/`、`preview/`。
4. 文档至少包含：`README.md`（索引）、`docs/README_GAME_ASSET.md`（引擎接入说明）、零件清单 `PARTS_MANIFEST.md` + `parts_manifest.csv`。
5. 导出游戏资产到 `exports/`，并在文档里记录实测结果（三角面、材质数、文件大小、引擎导入要点）。
6. 跨资产复用的函数/材质放 `shared/`，在资产脚本里引用，不复制粘贴。
7. 车辆重建必须遵守下方「车辆通用约定」：**不带任何品牌 logo/标识**。
8. 车辆的比例/坐标/影棚/轮组/材质/导出须对齐 `assets/vehicles/README.md` 的跨车统一规范；新增或修改车辆后同步更新该文档的审计表。

## 车辆通用约定

- **重建车辆不带品牌 logo/标识**（强制）：所有从零重建的车辆默认**不建模任何品牌标识**——车头/轮心无盾徽或车标、车身无厂商/型号/版本字样（如 PORSCHE、911、Turbo 等）、无车牌文字、无贴花/赞助商文字；参考数据里的贴图、徽标、字标不导入成品。
- 无 logo 约定必须写进该资产的 `README.md`、`docs/README_GAME_ASSET.md` 与 `docs/PARTS_MANIFEST.md`（并在零件清单里明确「无文字对象 / 空白盖 / 空白车牌位置」）。
- 外观标识位置用无字几何或纯色/纯碳纤维表面替代（如纯黑遮阳条、纯碳尾翼面、空白合金中心盖、光面引擎盖）。

## 工作约定

- **不自动执行 git commit / git add**：改完留在工作区，由审阅后手动提交。
- **驾驶位必须过人体工学验收**：驾驶位座椅位置按参考驾驶者（`shared/scripts/ergonomics.py` 的 Dr_170 + 低矮车用短盔）解算，验收口径为肩→腕 ≤ 0.58 m（臂长硬上限 0.60）、头盔顶→顶棚 ≥ 0.03 m、靠背上沿落在肩线 +0～0.15 m 且头枕中心落在头心下方 ≤ 0.06 m。改内饰后跑 `shared/scripts/verify_cockpit_fit.py`，座舱视角用 `shared/scripts/render_cockpit.py` 重渲。
- 成品不直接导入任何参考 OBJ/MTL/贴图；参考数据仅用于 LOD1 非 damaged 网格的轮廓/尺寸/部件位置测量；无原模型参考套件的新车型（如 F40、Model Y、桑塔纳 2003）仅按公开尺寸数据校准比例，程序化从零建模。
- `reference/` 原始参考数据（原 41 MB / 424 文件，GT1 与 996 的 NFS5 参考套件）已于 2026-12-18 移出仓库：所有资产的重建脚本与成品均不依赖它，需要查阅时可从提交 `c00cfec` 取回。
- 运行环境：Blender 5.3.1（`/Applications/Blender.app/Contents/MacOS/Blender`），Cycles Metal GPU。
