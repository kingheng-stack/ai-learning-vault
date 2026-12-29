# 学习笔记：抖音视频《你的 Muse 生视频可能只开发了 10%》的 29 个 GitHub 链接学完后

- 日期：2026-12-29
- 来源：boss 分享的抖音口令视频（口令 `9:/ :9pm j@P.kp 10/12 ➝➝vnGIA7cNbNCc9`）；抖音原视频当前环境打不开，视频标题与 Jiazhuang AI 图文拆解《Muse Is Only Doing 10% of Video Work: 29 GitHub Skills That Chain Planning, Generation, Motion and Beat-Sync》完全对应，判定为同一份清单（把握程度高，非 100%）。
- 分类索引（全量 29 条＋审查表）：`resources/muse-video-skills.md`
- 纪律：只读学习，未运行外部代码、未安装任何 skill 到本机、未付费。29 个仓库已于 2026-12-29 用 GitHub 官方接口逐个核验存在性、星数、更新时间与 LICENSE，全部真实存在且当日仍在更新。

## 「只开发了 10%」到底是什么意思

不是 Muse 生视频能力差，而是它只占了成片流水线的一站。一条 60 秒成片有 10 步：想法→剧本、分镜/美术/提示词、逐镜生成、拼接、抽帧验片、动效转场、3D 场景与运镜、音乐卡点、字幕对轴、格式导出——官方只做了「逐镜生成」1 步，其余 9 步全靠社区用 SKILL.md 纯文本技能在 GitHub 上补齐。这就是标题的来源，也是这份清单的组织逻辑（四层：找技能→做视频→动效→收尾）。

## 对 boss 现有业务真正有用的（按优先级）

1. **masonmosen/muse-video-prompt-skill（MIT，1207 星）**：提示词六段式→分段生成→拼接→抽帧验片，正对我们短视频「生成完自己检查」的老问题，和现有 `short_video_final_cut` 技能互补，建议第一个深学。
2. **LuoJiangYong/muse-video-skill（MIT，643 星）**：管前期（剧本、分镜表、美术、38 案例技法），和上一条配成「定拍什么→生成验片」闭环。
3. **LottieFiles/motion-design-skill（MIT，5268 星）**：迪士尼 12 法则纯文本课，治「画面有了、动得难看」，零代码成本。
4. **librosa＋whisperX＋FFmpeg 卡点组合**：节拍检测→词级字幕对轴→合成导出，把手工对时间轴的活变成算出来的数。
5. **附带发现 Jasper1277/muse-video-replica（MIT，221 星）**：量数拆解参考视频再复刻的方法（ffprobe 量死规格、10% 网格读构图），学的是拆解方法，只用自有/授权素材，不做搬运复刻。

## 风险与不装清单（已在索引中逐条标注）

- **Aenvo/MuseLink**：给 Muse 开本机文件读写与远程操作权限的桥，风险等级最高，只登记，未经 boss 单独确认不装不用。
- **Remotion（remotion-dev/remotion 及其 skills）**：自有许可，个人/小团队免费、公司规模达标要付费，商用前先核门槛——本批唯一的许可成本点。
- **无 LICENSE 的仓库**（muse-skills-collection、jasonbitsmith/muse-skills）：没有授权文本，自用学习可以，商用/再分发先问作者。
- **GSAP**：核心免费但 Club 插件收费，且仓库无标准 LICENSE 文件，用之前看清条款。
- **目录型仓库**（awesome-muse-skills 等）：只当索引用，里面每个第三方 skill 仍要单独审计，不能整包信任。
- 通用一条：所有 SKILL.md 都是「给 AI 的指令文本」，粘贴前必须通读，防夹带越权指令。

## 与既有体系的关系

- 与赚钱手册批（`notes/money-handbook-github-study.md`）零重叠，不重复收录。
- FFmpeg 本库已有官网文档条目，本次只补仓库链接标注，不重复建条目。
- 本批没有新增本机自定义技能：以上均为「存入学习仓库」的登记与学习，哪个要真装到本机，等 boss 点名后按 `external_skill_vetting` 流程改编安装。

## 来源

- 图文拆解（与视频同清单）：https://www.jiazhuangai.com/articles/muse-video-skills-github-29-repos-2026-en
- 全量分类索引：`resources/muse-video-skills.md`（每条附仓库链接）
