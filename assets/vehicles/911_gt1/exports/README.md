# exports — 游戏导出产物

本目录存放从 `source/Porsche_911_GT1.blend` 导出的引擎用文件，可由 `docs/README_GAME_ASSET.md` 第 7.2 节脚本一键重新生成（约 1.3 s）：

- `GT1_game.fbx`：给 Unity / Unreal 的 FBX（约 4.2 MB）
- `GT1_game.glb`：给 Godot 4 等 glTF 管线的 GLB（约 4.7 MB，透明材质自动 BLEND）
- 如后续做贴图烘焙，2K 图集也放这里

导出前脚本会自动完成：删除 `STUDIO` 影棚、16 个 Curve 转 Mesh、应用旋转/缩放（保留轮心枢轴）、Smart UV Project、材质程序化节点扁平化。详细说明见 `docs/README_GAME_ASSET.md`。
