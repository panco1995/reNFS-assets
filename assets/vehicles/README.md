# 车辆资产统一规范与五车审计对照

所属项目：**reNFS-assets** ｜ 适用目录：`assets/vehicles/<asset>/`

本文件是五台重建车辆（911 GT1、996 Turbo、F40、Model Y、桑塔纳 2003）的**跨车统一规范**与最近一次实测审计记录（2026-12-18，Blender 5.3.1 / macOS Apple M4）。各车细节仍以各自 `README.md` 与 `docs/` 为准。

---

## 1. 统一约定（五车全部遵守）

### 1.1 世界比例与坐标（五车一致）
- 单位：1 Blender unit = 1 米，`METRIC`，`scale_length = 1.0`；全部为**真实 1:1 比例**（按公开尺寸/参考赛车包围盒校准，非缩放模型）。
- 朝向：**+X = 车左（L），−X = 车右（R），−Y = 车头，+Z = 上**（Blender 标准正面朝 −Y）。
- 原点：世界 (0, 0, 0) 位于车长中部、**地面 Z = 0**；四轮落地，轮胎最低点 Z = 0.000（无陷地/悬空）。
- 宽不含后视镜时等于公开车宽；`README.md` 与 `docs/README_GAME_ASSET.md` 中的“总尺寸”均注明是否含后视镜/天线/尾翼。
- 不在资产间共用场景，每车独立 `.blend`；引擎侧统一按 1 unit = 1 m 导入。

### 1.2 目录骨架与命名
```
assets/vehicles/<asset>/
├── README.md                     一页索引与资产参数
├── source/<Car>.blend            主工程（含 STUDIO 与 4 机位）
├── source/scripts/               build_<car>.py 入口 + lib/studio/materials/body/details/wheels/interior 等模块
├── renders/00_contact_sheet.jpg  四视图联系表 3200×1676
├── renders/01..04_*.png          4 张 96-sample 验证渲染 1600×1000
├── renders/05_interior_driver_view.png  驾驶员视角渲染 1600×1000（机位见 assets/vehicles/interior_camera.json）
├── docs/README_GAME_ASSET.md     引擎接入说明 + 材质表 + 导出脚本
├── docs/PARTS_MANIFEST.md / .csv 逐对象零件清单
├── exports/README.md            导出产物说明（FBX/GLB 可随时重生成）
└── preview/                     调试小图（.gitignore 忽略，不入库）
```
- 源文件：`Porsche_911_GT1.blend`、`Porsche_996_Turbo.blend`、`Ferrari_F40.blend`、`Tesla_Model_Y.blend`、`Volkswagen_Santana_2003.blend`。
- 入口脚本：`build_gt1.py`、`build_996.py`、`build_f40.py`、`build_model_y.py`、`build_santana.py`；env 前缀分别为 `GT1_*`、`NFS996_*`、`F40_*`、`MY_*`、`SAN_*`（`*_STAGE=preview|full`、`*_RENDER=1`、`*_SAMPLES=96`）。
- 导出名：`GT1_game.fbx/glb`、`996_game.*`、`F40_game.*`、`ModelY_game.*`、`Santana_game.*`（`<asset>_game` 约定，GT1/996/F40/ModelY 沿用早期命名）。
- 驾驶员视角相机：五车推荐机位统一记录在 `assets/vehicles/interior_camera.json`（`eye`/`target`/`lens_mm`/FOV + 对焦点与方向盘轮毂参考，引擎可直接读取）；与各车 `renders/05_interior_driver_view.png` 一一对应。

### 1.3 场景与影棚（五车一致）
- 每车一个根集合（`GT1_Porsche_911`、`Porsche_996_Turbo`、`Ferrari_F40`、`Tesla_Model_Y`、`Santana_2003`）+ 功能子集合。
- 共同前缀：`01_Body_Shell`、`02_Glazing`、`03_Trim_And_Seals`、`04_*`、`05_Lighting`、`06_Mirrors`、`07_Wheels`（含 `Wheel_FL/FR/RL/RR` 四个子集合）、`08_Interior`、`09_Chassis_And_Undertray`。
- `STUDIO` 集合固定 **11 个对象**：`STUDIO_Cyclorama` + 6 盏柔光箱/灯条 + 4 个相机 `CAM_01_Front34`（85 mm）、`CAM_02_Rear34`（85 mm）、`CAM_03_SideOrtho`、`CAM_04_TopOrtho`。导出前必须删除/排除。
- 渲染：Cycles（Apple M4 走 Metal GPU），**96 samples + OIDN**，AgX Medium High Contrast，曝光 −0.05；渲染输出 1600×1000（侧/顶正交机位为 1800×760 / 1800×1000 并贴进 3200×1676 联系表）。
- 每车 `Body_Shell` 与 `Canopy_RoofAndPillars` 成对（2 件车身壳）；`09_Chassis_And_Undertray` 统一 11 件（底盘护板 + 左右纵梁 + 4 轮舱衬板 + 4 轮舱背板）。

