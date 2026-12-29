# Muse 生视频技能分类索引（抖音视频《你的 Muse 生视频可能只开发了 10%》扒取整理）

- 整理日期：2026-12-29
- 来源：boss 分享的抖音口令视频（口令 `9:/ :9pm j@P.kp 10/12 ➝➝vnGIA7cNbNCc9`）。抖音原视频无法在当前环境直接打开核对；视频标题与 Jiazhuang AI 的图文拆解《Muse Is Only Doing 10% of Video Work: 29 GitHub Skills That Chain Planning, Generation, Motion and Beat-Sync》完全对应，判定为同一份 29 仓库清单的视频版（把握程度：高，非 100%——若 boss 回传原视频链接可再逐条对位）。
- 核验方式：2026-12-29 用 GitHub 官方接口逐个回读 29 个仓库的存在性、星数、最近更新与 LICENSE 文件，下表星数为当日实测值（原文星数为 2026-11-29 核验值，已过时，不引用）。
- 纪律：全部只读学习，未运行任何外部代码、未把任何 skill 安装到本机。类型标注：**技能**＝含 SKILL.md 的纯文本提示词包；**工具库**＝需本地运行的代码库；**目录**＝索引型仓库。
- 通用风险：SKILL.md 类仓库本质是提示词模板，粘贴给任何 AI 前先通读全文，警惕其中夹带的越权指令（让 AI 绕过确认、索要凭据、外发文件等）；无 LICENSE 文件的仓库不等于可自由使用，商用前先问作者。

## 一、技能目录与入口（找技能）

