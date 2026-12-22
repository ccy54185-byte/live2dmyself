# StarTail 星尾

适用于 VTube Studio 和支持自定义 Cubism 3+ 模型的播放器。异色双眼，双爪各有四根手指。转头时肩膀、前臂和手掌一起跟随，待机时双爪随重心轮流抬起。表情和短动作可以分别触发。

[下载高清版 HD](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/main/downloads/StarTail_HD_VTS.zip)　·　[下载轻量版 Lite](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/main/downloads/StarTail_Lite_VTS.zip)　·　[26 秒动作展示](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/main/downloads/StarTail.mp4)　·　[离线表情调校工具](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/main/downloads/StarTail_Expressions.zip)

<p align="center">
  <img alt="Web 播放器中的星尾全身与单眼眨眼" width="43%" src="preview/Full.png">
  <img alt="原生播放器中的脸部与双爪近景" width="47%" src="preview/Closeup.png">
</p>

## 开始直播

1. 选一个版本解压，把整个 **StarTail** 文件夹放入 VTube Studio 的 Live2DModels 目录。入口文件是 StarTail/StarTail.model3.json。
2. 重新加载模型，在首次配置时选 **Auto-Setup**，然后用手机或摄像头校准面捕。
3. 在模型设置的 **Idle Animation** 中选择 **Motions/01_Breathe.motion3.json**，即可循环播放 8 秒的双爪、耳朵和尾巴动作。可在热键设置中添加表情切换、清除表情与播放动画。
4. 需要保留口型或眨眼时，另行下载并解压离线表情工具，打开其中的 HTML 页面导出另一份 .exp3.json 文件。操作说明见 [直播设置](docs/QuickStart.md)。

| 版本 | 适合场景 | 网格 | 纹理 | 仓库中的模型 |
|---|---|---:|---|---|
| HD | 电脑直播、近景展示 | 100 | 2 × 4096 | [StarTail](StarTail/) |
| Lite | 手机或较低显存设备 | 77 | 1 × 2048 | [Lite/StarTail](Lite/StarTail/) |

两版均含 47 个参数、56 个曲面变形器、10 个表情和 6 段动作。表情示例从模型原生渲染器采集。

<p align="center">
  <img alt="开心" width="32%" src="preview/Smile.png">
  <img alt="惊讶" width="32%" src="preview/Surprise.png">
  <img alt="眨眼" width="32%" src="preview/Wink.png">
</p>

## 兼容性与验证

已经在 Cubism Web Core 4.2.2、Native Core 5.1.0 和 6.0.1 加载两个版本。每个版本在 6.0.1 中完成 268 组姿势检查，并测试了两轮待机与眼口、头部和身体输入同时运行。演示视频使用模拟面捕信号，最后 8 秒展示完整待机周期。尚未在 VTube Studio 中进行真人摄像头实测。

各软件的面捕输入、待机循环和自定义模型导入能力有所不同。仅支持旧 .moc 或 VRM 的播放器无法载入这两个包。仓库提供可运行的 .moc3 文件，原始分层画稿和私有制作源文件未公开。本仓库未授予第三方商用或再分发许可。

[参数映射](docs/Parameters.csv)　·　[验收记录与公开样例对照](docs/QA.md)　·　[发行页面](https://github.com/ccy54185-byte/live2dmyself/releases/tag/v1.0.0)
