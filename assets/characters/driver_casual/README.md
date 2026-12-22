# 驾驶员 · 便装 + 头盔（Driver_Casual）

车内驾驶员角色资产：静态驾驶坐姿，全盔头盔 + 便装上衣，五车通用，1–2 万三角面，不带骨骼。

> **状态：设计评审中** —— 尚未开始建模。完整方案见 [`docs/DESIGN.md`](docs/DESIGN.md)，角色类统一规范见 [`../README.md`](../README.md)。

---

## 关键参数

| 项 | 值 |
|---|---|
| 技术形态 | 静态网格，无骨骼、无动画、无蒙皮 |
| 形象 | 全盔头盔 + 深色面罩 + 深灰连帽卫衣 + 黑手套 + 深色长裤 |
| 人体基准 | 175 cm 驾乘者（肩→腕 0.60 m，H→肩 0.55 m，H→头心 0.78 m） |
| 三角面 | 目标 16.9k，上限 20k（11 个网格对象） |
| 材质 | 6 个程序化 Principled，无贴图、无字体、无修改器、无 UV |
| 适配 | 五车通用，挂点规范 + 逐车适配表（`poses.py`） |
| 无品牌标识 | 头盔、上衣、手套均无 logo / 字标 / 贴花 |

## 目录

```
driver_casual/
├── DESIGN.md                设计方案（建模前先评审这份）
├── source/                  Driver_Casual.blend + scripts/（待建）
├── renders/                 四视图联系表 + 五车座舱视角验证图（待建）
├── docs/DESIGN.md           设计方案全文
├── docs/ANCHOR_SPEC.md      挂点规范（待建）
├── docs/README_GAME_ASSET.md 引擎接入说明（待建）
├── exports/                 Driver_Casual_game.fbx / .glb（待建）
└── preview/                 调试图（不入库）
```

## 已知阻塞项

五台车现有内饰的「座椅 ↔ 方向盘」距离普遍超出人体臂长（GT1 超 0.33 m，Model Y 超 0.48 m），需先做车辆侧几何修正，详见 `docs/DESIGN.md` 第 3 节。

## 命令（待脚本落地后可用）

```bash
# 预览
/Applications/Blender.app/Contents/MacOS/Blender -b --python source/scripts/build_driver.py   # DRIVER_STAGE=preview
# 完整构建 + 渲染 + 导出
/Applications/Blender.app/Contents/MacOS/Blender -b --python source/scripts/build_driver.py   # DRIVER_STAGE=full DRIVER_RENDER=1
# 装车验证（把角色放进某台车渲染座舱视角）
/Applications/Blender.app/Contents/MacOS/Blender -b --python source/scripts/place_driver.py -- --car 911_gt1
```