### 1.4 轮组规范（五车一致）
- 每轮一个空物体 `Wheel_FL/FR/RL/RR_Root`（位于轮心，旋转/缩放为单位值）+ **14 个网格件**父级挂接；全车 4 轮共 56 网格 + 4 Empty。
- 标准 14 件命名：`Tire`、`SidewallBead_I`、`SidewallBead_O`、`RimBarrel`、`RimBarrel_Back`、`RimLip`、`Spokes`、`Hub`、`CenterCap`（空白无标）、`LugBolts`（5 颗）、`BrakeDisc`、`BrakeDisc_Drilled`、`BrakeHat`、`BrakeCaliper`。
- **唯一例外**：GT1 为赛车中心锁结构，`CenterLockNut` + `CenterLockCap` 替换 `CenterCap` + `LugBolts`（仍为 14 件）。
- 滚动自转绕 Root 局部 X 轴；`BrakeCaliper` 需拆出旋转子树（各车 `README_GAME_ASSET.md` 第 4 节均有说明）。

### 1.5 材质与无品牌标识
- 全部为程序化 Principled BSDF，无外部贴图、无外部库、无字体对象（`FONT = 0`）、无修改器、无 UV；每车额外 1 个 `Studio_Cyclorama` 仅属影棚，模型材质全部被使用。
- 共享材质词汇：`Trim_Black_Plastic`、`Intake_Dark`、`Rubber_Trim`、`Door_Seam`、`Glass_Windscreen`、`Glass_Tinted_Auto`、`Mirror_Glass`、`Headlight_*`、`TailLight_*`、`Tire_Rubber`、`Rim_*`、`Chrome_Polished`、`Brake_Disc_Steel`、`Brake_Hat`、`Brake_Caliper_*`、`Interior_*`；车漆按车命名：`Paint_RossoCorsa`（F40 红）、`Paint_SpeedYellow`（GT1 黄）、`Paint_LapisBlue_Metallic`（996 青金石蓝）、`Paint_MidnightSilver_Metallic`（Model Y 冷光银）、`Paint_MagicBlack_Metallic`（桑塔纳 魔力黑）。
- **无品牌标识强制约定**：无车标/徽标、无厂商/型号字样、无车牌文字、轮心盖空白、机盖/尾门光面；已写入每车 `README.md`、`docs/README_GAME_ASSET.md`、`docs/PARTS_MANIFEST.md`。
- 约 8 个材质带 Object 坐标程序化连线（车漆 Roughness/Normal、黑塑料 Roughness/Normal、刹车盘、底盘/轮胎/内饰凹凸）；导出前需扁平化或烘焙，见各车 `README_GAME_ASSET.md` 第 5.5 节。

### 1.6 导出规范（五车一致，均已实测）
1. 删除 `STUDIO`；
2. CURVE → MESH；
3. 全部对象 Apply Rotation & Scale（保留 Location，轮心不动）；
4. 如需贴图：Smart UV Project（angle_limit 1.15 rad，island_margin 0.02）；
5. 断开 Base Color / Roughness / Normal 程序化连线；
6. FBX（`object_types={'EMPTY','MESH'}`、`axis_forward='-Z'`、`axis_up='Y'`、`FBX_SCALE_ALL`）+ GLB（`export_yup=True`、`export_apply=True`、`export_materials='EXPORT'`）。
- 各车 `README_GAME_ASSET.md` 第 7.2 节脚本可一键重跑，FBX/GLB 实测大小与节点/材质/三角面数记录在 `exports/README.md` 与本文件第 2 节。

---

## 2. 五车审计对照（2026-12-18 实测）

