# 第三阶段 · 北連絡橋街景精修

**[下载完整任务包](https://github.com/WiDeCourage/academy-city/releases/download/v1.2.0/AcademyCity_NorthLink_v3.zip)** · [启动提示词](00_START.txt) · [版本页](https://github.com/WiDeCourage/academy-city/releases/tag/v1.2.0) · [项目首页](../README.md)

沿用第二阶段的 Blender 工程和原相机，保留约 10 秒的无人运镜。先看两座桥同时出现的那一帧。即使画面中没有学生，能不能从楼梯和门厅看出放学后怎么走？

| 原作录屏 · 27.87 秒 | NorthLink 试拍 · 5.54 秒 |
| --- | --- |
| [![近处深色中层楼和街角长窗后方露出玻璃塔与风机](Frames/01_Anime_27.87.png)](Frames/01_Anime_27.87.png) | [![从街面望向北連絡橋、第二座天桥和远处塔群](Frames/02_NorthLink_05.54.png)](Frames/02_NorthLink_05.54.png) |
| 看前排屋顶与后排塔楼怎样错开，让风机露在天空里。 | 保留双桥、绿底桥牌和风机，先试着让一栋楼退后，露出侧墙和第二排建筑。 |

## 三个机位

解压后打开 `NorthLink_03/01_COMPARE.pdf`。下面的编号对应包内 `Frames/` 里的原图，原作时间沿用[第二阶段](../Street_Study/README.md)的录屏时间。

| 试拍时刻 | 对照图 | 先检查什么 |
| --- | --- | --- |
| 5.54 秒 | 01、02 | 能否分清前排楼顶、后排高塔和楼缝里的风机？ |
| 开场 | 03、04 | 横桥接上沿街步道后，从地面能看见通往圆角楼二层的转角吗？ |
| 末帧 · 9.96 秒 | 05、06、07 | 透过第二座桥，能不能沿着路缘看出下个街口的方向？ |

先试渲这三个机位，再精修 5.54 秒和末帧。用同机位新旧对照检查改动，最后渲染全片。保留清扫机器人和风机的运动，全程无人出镜。

## 文件与校验

下载版本页中的 `AcademyCity_NorthLink_v3.zip`。完整包共 9 个文件，含提示词、三页对照 PDF 和七张 PNG。仓库提供两张在线预览和[解压文件校验清单](MANIFEST.sha256)。GitHub 自动生成的源代码包不含全部参考。继续制作需使用本地第二阶段工程，包内不含 Blender 工程或试拍视频。

**AcademyCity_NorthLink_v3.zip · SHA-256**

```text
54fe04b5c15e2e9d8a07ab5a1343fd1b47c87768aad98ae710e9796ef97d67d9
```

原作截图仅用于视觉研究。成片请使用自行搭建的三维场景渲染。
