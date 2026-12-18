# reNFS-assets

reNFS 系列游戏资源仓库：存放从零重建的可编辑 3D 游戏资源工程（Blender 源文件 + 脚本 + 文档 + 游戏导出产物）。当前包含一台车，目录约定按「可扩展为多车 + 地图」的方式组织。

## 目录结构

```
reNFS-assets/
├── README.md                 # 本文件：仓库总览与目录规范
├── .gitignore
├── reference/                # 原始参考数据（只读，不修改、不导入成品）
│   ├── gt1/                  #   911 GT1 参考（LOD1 轮廓/尺寸测量用）
│   └── 996/                  #   996 参考（当前任务未使用）
├── assets/                   # 所有可交付的游戏资源工程
│   ├── vehicles/             #   车辆
│   │   └── 911_gt1/          #     保时捷 911 GT1（白色赛车版，无品牌标识）
│   └── maps/                 #   地图（当前为空，规范见 assets/maps/README.md）
└── shared/                   # 跨资产复用的脚本库、材质、贴图与约定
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
| 资产目录 | 小写蛇形，车辆 `<厂商>_<型号>[_<版本>]`，地图 `<地名>_<特征>` | `911_gt1`、`alpine_pass` |
| 源文件 | 保留可读名称 | `source/Porsche_911_GT1.blend` |
| 脚本 | 入口脚本 `build_*.py`，其余模块化 | `source/scripts/build_gt1.py` |
| 导出产物 | `<asset>_game.fbx` / `<asset>_game.glb` | `exports/GT1_game.fbx` |
| 渲染图 | 两位序号 + 视角 | `renders/01_front_three_quarter.png` |
| 对象/节点 | 英文语义前缀，轮组用 `Root` 空物体作枢轴 | `Wheel_FL_Root`、`Wheel_FL_Tire` |
| 参考数据 | 原始目录名置于 `reference/` 下，保持只读 | `reference/gt1/geometry.obj` |

## 当前资产

| 资产 | 路径 | 状态 | 关键参数 |
|---|---|---|---|
| 911 GT1（NFS5 白色赛车版，无标识） | `assets/vehicles/911_gt1/` | 建模/材质/渲染/文档完成；游戏导出流程已实测 | 2.071 × 4.883 × 1.075 m，286 零件，270 Mesh，136,904 三角面（+16 曲线 ≈ 146,396） |

## 新增一个资源（标准流程）

1. 参考素材放 `reference/<source>/`，只读、不直接进成品。
2. 用统一骨架创建 `assets/<category>/<asset_name>/`，把源 `.blend` 与脚本放 `source/`。
3. 入口脚本内路径相对脚本自身解析（`ASSET_DIR = 上两级`），产物分别写入 `source/`、`renders/`、`docs/`、`exports/`、`preview/`。
4. 文档至少包含：`README.md`（索引）、`docs/README_GAME_ASSET.md`（引擎接入说明）、零件清单 `PARTS_MANIFEST.md` + `parts_manifest.csv`。
5. 导出游戏资产到 `exports/`，并在文档里记录实测结果（三角面、材质数、文件大小、引擎导入要点）。
6. 跨资产复用的函数/材质放 `shared/`，在资产脚本里引用，不复制粘贴。

## 工作约定

- **不自动执行 git commit / git add**：改完留在工作区，由审阅后手动提交。
- 不读取未明确指定的参考目录（例如当前任务的 `reference/996` 不使用）。
- 运行环境：Blender 5.3.1（`/Applications/Blender.app/Contents/MacOS/Blender`），Cycles Metal GPU。
