# 3D 视频模板协议 · 0.1 Beta

**3D Motion Video**　·　[安装 Skill](#安装-skill)　·　[技术原理](PRINCIPLES.md)　·　[验证方法](CHECKS.md)　·　[English](README.en.md)

## [下载《2026 时光列车》开源模板](https://github.com/adunext/3d-motion-video/releases/download/time-train-v1.0.0/time-train-2026.motion)

换上 12 张照片和 12 段视频，做一趟自己的年度列车。在阿杜导演中打开模板，或让能操作本地文件的 AI 助手帮你换片。

[换片步骤与助手脚本](templates/time-train/) · [预览 13.5 秒](https://github.com/adunext/3d-motion-video/releases/download/time-train-v1.0.0/time-train-preview.mp4)

## 协议与 Skill

讲到一个数字时，场景里的物体能不能长到对应的高度？镜头离开说话的人，再绕回来时，屏幕上的口型能不能仍和旁白对上？

这份草案提出一个办法。把口播视频放在三维空间的一块真实表面上，把文案里的信息绑定到可替换的参数，让镜头、画面、声音共用同一条时间轴。创作者换一段口播或一组数据，就可以沿用已经设计好的空间和运镜。

**本次开放范围**　0.1 Beta 公开技术原理、验证方法和 [3D 口播 Skill](skills/3d-motion-video/SKILL.md)。时光列车是单独发布的开源示例，采用阿杜导演的 .motion 工程格式。协议本身不限定软件。

## 安装 Skill

把下面这句话发给 Codex，安装后重启 Codex。

```text
请从 https://github.com/adunext/3d-motion-video/tree/main/skills/3d-motion-video 安装 3d-motion-video 这个 Skill。
```

也可以[下载 0.1 Beta 的 Skill 压缩包](https://github.com/adunext/3d-motion-video/releases/download/v0.1.0-beta.1/3d-motion-video-skill.zip)，解压后把内含 `SKILL.md` 的 `3d-motion-video` 文件夹放入 `$CODEX_HOME/skills/`（默认 `~/.codex/skills/`）。其他支持 Agent Skills 的工具可按各自的目录约定安装。

## 第一次使用

```text
用 $3d-motion-video 把这句口播拆成 3D 分镜。
“五年里，我们从一家店开到了十家。”
画幅 9:16，时长 10 秒，60 fps。请标出重读词、空间动作、
镜头衔接、可替换的数字，以及换成十二家后要复查的画面。
```

只有文案时，Skill 会给出带估时的分镜与检查项。提供实际录音、时间码或工程后，可以继续校准或检查实现。输出视频需要另备素材与渲染环境。这个 Skill 独立于阿杜导演，可单独使用。

## 一帧怎样生成

```mermaid
flowchart LR
    A["口播与文案"] --> B["标出语句与动作的时间"]
    C["用户素材与参数"] --> D["绑定到表面、物体与文字"]
    B --> E["求出时刻 t 的场景状态"]
    D --> E
    F["摄影机轨迹"] --> E
    E --> G["渲染一帧"]
    B --> H["在同一时间轴混音"]
    G --> I["合成与验证"]
    H --> I
```

- **空间关系**　屏幕有位置、朝向和可见范围。摄影机移动时，透视、遮挡和屏幕内容一起变化。
- **时间关系**　每一帧由当前时刻决定。顺播、拖动进度条和分段导出，应该在相同时刻得到相同状态。
- **替换关系**　同一个输入值可以控制几何高度、文字和强调动作。替换数据时，三者应当一起改变。

### 一个可手算的检查

某段媒体从成片第 4 秒开始播放，使用素材第 1.5 秒作为起点，播放速度为 1 倍。镜头在第 5 秒离开屏幕，在第 8 秒回来。此时应该看到素材的 **第 5.5 秒**，即使中间三秒没有绘制那块屏幕。

[阅读技术原理 →](PRINCIPLES.md)　[用同一份输入验证两种实现 →](CHECKS.md)

## 版本与参与

0.1 Beta 是技术原理草案。欢迎通过 [Issues](https://github.com/adunext/3d-motion-video/issues) 讨论时间边界、素材替换和跨渲染器一致性。提交问题时，请写明输入条件、目标时刻、预期结果和实际结果。请勿附带未获授权的素材或私有工程。

## 致谢

阿杜 · Motionrises · MotionGit · GPT 6.3 Astra · Claude Fable 5.2 · Aripu 1.1

## 许可

本仓库内的协议文档和 Skill 采用 [Apache License 2.0](LICENSE)。
