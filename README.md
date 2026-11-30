<div align="center">

# 未来道具研究所 · Future Props Lab

**从一个想法出发，把文字、画面与声音做成作品。**

<sub>Creative workshops for ideas, visuals, stories and sound.</sub>

<p>
  <a href="#workshops">选择工坊</a> ·
  <a href="#quick-start">快速开始</a> ·
  <a href="#ecosystem">公共能力</a> ·
  <a href="#documentation">开发文档</a>
</p>

<img src="docs/images/readme/cover.svg" alt="未来道具研究所：文字与知识、图像与镜头、故事与声音" width="100%" />

</div>

写下一个故事，搭起一个场景，剪出一段视频，或把研究讲成一份演示。未来道具研究所把这些创作环节放进六个独立工坊，使用公共 Core 连接模型、智能体、任务与素材。

每个工坊都能单独获取和运行；这个仓库负责固定整套版本、维护公共架构与联动验收。

<a id="workshops"></a>

## 选一个工坊，开始创作

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/future-props-lab/visual-workshop"><img src="docs/images/readme/visual-workshop.webp" alt="视觉创作工坊封面" width="100%" /></a>
      <h3><a href="https://github.com/future-props-lab/visual-workshop">视觉创作工坊</a></h3>
      <p>把角色、场景与故事，连成可创作的世界。</p>
      <sub>自由画布 · 设定与分镜 · 公共生成能力</sub>
      <p><a href="https://www.bilibili.com/video/BV1FAbp6rEdd">▶ 观看生成示例</a></p>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/future-props-lab/video-editor"><img src="docs/images/readme/video-editor.webp" alt="视频剪辑工坊封面" width="100%" /></a>
      <h3><a href="https://github.com/future-props-lab/video-editor">视频剪辑工坊</a></h3>
      <p>把散落的镜头，剪成一段完整的故事。</p>
      <sub>多轨剪辑 · 精确编辑 · 画面与声音</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/future-props-lab/presentation-workshop"><img src="docs/images/readme/presentation-workshop.webp" alt="演示工坊封面" width="100%" /></a>
      <h3><a href="https://github.com/future-props-lab/presentation-workshop">演示工坊</a></h3>
      <p>把想法，排成值得分享的演示。</p>
      <sub>原生编辑 · 信息表达 · 模板与素材</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/future-props-lab/thought-workshop"><img src="docs/images/readme/thought-workshop.webp" alt="思绪工坊封面" width="100%" /></a>
      <h3><a href="https://github.com/future-props-lab/thought-workshop">思绪工坊</a></h3>
      <p>给零散的灵感，一个可以继续生长的地方。</p>
      <sub>知识库与目录 · 富文本与表格 · 写作助手</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/future-props-lab/galgame-workshop"><img src="docs/images/readme/galgame-workshop.webp" alt="Galgame 工坊封面" width="100%" /></a>
      <h3><a href="https://github.com/future-props-lab/galgame-workshop">Galgame 工坊</a></h3>
      <p>让角色开口，让选择长出不同的故事。</p>
      <sub>结构化剧情 · 叙事分支 · 角色与舞台</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://github.com/future-props-lab/audio-annotation"><img src="docs/images/readme/audio-annotation.webp" alt="录音标注工坊封面" width="100%" /></a>
      <h3><a href="https://github.com/future-props-lab/audio-annotation">录音标注工坊</a></h3>
      <p>把一段录音，整理成用得上的每一句话。</p>
      <sub>波形与切分 · 说话人与情绪 · 转录与校对</sub>
    </td>
  </tr>
</table>

## 从灵感，到可以分享的作品

| 你想完成什么 | 可以从这里开始 |
| --- | --- |
| 整理资料、写作与沉淀知识 | 思绪工坊 → 演示工坊，把研究组织成可阅读、可分享的内容。 |
| 设计角色、场景与故事画面 | 视觉工坊组织设定、画布和分镜，再用三维预演检查空间与镜头。 |
| 把镜头与声音剪成视频 | 视频剪辑工坊编排多轨素材，预览并导出成片。 |
| 创作有对白、有选择的故事 | Galgame 工坊组织剧情与分支，录音标注工坊整理对白片段。 |

