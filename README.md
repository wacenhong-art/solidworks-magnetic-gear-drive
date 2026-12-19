# 磁力齿轮传动机构

SolidWorks 机械设计工程。机构利用磁铁在主动圆盘与从动圆盘之间传递转动，产生类似大小齿轮配对的传动效果。

从 [DCA-01.SLDASM](DCA-01.SLDASM) 打开总装。下载时请保留目录结构及原文件名，便于 SolidWorks 查找装配引用。

## 传动原理

```mermaid
flowchart LR
    A["主动圆盘"] --> B["磁力耦合"] --> C["从动圆盘"]
    classDef disk fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef coupling fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    class A,C disk
    class B coupling
```

## 工程文件

| 文件 | 内容 |
| --- | --- |
| [DCA-01.SLDASM](DCA-01.SLDASM) | 整机总装 |
| [主动圆盘装配.SLDASM](主动圆盘装配.SLDASM)、[从动圆盘装配.SLDASM](从动圆盘装配.SLDASM) | 两个圆盘子装配 |
| `*.SLDPRT` | 圆盘、磁铁、轴、轴承座、底板、滑轨、手轮等零件模型 |
| `*.SLDDRW` | 主动圆盘、螺纹细杆及右边手轮的工程图 |

传动示意按设计用途绘制。本次归档未在 SolidWorks 中重建装配或测量实际传动比。
