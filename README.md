# StarTail 星尾 · v1.1.0

一只举着粉色肉垫的蓝白小兽。画面左边是紫眼，右边是红眼。白刘海、蓝额毛与耳毛各自回弹，两只前爪随肩膀一起晃动。保留原来的卷尾与举爪姿势，每只前爪都有四指。

**[下载高清版 HD](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.1.0/downloads/StarTail_HD_VTS.zip)**　·　[下载轻量版 Lite](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.1.0/downloads/StarTail_Lite_VTS.zip)　·　[8 秒发束近景](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.1.0/downloads/Strands.mp4)　·　[26 秒动作演示](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.1.0/downloads/StarTail.mp4)

<p align="center">
  <img width="37%" src="preview/Full.png" alt="星尾在 Web 播放器中单眼眨眼">
  <img width="59%" src="preview/Closeup.png" alt="星尾在原生播放器中的发束近景">
</p>

## 在 VTube Studio 里使用

1. 电脑优先下载 HD。将压缩包里的整个 **StarTail** 文件夹放进 **Live2DModels**。入口为 `StarTail/StarTail.model3.json`。
2. 首次加载选择 **Auto-Setup**，连接摄像头或手机并校准。先确认左右眼能独立眨眼，张嘴时下颌能打开。
3. 在 **Idle Animation** 指定 `Motions/01_Breathe.motion3.json`，开启物理。保持头部静止也能看到刘海随风起伏。将表情切换、清除表情和短动作绑定到热键。
4. 详细步骤见 [直播设置](docs/QuickStart.md)，含五元音、拍爪、表情叠加和升级说明。

| 版本 | 使用建议 | 发束运动 | 参数 | 网格 | 纹理 |
|---|---|---|---:|---:|---|
| [HD](StarTail/) | 电脑直播、脸部近景 | 18 路有各自响应，另有整体升降和末端惯性 | 93 | 202 | 2 × 4096² |
| [Lite](Lite/StarTail/) | 手机或低显存设备 | 保留发束网格，复用部分物理输入 | 78 | 114 | 1 × 2048² |

两版都有 18 种情绪、8 种特效、12 段动作。转头时面部会与高举的爪子自然重叠。视频采用真实模型和模拟面捕输入，末尾 8 秒展示待机和面捕同时运行。已在三版 Cubism Core 加载，尚未在 VTube Studio 和真人摄像头上实测。

## 做出自己的直播表情

[下载离线表情工坊](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.1.0/downloads/StarTail_Expressions.zip) 后打开 HTML，选择情绪、调节强度与淡入时间、勾选保留面捕口型或眨眼，叠加星光、爱心、眼泪等效果，导出 `.exp3.json`。

<p align="center">
  <img width="32%" src="preview/Smile.png" alt="微笑">
  <img width="32%" src="preview/Wink.png" alt="眨眼">
  <img width="32%" src="preview/Surprise.png" alt="惊讶">
</p>

[验收和版本对比](docs/QA.md)　·　[参数映射表](docs/Parameters.csv)　·　[发束清单](docs/Strands.csv)　·　[上一版 v1.0.0](https://github.com/ccy54185-byte/live2dmyself/releases/tag/v1.0.0)

本仓库提供运行包与使用文档。分层母稿、可重建绑定源码单独交付给委托人。公开下载不代表授予角色的商业使用或转售许可。
