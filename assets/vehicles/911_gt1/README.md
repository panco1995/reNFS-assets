# 911 GT1（速度黄，NFS5 赛车版参考，无品牌标识）

所属项目：**reNFS-assets**（车辆资产）

保时捷 911 GT1 的从零重建版本：程序化网格 + 程序化 PBR 材质，Blender 5.3 可编辑工程。已移除全部品牌标识（车头无盾徽、前风挡遮阳条纯黑无字、尾翼碳纤维面平整无字）。车漆采用保时捷赛车「速度黄」（Speed Yellow）——原白色在无拉花前提下过于素净，速度黄最能衬托 GT1 的碳纤维前唇/侧裙/尾翼与宽体轮拱；建模阶段曾用 `reference/gt1` 做 LOD1 轮廓/尺寸测量（参考数据已移出仓库，重建不依赖）。

## 资产参数

| 项目 | 数值 |
|---|---|
| 尺寸（宽 × 长 × 高） | 2.071 × 4.883 × 1.074 m（Z 朝上，−Y 为车头，四轮落地 Z=0；参考包围盒 2.071 × 4.883 × 1.075 m，高度差 1 mm） |
| 轴距 / 轮心 | 2.625 m；前轴 Y=−1.280（轮心高 0.331），后轴 Y=+1.345（轮心高 0.340） |
| 零件数 | 286（270 Mesh + 16 Curve），另有 4 个轮组 Empty 枢轴 |
| 三角面 | 136,728（270 个 Mesh）；16 个 Curve 转网格后全车 146,396 |
| 材质 | 35 个程序化 PBR 材质，无外部贴图/库依赖 |
| 配色 | 速度黄 `Paint_SpeedYellow`（清漆层 1.0，roughness 0.20）+ 碳纤维前唇/侧裙/尾翼/百叶 + 银轮辋 |
| 集合 | 13 个功能集合（车身、玻璃、饰条、空气动力、灯组、后视镜、轮组×4、内饰、底盘、排气、尾翼、前唇、扩散器）+ `STUDIO` 影棚 |
| UV | 暂未生成（进引擎要烘焙时按文档第 5.4 节展 UV） |
| 参考使用 | 建模阶段曾用 `reference/gt1` 做 LOD1 轮廓/尺寸测量（参考数据已移出仓库，重建不依赖）；未使用 `reference/996` |

## 目录内容

| 路径 | 内容 |
|---|---|
| `source/Porsche_911_GT1.blend` | 主工程（含影棚与 4 机位） |
| `source/scripts/` | 全部建模脚本（`build_gt1.py` 为入口） |
| `renders/` | 4 张 96-sample 验证渲染 + 四视图联系表 |
| `docs/README_GAME_ASSET.md` | 游戏接入说明：导出前处理、材质对照表、导出脚本、Unity/Unreal/Godot 速查、LOD 建议 |
| `docs/PARTS_MANIFEST.md` / `docs/parts_manifest.csv` | 逐对象零件清单 |
| `exports/` | 游戏导出产物（FBX / GLB / 贴图），初始为空，可随时重新生成 |

## 常用命令

完整重建（约 60 s，含 4 张渲染）：

```bash
cd /Users/tm00013/cars/assets/vehicles/911_gt1
GT1_STAGE=full GT1_RENDER=1 GT1_SAMPLES=96 \
  /Applications/Blender.app/Contents/MacOS/Blender -b --python source/scripts/build_gt1.py
```

只重建 `.blend` 与清单（约 1 s）：

```bash
cd /Users/tm00013/cars/assets/vehicles/911_gt1
GT1_STAGE=full /Applications/Blender.app/Contents/MacOS/Blender -b --python source/scripts/build_gt1.py
```

游戏导出（删影棚 / 曲线转网格 / 应用变换 / 展 UV / 材质扁平化 / 导出 FBX+GLB）的完整脚本见 `docs/README_GAME_ASSET.md` 第 7.2 节。
