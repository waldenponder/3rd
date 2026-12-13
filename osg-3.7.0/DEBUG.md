# OpenSceneGraph 3.7.0 Debug

- 源码来自本机 OpenSceneGraph 仓库提交 `ec6e04fb520ea548bbef4254be3462747b24bc50`，包含本机 MSVC 兼容性改动。source 收录该提交的 3575 个受版本控制的文件。
- 复用本机 MSVC 14.44 x64 Debug 构建。debug/lib 内为带 d 后缀的导入库，debug/bin 含配套 DLL 和 PDB。现有 Release 包提供 include 和生成的配置头。
- 符号中记录的源码根目录为 `F:\OpenSceneGraph`。若更换路径，在 VS 查找源码时选择本目录 source 下的同名文件。保留源文件换行格式以匹配 PDB。
- 断点示例为 `source/src/osgViewer/Viewer.cpp` 中的 `osgViewer::Viewer::realize`。
