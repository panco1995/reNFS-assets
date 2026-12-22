# 角色资产统一规范

所属项目：**reNFS-assets** ｜ 适用目录：`assets/characters/<asset>/`

本文件是角色类资产的**统一约定**。与车辆类的规范见 [`assets/vehicles/README.md`](../vehicles/README.md)；两者的坐标系、单位、导出参数、材质原则完全一致，角色资产可以直接放进车辆场景。

---

## 1. 通用约定（继承车辆类）

### 1.1 世界比例与坐标
- 单位：1 Blender unit = 1 米，`METRIC`，`scale_length = 1.0`，**真实 1:1 比例**。
- 朝向：**+X = 车左（L），−X = 车右（R），−Y = 车头，+Z = 上**。
- 角色自身**正面朝 −Y**（与驾驶员视线一致），+X 为角色左侧。
- 角色单独成资产时不使用车辆原点；**装车时由车辆侧挂点决定最终位置**。

### 1.2 目录骨架与命名
```
assets/characters/<asset>/
├── README.md                     一页索引与资产参数
├── source/<Character>.blend      主工程（含 STUDIO 与机位）
├── source/scripts/               build_<char>.py 入口 + lib/ materials/ studio/ body/ arms/ 等模块
├── renders/00_contact_sheet.jpg  四视图联系表
├── renders/01..0N_*.png          验证渲染 1600×1000
├── docs/DESIGN.md                设计方案（建模前先评审）
├── docs/README_GAME_ASSET.md     引擎接入说明 + 材质表 + 导出脚本
├── docs/PARTS_MANIFEST.md / .csv 逐对象零件清单
├── exports/README.md             导出产物说明
└── preview/                      调试小图（.gitignore 忽略）
```
- 入口脚本 `build_<char>.py`，环境变量前缀 `<PREFIX>_STAGE=preview|full`、`<PREFIX>_RENDER=1`、`<PREFIX>_SAMPLES=96`。
- 对象名用英文语义前缀：部件大写 + `_` + 部位，如 `Helmet_Shell`、`UpperArm_L`、`Glove_R`；左右用 `_L` / `_R`（+X 为 L）。
- 角色根用空物体 `Driver_Root`（或 `<Asset>_Root`），挂在所有部件之上。

### 1.3 材质与无品牌标识
- 全部程序化 Principled BSDF，无外部贴图、无字体对象（`FONT = 0`）、无修改器、无 UV（导出时按需展 UV）。
- **无品牌标识强制约定**（沿用车类铁律）：头盔、上衣、手套不得出现任何 logo、字标、品牌色块撞色、花纹文字；参考图里的贴图/徽标一律不导入。
- 材质名带前缀避免跨资产冲突：`Helmet_*`、`Cloth_*`、`Skin_*`、`Glove_*`。

### 1.4 影棚与渲染
- 每个角色资产一个根集合 + `STUDIO` 集合（cyclorama + 柔光箱 + 机位），导出前删除。
- Cycles（Apple M4 走 Metal GPU），**96 samples + OIDN**，AgX Medium High Contrast，曝光 −0.05，输出 1600×1000。
- 角色资产的机位与车辆不同：四视图用正面 34°/背面 34°/正侧/正交顶 + 一张**座舱装车视角**验证图。

### 1.5 导出规范
1. 删除 `STUDIO`；2. CURVE → MESH；3. Apply Rotation & Scale；4. 需要贴图时 Smart UV Project；5. 断开 Base Color / Roughness / Normal 程序化连线；
6. FBX（`object_types={'EMPTY','MESH'}`、`axis_forward='-Z'`、`axis_up='Y'`、`FBX_SCALE_ALL`）+ GLB（`export_yup=True`、`export_apply=True`、`export_materials='EXPORT'`）。

---

## 2. 角色资产的特殊约定：挂点（Anchor）

角色是"装到车里"的资产，**位置由车辆决定，不由角色自身决定**。因此每个角色资产必须：

1. 在根节点下定义一组空物体作为**挂点语义**，并写进 `docs/ANCHOR_SPEC.md`；
2. 空物体命名统一 `Anchor_<语义>`，随角色一起导出（FBX/GLB 保留 EMPTY 节点）；
3. 挂点坐标是**角色局部空间**的值，引擎侧用车辆侧同名挂点对齐；
4. 角色姿态若依赖具体车型（如手握方向盘），必须在 `docs/ANCHOR_SPEC.md` 给出**逐车适配表**，并说明姿态是怎么算出来的（脚本参数 / 烘焙结果）。

当前资产：

| 角色 | 路径 | 状态 | 说明 |
|---|---|---|---|
| 驾驶员（便装 + 头盔） | [`driver_casual/`](driver_casual/) | 设计评审中 | 静态坐姿，五车通用挂点，详见 [`driver_casual/docs/DESIGN.md`](driver_casual/docs/DESIGN.md) |
