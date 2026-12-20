# Advanced Video

中文科技视频的 A-roll 与 B-roll 创作方法。先从这句话、这个人的表演和手里的证据找创意。遇到具体问题，再回看过去的取舍。

| 正在做什么 | 创作入口 | 工作方法 | 片例 |
| --- | --- | --- | --- |
| A-roll · 真人或数字人口播 | [口播 Skill](skills/hzm-aroll-direction/SKILL.md) | [口播 SOP](skills/hzm-aroll-direction/SOP.md) | [《第一笔》约 27 秒里的七次选择](skills/hzm-aroll-direction/references/第一笔全篇.md) |
| B-roll · 视觉叙事与动效 | [视觉导演 Skill](skills/hzm-visual-direction/SKILL.md) | [视觉 SOP](skills/hzm-visual-direction/SOP.md) | [赛马与触球](skills/hzm-visual-direction/references/两处衔接.md) · [棋盘开场](skills/hzm-visual-direction/references/只差一格.md) |

## 在新会话里使用

保留所需 Skill 的整个目录，含 SOP 和 references。两个目录可独立使用。也可以在仓库里直接指定要读的文件。

> 请读 skills/hzm-aroll-direction/SKILL.md 和 skills/hzm-visual-direction/SKILL.md。根据这次的口播和素材，先和我讨论哪些地方值得看人，哪些地方值得切去看一件事，以及前后怎么接。先不制作样片。

人物的眼神和动作带出意思时，先看[口播的节奏](skills/hzm-aroll-direction/references/节奏.md)。当观众更想看清一件事怎样发生，转到[视觉叙事](skills/hzm-visual-direction/references/创作取舍.md)。两者交替时，看[离开讲者和回来的时机](skills/hzm-aroll-direction/references/交接.md)。同一条片里，人物的位置可以不动，字、光和观众的注意力仍能变化。

[五款日常字体](skills/hzm-visual-direction/references/字体规范.md) · [文字与光](skills/hzm-aroll-direction/references/字与光.md) · [《第一笔》各版取舍](skills/hzm-aroll-direction/references/选择.md) · [《两席》22 幕选镜摘要](skills/hzm-visual-direction/references/选镜摘要.md)

![同一条终点线如何先拦下赛马，后截断石像与文字](skills/hzm-visual-direction/references/两组镜头/14_新.jpg)

## 版本与回滚

| 版本 | 内容 | 获取该版 |
| --- | --- | --- |
| [v1.1.0](https://github.com/hzmmoushao-maker/Advanced-Video/tree/v1.1.0) · 2026-12-20 | 新增 A-roll Skill 与 SOP，更新 B-roll 的分层构图与棋盘开场。两套均含参考笔记。 | [下载双套 ZIP](https://github.com/hzmmoushao-maker/Advanced-Video/archive/refs/tags/v1.1.0.zip) |
| [v1.0.0](https://github.com/hzmmoushao-maker/Advanced-Video/tree/v1.0.0) · 2026-12-18 | 首版视觉导演 Skill 与 SOP，以《两席》197 秒无字幕版为基准，含七张对照图。此版只有 B-roll。 | [下载旧版 ZIP](https://github.com/hzmmoushao-maker/Advanced-Video/archive/refs/tags/v1.0.0.zip) |

要回到旧版，可解压对应 ZIP，在独立目录打开。已有 Git 仓库也可以执行下面两行，在旁边取出首版，当前工作区和提交历史都会保留。

```sh
git fetch origin --tags
git worktree add --detach ../Advanced-Video-v1.0.0 v1.0.0
```

公开版保留方法、剪辑时刻、创作取舍和可公开的画面对照。真人口播抽帧、外部影片与截图、私人批注、字体文件、原声和工程保留在原项目。片例中的信息取自当期脚本，新题需重新核实。
