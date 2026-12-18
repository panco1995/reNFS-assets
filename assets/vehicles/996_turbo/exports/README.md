# exports — 游戏导出产物

本目录存放从 `source/Porsche_996_Turbo.blend` 导出的引擎用文件，可由 `docs/README_GAME_ASSET.md` 第 7.2 节脚本一键重新生成（已实测约 2.0 s）：

- `996_game.fbx`：给 Unity / Unreal 的 FBX（实测约 4.7 MB）
- `996_game.glb`：给 Godot 4 等 glTF 管线的 GLB（实测约 5.3 MB，298 节点 / 294 网格 / 33 材质 / 161,554 三角面，透明材质自动 BLEND，0 警告）
- 如后续做贴图烘焙，2K 图集也放这里

导出前脚本会自动完成：删除 `STUDIO` 影棚、21 个 Curve 转 Mesh、应用旋转/缩放（保留轮心枢轴）、Smart UV Project、8 个程序化材质节点扁平化。详细说明见 `docs/README_GAME_ASSET.md`。
