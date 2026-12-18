# exports — 游戏导出产物

本目录存放从 `source/Tesla_Model_Y.blend` 导出的引擎用文件，可由 `docs/README_GAME_ASSET.md` 第 7.2 节脚本一键重新生成（已实测约 0.9 s）：

- `ModelY_game.fbx`：给 Unity / Unreal 的 FBX（实测约 4.0 MB）
- `ModelY_game.glb`：给 Godot 4 等 glTF 管线的 GLB（实测约 4.6 MB，224 节点 / 220 网格 / 28 材质 / 140,180 三角面，透明材质自动 BLEND）
- 如后续做贴图烘焙，2K 图集也放这里

导出前脚本会自动完成：删除 `STUDIO` 影棚、22 个 Curve 转 Mesh、应用旋转/缩放（保留轮心枢轴）、Smart UV Project、8 个程序化材质节点扁平化。详细说明见 `docs/README_GAME_ASSET.md`。

> 模型无任何品牌标识/文字（无车标、无 TESLA / Model Y 字样、轮心盖空白、无车牌文字）。
