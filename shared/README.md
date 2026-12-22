# shared — 跨资产共享资源

存放多个车辆/角色/地图资产复用的内容，避免在各资产脚本里复制粘贴：

- `scripts/`：共用建模工具（如 `lib.py` 的插值/网格/曲线/相机工具、`materials.py` 的通用材质、`studio.py` 的影棚配置、通用导出脚本）与跨资产工具（驾驶位人体工学）。
- `textures/`：共享贴图（如碳纤维、碳纤维法线、常用污渍/噪声遮罩）。
- `conventions/`：命名、单位、导出规范等约定文档（当前跨车统一规范暂存于 [`assets/vehicles/README.md`](../assets/vehicles/README.md)；待第二个资产类别需要共用时再迁移进来）。

使用方式：资产脚本把 `shared/scripts` 加入 `sys.path` 后按模块导入；第一次出现被第二个资产复用的代码时再迁移进来，避免过早抽象。

## 当前内容

### `scripts/` — 驾驶位人体工学工具（2026-12-22 起）

五车内饰原本没有人体工学联调（座椅够不着方向盘、头盔穿顶棚），这些脚本是修正与验收工具，车辆侧与角色侧共用同一套人体基准：

| 脚本 | 作用 | 用法 |
|---|---|---|
| `ergonomics.py` | 参考驾驶者模型（Dr_170 + 低矮车用短盔）、座舱几何类、座椅位姿求解器。**无 bpy 依赖**，可被普通脚本导入 | `import ergonomics as ERG` |
| `solve_cockpit_fit.py` | 读车辆 .blend，解算目标座椅位姿并打印 `SEAT_DY` / `SEAT_DZ` | `Blender -b --python shared/scripts/solve_cockpit_fit.py` |
| `solve_seat_frame.py` | 读车辆 .blend，解算靠背高度 / 中心与头枕沿倾轴偏移（座椅框架按参考驾驶者重做） | `Blender -b --python shared/scripts/solve_seat_frame.py` |
| `verify_cockpit_fit.py` | 读车辆 .blend，判定肩→腕可达性、头盔净空、**靠背/头枕与肩线·头心的对齐**、大腿与膝部余量，输出 PASS / FAIL | `Blender -b --python shared/scripts/verify_cockpit_fit.py` |
| `render_cockpit.py` | 按驾驶者眼位渲座舱视角 → `renders/05_interior_driver_view.png` | `Blender -b --python shared/scripts/render_cockpit.py -- --car 996_turbo` |
| `dump_cockpit_table.py` | 导出五车驾驶位几何表（角色资产 `poses.py` 的数据源） | `Blender -b --python shared/scripts/dump_cockpit_table.py` |

参考驾驶者的数值定义在 `ergonomics.py` 的 `DRIVER` 字典里，是车辆侧与角色侧的**唯一事实源**：改了它，五车驾驶位验收与角色的挂点计算会同步变化。

`911_gt1/source/scripts/` 中的 `lib.py`、`materials.py`、`studio.py` 仍是各自一份，尚未迁移（迁移会牵动五车的构建脚本，另行安排）。

### `scripts/` — 交付图工具

| 脚本 | 作用 | 用法 |
|---|---|---|
| `make_contact_sheet.py` | 把 01–04 四视图拼成 3200×1676 联系表 `renders/00_contact_sheet.jpg`（深色底 + 每格左上角标签） | `python3 shared/scripts/make_contact_sheet.py`（不带参数则处理五车） |

依赖 Pillow（仅该脚本需要，车辆资产本身不依赖）。

## 约定

当前跨车统一规范暂存于 [`assets/vehicles/README.md`](../assets/vehicles/README.md)，角色类规范见 [`assets/characters/README.md`](../assets/characters/README.md)。