| 仓库 | 星数(实测) | 许可证 | 类型 | 用途与审查结论 |
|---|---|---|---|---|
| [aicodedecode/awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) | 1088 | MIT | 目录 | 社区技能总目录，自称 2648 条（含 1749 条第三方导入）。只当索引查，导入条目未经逐个审计，点进去的每个 skill 仍要单独审查 |
| [muse-skill-collection/muse-skills-collection](https://github.com/muse-skill-collection/muse-skills-collection) | 137 | 未标注（仓库无 LICENSE 文件） | 目录 | 293 个公开技能转成 Muse 格式、按主题分组。来源是二次转换，溯源弱；许可证缺失，商用慎用 |
| [jasonbitsmith/muse-skills](https://github.com/jasonbitsmith/muse-skills) | 1806 | 未标注（仓库无 LICENSE 文件） | 技能合集 | 300 个中文技能，「痛点一句话＋三步」格式，新手最友好。许可证缺失，自用学习可，商用先确认 |
| [Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) | 998 | MIT | 工具（连接桥） | **高风险，仅登记不建议装**：让 Muse 远程读写本机文件、操作电脑的桥接层，等于给外部 AI 开本机权限。确需使用须 boss 单独确认并做隔离评估 |

## 二、视频制作技能（生视频主线，优先级最高）

| 仓库 | 星数(实测) | 许可证 | 类型 | 用途与审查结论 |
|---|---|---|---|---|
| [masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill) | 1207 | MIT | 技能 | Muse Video 提示词全流程：六段式模板→分段生成→拼接→抽帧验片。已精读 README，与本库既有短视频成片流程高度互补，是本批最值得先学的一个 |
| [LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) | 643 | MIT | 技能 | 前期策划：想法→剧本→分镜表→美术→模型指令，38 个案例技法库、六角色分工。管「拍什么」，与上一条管「怎么生成」配成闭环 |
| [sonlovinbot-team/Muse-animated-short-film](https://github.com/sonlovinbot-team/Muse-animated-short-film) | 406 | MIT | 技能 | 从想法到成片 MP4 的动画短片全流程（越南语文档），适合漫剧线参考 |
| [CryptoYuyyy02/stickman-video-director](https://github.com/CryptoYuyyy02/stickman-video-director) | 294 | MIT | 技能 | 火柴人短视频：分场、配音、配乐、剪辑。注意同名仓库 `kaomei/stickman-video-director`（星数高得多）是给 Claude Code/Codex 的通用版，不是 Muse 版，别认错 |
| [imagineVid/Awesome-muse-video-prompts-and-skills](https://github.com/imagineVid/Awesome-muse-video-prompts-and-skills) | 40 | CC BY 4.0 | 案例库 | 提示词与真实成片对照库：看「写了什么、出来什么」比猜提示词有效。星数低但对调提示词最实用 |

## 三、动效与节奏（运动规律）

| 仓库 | 星数(实测) | 许可证 | 类型 | 用途与审查结论 |
|---|---|---|---|---|
| [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | 5268 | MIT | 技能 | 迪士尼 12 项动画法则、时序与缓动，纯文本无代码。本组先读它——解决「画面有了但动得难看」 |
| [motiondivision/motion](https://github.com/motiondivision/motion) | 37625 | MIT | 工具库 | 弹簧物理与转场（Framer Motion 本体），React 生态动效实现 |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | 10528 | 未标注（根目录无 LICENSE；Remotion 本体为自有许可，见第六类） | 技能 | Remotion 官方技能库，配合 Remotion 用代码批量做视频。注意商用许可门槛在 Remotion 本体那边 |
| [greensock/GSAP](https://github.com/greensock/GSAP) | 33289 | 未查到标准 LICENSE 文件（GSAP 自有条款，核心免费、Club 插件收费） | 工具库 | 专业动画时间线，复杂序列比 Motion 成熟。与 Motion 二选一即可 |
| [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) | 5482 | MIT | 工具库 | 跟随指针的等距 SVG 线条动效，小众但出质感，适合 HUD 风画面点缀 |

## 四、3D 与镜头（画面质感）

| 仓库 | 星数(实测) | 许可证 | 类型 | 用途与审查结论 |
|---|---|---|---|---|
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 123268 | MIT | 工具库 | 3D 场景与电影级运镜的事实标准。要在生成画面之外搭 3D 场景时用它 |
| [blender/blender](https://github.com/blender/blender) | 24545 | GPL | 工具软件 | 绑定与角色动画的全功能 3D 软件本体。GPL 许可；体积大，是软件不是技能，登记备查 |
| [pmndrs/react-three-rapier](https://github.com/pmndrs/react-three-rapier) | 2563 | MIT | 工具库 | 3D 物理：碰撞、跌落，配合 react-three-fiber |
| [pmndrs/react-postprocessing](https://github.com/pmndrs/react-postprocessing) | 2034 | MIT | 工具库 | 辉光、景深等后期效果 |
| [Alchemist0823/three.quarks](https://github.com/Alchemist0823/three.quarks) | 1615 | MIT | 工具库 | three.js 粒子与特效系统 |
| [cocopon/tweakpane](https://github.com/cocopon/tweakpane) | 4902 | MIT 类（LICENSE 原文为 MIT 式授权文本） | 工具库 | 运行时滑杆调参面板，免去改代码重渲染的调参成本 |

## 五、剖视与产品拆解（垂类）

| 仓库 | 星数(实测) | 许可证 | 类型 | 用途与审查结论 |
|---|---|---|---|---|
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 33399 | MIT | 工具库 | 交互式等距结构图解，做「拆开看内部」类讲解画面 |
| [annnguyentt/anatomy-reveal-skill](https://github.com/annnguyentt/anatomy-reveal-skill) | 254 | MIT | 技能 | 产品 3D 爆炸图视频技能。注意流传清单常把仓库名写错（漏 `-skill` 会 404），本条为实测正确地址 |

## 六、音乐、字幕与导出（收尾流水线）

| 仓库 | 星数(实测) | 许可证 | 类型 | 用途与审查结论 |
|---|---|---|---|---|
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | 82177 | 自定义许可（Remotion License：个人与小团队免费，公司规模达标后需付费许可） | 工具库 | 用 React 代码写视频、程序化出片。**商用前必须核对许可门槛**，这是本批唯一明确的许可成本点 |
| [ManimCommunity/manim](https://github.com/ManimCommunity/manim) | 45142 | MIT | 工具库 | 公式与几何动画（3Blue1Brown 同款），知识讲解类视频利器，学习曲线偏陡 |
| [WordPress/openverse](https://github.com/WordPress/openverse) | 1437 | MIT | 工具（素材检索） | 搜开放授权的音频/音乐，解决配乐版权问题 |
| [librosa/librosa](https://github.com/librosa/librosa) | 10617 | ISC | 工具库 | 检测节拍起点时间戳，让动画切点落在拍子上（卡点流水线第一环） |
| [m-bain/whisperX](https://github.com/m-bain/whisperX) | 27257 | BSD-2-Clause | 工具库 | 词级字幕时间轴对齐（卡点流水线第二环），字幕不再手工对轴 |
| FFmpeg | — | LGPL-2.1+（含可选 GPL 组件） | 工具库 | **已收录，不重复建条目**：本库 `resources/curated-resources.md` 已以官网文档形式收录；仓库地址 https://github.com/FFmpeg/FFmpeg （实测星数 70987），是流水线最后一环（合成与导出），本机短视频流程已在用 |

## 附带发现（不在 29 清单内，标题检索命中、同批主题）

| 仓库 | 星数(实测) | 许可证 | 类型 | 说明 |
|---|---|---|---|---|
| [Jasper1277/muse-video-replica](https://github.com/Jasper1277/muse-video-replica) | 221 | MIT | 技能 | 用 Muse Video 1:1 复刻参考视频：ffprobe/ffmpeg 量画幅时长切点、10% 网格读构图、双档提示词模板、5 个工程硬坑与定向返工。搜视频标题时命中率最高的单个仓库，很可能就是 boss 在抖音刷到的同类视频主角之一；方法整理自 Eric（@LiEvancool）公开文章。只用于自有/已授权素材，复刻他人视频有侵权风险 |

## 与本库已有内容的去重说明

- 与 `notes/money-handbook-github-study.md`（赚钱手册批）：无重叠仓库（那批的 ai-money-maker-handbook、sindresorhus/awesome 等均不在本批 29 个里）。
- FFmpeg：已有官网文档条目，本次不重复建条目，仅在本索引标注并指向原条目。
- 其余 28 个均为本库首次收录。