| 资产 | 根集合 | 尺寸 宽×长×高（m） | 轴距（m） | 轮心高（m） | 零件（Mesh+Curve，另 4 Empty） | 三角面 Mesh → 曲线后 | GLB 三角面 | 模型材质 | 功能集合 | 导出实测（FBX / GLB / 耗时） |
|---|---|---|---|---|---|---|---|---|---|---|
| 911 GT1 | `GT1_Porsche_911` | 2.071 × 4.883 × 1.074（参考 1.075，高差 1 mm） | 2.625 | 0.331（前）/ 0.340（后） | 286（270+16） | 136,728 → 146,396 | 146,396 | 35 | 13 | 4.22 MB / 4.68 MB / ~1.2 s；290 节点 / 286 网格 / 4 BLEND / 0 警告 |
| 996 Turbo | `Porsche_996_Turbo` | 1.952 × 4.467 × 1.275（参考 1.951 × 4.436 × 1.276） | 2.360 | 0.315 | 294（273+21） | 150,446 → 161,554 | 161,554 | 33 | 13 | 4.69 MB / 5.3 MB / ~2.0 s；298 节点 / 294 网格 / 4 BLEND / 0 警告 |
| F40 | `Ferrari_F40` | 1.978 × 4.440 × 1.122（公开 1.972 × 4.358 × 1.124） | 2.450 | 0.322（前）/ 0.333（后） | 297（268+29） | 145,666 → 164,934 | 164,934 | 32 | 13 | 4.72 MB / 5.34 MB / ~1.9 s；301 节点 / 297 网格 / 4 BLEND / 0 警告 |
| Model Y | `Tesla_Model_Y` | 2.078 × 4.778 × 1.628（公开 1.921 × 4.750 × 1.624，宽不含后视镜） | 2.890 | 0.356 | 220（198+22） | 128,404 → 140,180 | 140,180 | 28 | 11 | 4.01 MB / 4.58 MB / 0.9 s；224 节点 / 220 网格 / 3 BLEND / 0 警告 |
| 桑塔纳 2003 | `Santana_2003` | 2.014 × 4.564 × 1.792（公开 1.710 × 4.546 × 1.427；宽含后视镜，高含车顶天线，车顶 1.427） | 2.548 | 0.295 | 259（237+22） | 127,882 → 141,330 | 141,330 | 34 | 11 | 4.00 MB / 4.57 MB / 1.1 s；263 节点 / 259 网格 / 3 BLEND / 0 警告 |

五车共同项实测：`METRIC / scale 1.0`；FONT = 0；libraries = 0；images = 1（仅内置 Render Result 缓存）；修改器 = 0；STUDIO = 11 对象；`Wheel_xx_Root` = 4 个；每轮 14 件；曲线对象 16–29 条（门缝、饰条、雨刷、灯圈等）。所有车 Blender 曲线转网格后与 GLB 三角化后三角面数完全一致，glTF 导出 0 警告。

---

## 3. 各车集合与零件差异

**完全同名的集合（五车）**：`01_Body_Shell`、`02_Glazing`、`03_Trim_And_Seals`、`05_Lighting`、`06_Mirrors`、`07_Wheels`（+ 4 个轮子集合）、`08_Interior`、`09_Chassis_And_Undertray`。

**有差异的集合**：

| 编号 | GT1 | 996 Turbo | F40 | Model Y | 桑塔纳 2003 |
|---|---|---|---|---|---|
| `04` | `04_Aero_And_Vents` | `04_Aero_And_Vents` | `04_Aero_And_Vents` | `04_Aero_And_Vents` | **`04_Exterior_Trim`** |
| `10` | `10_Exhaust` | `10_Exhaust` | `10_Exhaust` | `10_Rear_Bumper_And_Diffuser` | `10_Rear_Bumper_And_Diffuser` |
| `11` | `11_Rear_Wing` | `11_Rear_Wing` | `11_Rear_Wing` | `11_Front_Bumper_And_Lip` | `11_Front_Bumper_And_Lip` |
| `12` | `12_Front_Splitter_And_Intakes` | `12_Front_Bumper_And_Lip` | `12_Front_Bumper_And_Lip` | — | — |
| `13` | `13_Rear_Diffuser` | `13_Rear_Diffuser` | `13_Rear_Diffuser` | — | — |
| 根集合名 | **`GT1_Porsche_911`** | `Porsche_996_Turbo` | `Ferrari_F40` | `Tesla_Model_Y` | `Santana_2003` |

