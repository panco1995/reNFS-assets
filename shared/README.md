# shared — 跨资产共享资源

存放多个车辆/地图资产复用的内容，避免在各资产脚本里复制粘贴：

- `scripts/`：共用建模工具（如 `lib.py` 的插值/网格/曲线/相机工具、`materials.py` 的通用材质、`studio.py` 的影棚配置、通用导出脚本）。
- `textures/`：共享贴图（如碳纤维、碳纤维法线、常用污渍/噪声遮罩）。
- `conventions/`：命名、单位、导出规范等约定文档（当前跨车统一规范暂存于 [`assets/vehicles/README.md`](../assets/vehicles/README.md)；待第二个资产类别需要共用时再迁移进来）。

使用方式：资产脚本把 `shared/scripts` 加入 `sys.path` 后按模块导入；第一次出现被第二个资产复用的代码时再迁移进来，避免过早抽象。

当前状态：预留。`911_gt1/source/scripts/` 中的 `lib.py`、`materials.py`、`studio.py` 是第一批候选共享模块。
