# OCCT 7.5.3p5 Debug

- 源码取自 OCCT V7_5_3p5，提交 `8c2c22ef597faea0298aec8fb50240f452a824d6`。
- source 是该标签的完整归档。debug/lib 含 12 个导入库，debug/bin 含对应的 DLL 和 PDB。SDK 根目录的 include、bin、lib 由现有 Release 包提供。
- 使用 MSVC 14.38 x64、/MDd、/Z7、/Od、/RTC1、lld-link /DEBUG 构建，目标为 TKBO、TKPrim、TKMesh 及依赖，不依赖 TBB。
- PDB 记录的源码根目录为 `D:\workspace\3rd\occt-7.5.3p5\source`。若更换路径，在 VS 查找源码时选择本目录 source 下的同名文件。
- 断点示例为 `source/src/BRepMesh/BRepMesh_IncrementalMesh.cxx` 中的 `Perform`。