**零件密度（非固定定额，按车型特征）**：
- 零件总数 220–297，三角面 127.9k–150.4k（曲线转网格后 140.2k–164.9k），均落在“英雄车/展厅”量级；每车 4 轮合计 65.4k–80.8k 三角面（约占 45%–54%）。
- GT1/996/F40 因赛车尾翼、独立排气集合、尾扩散器多出 `10_Exhaust`/`11_Rear_Wing`/`13_Rear_Diffuser` 三组（13 个集合）；Model Y 与桑塔纳合并在 `10_Rear_Bumper_And_Diffuser`、`11_Front_Bumper_And_Lip`（11 个集合）。
- 内饰 58–98 件、后视镜 8–10 件、玻璃 4–6 件、灯组 18–42 件，按实车结构差异浮动；轮组 14 件/轮与底盘 11 件、车身壳 2 件为固定规格。
- 轮组：GT1 中心锁 2 件替换螺栓 2 件（仍 14 件/轮）；桑塔纳为钢圈 + 5 辐银轮盖；其余为合金轮辐造型。

---

## 4. 已知待办与文档缺口

- **轮舱背板重复面（五车已全部修复）**：GT1、996、F40 的 `WheelWell_Back_*` 原先为双面重复三角扇（每轮多 44 个三角面，四轮共 176 个），导出时 glTF 对 4 块背板报 “Mesh WheelWell_Back_* is not valid”，GLB 比 Blender 少 176 三角面。2026-12-18 三车均改为单面三角扇（材质默认 `use_backface_culling = False` 双面渲染）；现五车导出 0 警告、Blender 与 GLB 三角面一致。三角面变化：GT1 136,904→136,728，996 150,622→150,446，F40 145,842→145,666。
- GT1 原轮胎顶 `(0, R + 0.001)` 造成 −1 mm 陷地，已改为 `(0, R)`（轮心 = 滚动半径，胎面最低点 Z=0.000）；总高由 1.075 变为 1.074 m（距参考 1.075 差 1 mm）。996 与 F40 轮胎最低点实测同为 Z=0.000。
- 全部车型当前**无 UV / LOD / 骨骼动画 / 碰撞体**，导出脚本按需展 UV；程序化连线材质导出前需扁平化或烘焙。
- `shared/` 仍为预留（`shared/scripts`、`shared/conventions` 未启用）；五车脚本各自带一份 `lib.py`/`studio.py`/`materials.py`，未来可迁移到 `shared/scripts` 统一维护。

---

## 5. 文档索引

| 车辆 | 资产索引 | 引擎说明 | 零件清单 | 导出说明 |
|---|---|---|---|---|
| 911 GT1 | [`911_gt1/README.md`](911_gt1/README.md) | [`911_gt1/docs/README_GAME_ASSET.md`](911_gt1/docs/README_GAME_ASSET.md) | [`911_gt1/docs/PARTS_MANIFEST.md`](911_gt1/docs/PARTS_MANIFEST.md) | [`911_gt1/exports/README.md`](911_gt1/exports/README.md) |
| 996 Turbo | [`996_turbo/README.md`](996_turbo/README.md) | [`996_turbo/docs/README_GAME_ASSET.md`](996_turbo/docs/README_GAME_ASSET.md) | [`996_turbo/docs/PARTS_MANIFEST.md`](996_turbo/docs/PARTS_MANIFEST.md) | [`996_turbo/exports/README.md`](996_turbo/exports/README.md) |
| F40 | [`f40/README.md`](f40/README.md) | [`f40/docs/README_GAME_ASSET.md`](f40/docs/README_GAME_ASSET.md) | [`f40/docs/PARTS_MANIFEST.md`](f40/docs/PARTS_MANIFEST.md) | [`f40/exports/README.md`](f40/exports/README.md) |
| Model Y | [`tesla_model_y/README.md`](tesla_model_y/README.md) | [`tesla_model_y/docs/README_GAME_ASSET.md`](tesla_model_y/docs/README_GAME_ASSET.md) | [`tesla_model_y/docs/PARTS_MANIFEST.md`](tesla_model_y/docs/PARTS_MANIFEST.md) | [`tesla_model_y/exports/README.md`](tesla_model_y/exports/README.md) |
| 桑塔纳 2003 | [`santana_2003/README.md`](santana_2003/README.md) | [`santana_2003/docs/README_GAME_ASSET.md`](santana_2003/docs/README_GAME_ASSET.md) | [`santana_2003/docs/PARTS_MANIFEST.md`](santana_2003/docs/PARTS_MANIFEST.md) | [`santana_2003/exports/README.md`](santana_2003/exports/README.md) |
