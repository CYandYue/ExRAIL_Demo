# ExRAIL Research Demo

实验室机器人研究展示网站。总览展示 Perception / Memory / Navigation / Action Control 四个模块、系统数据流、八篇论文、指导教师 Sihong Xie 及三位模块负责人，每个模块均含详情页。支持中英文切换、论文筛选及视频弹窗，适配桌面与手机。

在线访问：<https://cyandyue.github.io/ExRAIL_Demo/>

## 本地预览

直接用浏览器打开 `index.html`，或在本目录启动静态服务：

```bash
cd /Users/cy/phd_ws/ExRAIL_Demo
python3 -m http.server 4173 --bind 127.0.0.1
```

访问 <http://127.0.0.1:4173>。无需安装依赖或运行构建。

## 修改内容

所有研究内容、负责人及媒体路径集中在 `data.js`：

| 字段 | 内容 |
| --- | --- |
| `system` | 系统概述、模块间数据流与行动反馈 |
| `people` | 姓名、头像、个人主页、研究介绍 |
| `researchGroups` | 论文筛选和分类标签：感知与记忆合并，导航与动作控制各自成组 |
| `media` | 首页与详情页的视频、封面 |
| `videoGroups` | Navigation 视频分组及各组录像列表 |
| `papers` | 论文题目、arXiv、介绍、输入输出及模块归属 |
| `modules` | 模块介绍、输入、处理、输出及工作原理 |

中文与英文文案分别放在 `zh`、`en` 中。页面默认英文，可在右上角切换，浏览器会记住选择。

### 补充视频

将录制好的 MP4 放入 `material/`，然后修改 `data.js` 中对应的 `media` 条目。例如：

```js
memory: {
  video: './material/memory.mp4',
  poster: './assets/memory.svg'
}
```

`media.system` 对应整体系统视频；`perception`、`memory`、`navigation`、`control` 默认供首页及对应详情页的主演示共用。模块的 `overviewMedia` 可指定独立的首页媒体条目；`perceptionDetail`、`memoryDetail`、`navigationDetail` 对应详情页的补充视频。

目前 `perception` 接入平台感知录像，`navigation` 接入 PSG-Nav 真实场景录像。首页 Memory 使用独立的 `memoryOverview` 条目，播放用户提供的 PORTER 录像（`material/porter.mp4`）；原始 `porter.mov` 保留本地，Git 只收录网页使用的 MP4 与封面。Navigation 的补充演示包含真实场景、EEC 纠错与开放词汇三组，共九段录像，全部下载到本地。其他视频设置为 `null` 时显示概念示意与待更新标记，不会产生空播放器。

首页和各模块详情页的主演示会静音、循环、行内自动播放，可以暂停；点击视频会在弹窗中接续当前播放位置，关闭后恢复此前正在播放的预览。视频集中的录像点击播放。

Action Control 总览与详情页使用 `material/control.mp4`，负责人为 Zhaofan Zhang，详情包括策略输入输出、四项互补研究与四篇论文。`showExtraVideos: false` 隐藏尚无额外录像的视频集区域。

四个等大的模块卡片围绕居中的 System 对称分布：Perception 左上、Memory 右上、Navigation 左下、Action Control 右下。中央入口跳转到 `#pipeline`，以四阶段数据流与行动反馈说明系统设计。整体系统录像补充到 `media.system` 后，中央卡片会自动切换为视频预览。

### 页面与样式

- `index.html`：页面入口与视频弹窗容器。
- `app.js`：页面渲染、模块路由、语言切换、论文筛选与视频交互。
- `styles.css`：颜色、排版、响应式布局及减少动画偏好支持。
- `assets/`：本地头像、论文插图、硬件照片、示意图与字体。来源见 [assets/SOURCES.md](assets/SOURCES.md)。

模块使用 `#/perception` 等 hash 路由，资源使用相对路径，支持 GitHub Pages 的仓库子路径。

## GitHub Pages 发布

远程仓库：<https://github.com/CYandYue/ExRAIL_Demo>

已在仓库 **Settings → Pages** 配置：

- Source：**Deploy from a branch**。
- Branch：**main**，目录：**/ (root)**。
- 发布地址：<https://cyandyue.github.io/ExRAIL_Demo/>

这是纯静态网站，无需构建。根目录的 `.nojekyll` 让 Pages 直接发布静态文件。之后将修改提交并推送到 `main`，GitHub Pages 会自动更新；部署进度可在仓库 **Actions** 的 **pages build and deployment** 中查看。

`index.html` 中的 CSS、JS 链接带内容版本号，避免发布后继续使用旧缓存。修改这些文件时同步更新对应的 `?v=`（文件 SHA-256 的前 12 位，可用 `shasum -a 256 styles.css data.js app.js` 查看）。

## 内容说明

- 感知硬件展示使用 PSG-Nav 项目提供的清晰小车照片，当前方案采用用户提供的 multi-fastlio 与 LiDAR 修正深度配置。Perception 详情页聚焦输入输出与硬件，已移除论文区域。
- Memory 按 JITOMA、RAG-3DSG、PORTER 分别展示；概览中的输入输出是研究方法的模块级整理。
- Navigation 根据 PSG-Nav 摘要整理，负责人按论文第一作者选 Rufeng Chen。
- Action Control 根据 DRIQN、Adaptive-Critical、RQIQN、PAIQN 的论文、会议页面及作者项目页整理，负责人由用户指定为 Zhaofan Zhang。四项工作按互补方向介绍，不表述为一个已经联合实现的算法。策略 IO 与系统数据流是模块接口设计概述。
- 首页三维场景、记忆图及导航路径是概念示意；实际实验演示通过视频呈现。
- 全部展示资源随站点保存在本地；运行页面无需连接字体或图片 CDN。外部论文及个人主页链接仍指向原站点。

## 设计约定

Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.

用标题、留白与布局表达层次，去掉无助于理解的装饰性文字和重复提示；保留用于说明图意、传达研究信息的标注，并保证可读。后续修改遵循 [AGENTS.md](AGENTS.md)。总览页的四个红点均从模块流向 System。

文字是否保留按用途判断：示意图中的对象名称、机器人、路径、坐标轴和图例用于解释图意，应保留并保证可读；清理的是装饰性或重复文字。

正文通常为 16px，辅助文字至少 14px，并使用更深的文字颜色；手机端保持字号，通过换行和单列布局适配。系统卡片与连线随内容高度自动调整。

总览页与模块详情页共用 `paperRow()` 展示论文：缩略图、标题、简介、作者及 arXiv 信息，并附实际可用的代码或项目链接。论文区域统一采用紧凑列表。

首页首屏保留“探索整体系统”入口。论文区的 Perception & Memory 使用同一个筛选项，跨两个模块的论文只显示一个分类标签。团队先展示实验室负责人 Sihong Xie（Associate Professor），再展示三位模块负责人；桌面四列、平板两列、手机单列。