已提供的素材与片段交接按各工坊公开流程使用；不同工坊也可独立完成各自的创作。

<a id="ecosystem"></a>

## 公共能力，让不同创作接得起来

[FPL Core](https://github.com/future-props-lab/fpl-core) 提供模型、编程智能体、本地模型、任务、文件与集成能力。六工坊桌面入口内嵌公共 Core，安装脚本自动获取固定版本。各工坊拥有自己的项目与业务数据。

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>模型与智能体</strong>
      <p>接入自己的供应商、模型与编程智能体，先在公共界面中测试，再带入具体创作。</p>
    </td>
    <td width="50%" valign="top">
      <strong>工具与素材</strong>
      <p>通过文件、工具 API、MCP 与 Skill 组织创作能力；需要时，通过可选连接层接入 DeepSeek Harness。</p>
    </td>
  </tr>
</table>

<a id="quick-start"></a>

## 快速开始

### 先体验一个工坊

以视觉工坊为例。准备 Git、Python 3.11+、Node.js 22.12+、pnpm、uv 和 FFmpeg/ffprobe：

```sh
git clone https://github.com/future-props-lab/visual-workshop.git
cd visual-workshop
pnpm run setup --desktop
pnpm --dir desktop start
```

其他工坊使用相同的桌面安装入口，具体支持范围与当前验收状态以各仓库的桌面文档为准。

### 获取联合开发工作区

```sh
git clone --recurse-submodules https://github.com/future-props-lab/fpl-workspace.git
cd fpl-workspace
python3 scripts/workspace.py status
python3 scripts/workspace.py check
```

工作区管理脚本需要 Git 和 Python 3.10+。普通克隆后，可用 `python3 scripts/workspace.py bootstrap` 初始化固定版本。完整开发、热加载和联动验收步骤见[工作区使用指南](docs/workspace-guide.md)。

## 仓库

| 仓库 | 主要职责 |
| --- | --- |
| [visual-workshop](https://github.com/future-props-lab/visual-workshop) | 视觉创作工坊：自由画布、设定与分镜、公共生成能力。 |
| [video-editor](https://github.com/future-props-lab/video-editor) | 视频剪辑工坊：多轨剪辑、精确编辑、画面与声音。 |
| [presentation-workshop](https://github.com/future-props-lab/presentation-workshop) | 演示工坊：原生编辑、信息表达、模板与素材。 |
| [thought-workshop](https://github.com/future-props-lab/thought-workshop) | 思绪工坊：知识库与目录、富文本与表格、写作助手。 |
| [galgame-workshop](https://github.com/future-props-lab/galgame-workshop) | Galgame 工坊：结构化剧情、叙事分支、角色与舞台。 |
| [audio-annotation](https://github.com/future-props-lab/audio-annotation) | 录音标注工坊：波形与切分、说话人与情绪、转录与校对。 |
| [fpl-core](https://github.com/future-props-lab/fpl-core) | 公共模型、智能体、任务、资源与集成。 |
| [dsh-fpl-visual-workshop](https://github.com/future-props-lab/dsh-fpl-visual-workshop) | 可选的 DSH 视觉工坊连接器。 |

<a id="documentation"></a>

## 使用与开发文档

| 入口 | 内容 |
| --- | --- |
| [工作区使用指南](docs/workspace-guide.md) | 初始化、固定版本、运行、存储与组合验收 |
| [架构与契约](docs/architecture.md) | 各仓库职责、公共接口与依赖方向 |
| [开发流程](docs/development.md) | 联合开发、源码热加载与版本更新 |
| [新增工坊](docs/adding-plugins.md) | 新应用接入与最低验收要求 |
| [联动验收](tests/integration/README.md) | 整套能力与跨应用交接的验收入口 |
| [展示素材说明](docs/readme-media.md) | 产品封面来源与展示说明 |
