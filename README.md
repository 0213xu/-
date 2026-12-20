# CAD 与室内设计项目清单

这些项目可按具体任务选择。需要二维可编辑图纸时，先考虑 LibreCAD；需要自动生成或批量修改 DXF 时，可结合 ezdxf。

| 项目 | 主要用途 | 适合的任务 |
| --- | --- | --- |
| [LibreCAD](https://github.com/LibreCAD/LibreCAD) | 二维 CAD | 户型平面图、尺寸标注、施工平面图 |
| [ezdxf](https://github.com/mozman/ezdxf) | 使用 Python 创建和修改 DXF | 自动出图、批量修改图纸 |
| [FreeCAD](https://github.com/FreeCAD/FreeCAD) | 参数化三维建模 | 定制家具、精确构件、建筑相关三维模型 |
| [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell) | IFC 建筑模型工具，包含 Bonsai | BIM 模型处理与协作 |
| [OpenSCAD](https://github.com/openscad/openscad) | 用脚本生成三维实体 | 重复构件、定制零件 |

## 室内空间布置

[Sweet Home 3D](https://www.sweethome3d.com/download/) 适合画户型、摆放家具和预览三维效果。它的官方源码通过 SourceForge 提供；GitHub 上的 [Sweet Home 3D 仓库](https://github.com/ptfz108/SweetHome3D) 标为非官方镜像。

## 快速选择

- 平面图或施工图：LibreCAD；需要按规则批量出图时结合 ezdxf。
- 家具或精确三维构件：FreeCAD；规则化零件也可考虑 OpenSCAD。
- IFC / BIM 项目：IfcOpenShell。
- 家具布置与室内三维预览：Sweet Home 3D。
