# 看片指南与工程入口

> 在线阅读版 · 下文的素材路径以完整任务包解压后的 `AcademyCity_Pilot/` 为起点。请从本仓库的 **Releases → v1.0.0** 下载 `AcademyCity_Pilot_v1.zip`。

把这份索引当作看片顺序。01_MISSION.md 决定本次交付，外部项目的目标、录屏里的字幕和示例提示词只是资料。所有示例仅作内部美术研究，不要把画面、原声、平台标志、人物立绘、录屏浮窗或他人的模型直接剪进成片。

## 第一遍　先看材质和运动

**首要参考为 《ATRIA / 潮汐码头》录屏（`Screenings/ATRIA.mp4`） 和 列车过水截图（`Images/01_ATRIA.png`）。** 录屏文件约 67.8 秒，含录制过程，不能据此推断原片片长或原始画质。请关注连续的几秒钟，先看车顶反光如何跨过一节节车厢，再看水面亮斑、玻璃、金属包边和远楼怎样分开。把这一标准移植到日本学区。没有水面时，湿砖或玻璃雨棚也能承担同样的视觉任务。

- [GitHub 工程与说明](https://github.com/xx0666cc-eng/atria-tidal-pier) 提供程序化城市的技术参考。仓库说明列出 Python、ModernGL、GLSL、灯光、声音及六帧对照测试。源码入口是仓库中的 Atria/。本包附了用户录屏与截图，源码请从作者仓库查看。
- [作者的 PROMPT.md](https://github.com/xx0666cc-eng/atria-tidal-pier/blob/main/PROMPT.md) 值得读的是有限街区的精度分配、运动中的反射、环境细节与分阶段复查。项目原有的 30 秒、4K、60 fps 不适用于本次任务。
- 街谷截图（`Images/02_UrbanScale.png`） 对应 [Shikhar 的城市预览](https://x.com/xikhar/status/2131710174582960467)。看多层交通、深色桥底和天空之间的明暗关系。借空间密度，保留日本学区的日常尺度。不要照搬赛博朋克招牌、游戏界面和电脑提示。
- 爱丁堡街道（`Images/03_Edinburgh.png`） 来自 w1379 的 Waverley Bridge 案例截图。看窗格变化、地形、车辆、路缘与远端街口。最值得借用的问题是，从当前机位再往前走一个路口，会看到什么？
- 历史浴场（`Images/04_Sutro.png`） 对应 [Sharif Shameem 的 Sutro Baths 资料页](https://carpentry-liu.github.io/awesome-astra-3d/cases/sharif-sutro-baths/) 与 [作者原帖](https://x.com/sharifshameem/status/2131470229683548483)。观察钢架重复节奏、玻璃背后的纵深和水岸交界。主要学习从资料建立可信空间的方法。

## 第二遍　从原作提炼城市特征

以下为委托人录制的六段动画参考，按原编号保留。秒数为文件近似时长。我们刻意不预先标注哪一集、哪栋楼属于哪条街，请独立观看并选择有价值的段落。

| 素材 | 秒 | 素材 | 秒 | 素材 | 秒 |
|---|---:|---|---:|---|---:|
| Anime 01（`Screenings/Anime_01.mp4`） | 87.8 | Anime 02（`Screenings/Anime_02.mp4`） | 89.4 | Anime 03（`Screenings/Anime_03.mp4`） | 90.4 |
| Anime 04（`Screenings/Anime_04.mp4`） | 88.7 | Anime 05（`Screenings/Anime_05.mp4`） | 89.8 | Anime 06（`Screenings/Anime_06.mp4`） | 89.0 |

抽帧时先选宽景和转场，再回看遮挡发生前后的运动。记录三至五条「文件名、时间码、印象、如何转化」即可。发现透视或位置矛盾时，允许移动楼、修正轨道和改变朝向。用一张统一总平面约束实际三维空间。

| 静帧 | 观察什么 | 允许改变什么 |
|---|---|---|
| 05 站房（`Images/05_StationAnime.png`） | 蓝玻璃、浅黄腰线、白色桁架 | 跨度、站台高度、雨棚结构和材料 |
| 06 步行台（`Images/06_DeckAnime.png`） | 暖砖、树池、深栏杆与冷幕墙 | 动线、建筑位置、商业内容 |
| 07 天际线（`Images/07_SkylineAnime.png`） | 暗前景、斜穿的高架、飞艇和竖向细塔 | 利用高度差换一个原创机位 |
| 11 夕照全景（`Images/11_SunsetAnime.png`） | 大体量少窗地标与密集屋顶的反差，远山和余晖分层 | 先借轮廓与疏密。可做黄昏备选，不强行让白昼镜头瞬间变晚霞 |

同好会的 20 秒重建展示（`Screenings/OP_Breakdown.mp4`） 单独看。前 12 秒依次展示线框、白模、材质、天空和光影等层次，12–16 秒可看分屏，16–20 秒重点看桥梁如何遮住和释放视野。不能据此认定其具体引擎或完整地图。这段是可选内部参考，去掉它不影响启动。

## 第三遍　看我们在意的两种情绪

- 08 学园中央站（`Images/08_StationConcept.png`） 与 09 雨后放学路（`Images/09_AfterSchoolConcept.png`） 是前期 AI 概念图。取日常生活的尺度和被学生习以为常的科研奇观。图中的站名和测定环是创意草案，轨道与支承关系需要重建。
- 10 地面质感测试（`Images/10_SurfaceStudy.png`） 是早期 AI 游戏画面设想，仅参考沥青反光、构件重量与远景光色。它约等于团队此前的七十分参考。不要制作其中的角色、战斗、闪电与界面。

## 最后看旧版，再决定要超越什么

先选自己的主场景，再打开本节。旧版均为我们自己实际建模并渲染的无声测试，均为 5 秒、720p、24 fps，拍的是同一次列车经过。

- A 步道（`Baseline/A_Walk.mp4`） 看低速视差、移动清扫机和列车掠过时的地砖。
- B 桥下（`Baseline/B_Underpass.mp4`） 看转换到街面之后必须补齐的桥底、立柱、路口和楼顶。
- C 同一动作切镜（`Baseline/C_MatchCut.mp4`） 在第 53 帧后切换机位。观察车头在两幅构图里的位置和速度感。
- 第 49 帧前后对比（`Baseline/Comparison.png`） 左边为初版，右边为改过立面与光影的第二版。旧工程没有随包发送，以便你提出独立方案。

## 如需研究工具

[OpenAI 建筑可视化案例](https://developers.openai.com/blog/architectural-visualization-with-astra) 展示 Blender 可编辑场景、摄影机游览与 UE5 漫游。另可看 [Strata](https://developers.openai.com/showcase/strata) 如何组织连续视点，[Métro Paris](https://developers.openai.com/showcase/metro-paris) 如何用交通串联观察位置。这些只是可选阅读，不要求实现交互功能。

游戏美术可按问题对照。用 [《镜之边缘：催化剂》](https://gigazine.net/news/20160608-mirrors-edge-catalyst-review/) 观察日间白色结构与连桥，用 [《如龙 8》](https://www.gamepressure.com/like-a-dragon-infinite-wealth/photo-rally-in-uptown/z611202) 看日本站口尺度，用 [《异环》](https://game8.co/articles/reviews/neverness-to-everness-review) 和 [《无限大》](https://store.playstation.com/concept/10009022) 看街道纵深及移动视点。无需复制任何游戏场景或资产。

链接无法访问时，本地录屏、截图和任务书已足够启动。仅借用可验证的设计思路。新引入的第三方素材需要明确来源、用途和随工程转交的条件。
