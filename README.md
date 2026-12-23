# StarTail 星尾 · v1.2.0

白刘海、蓝额毛、鬓发和侧后发拆成 34 束。转头时各束随前后位置展开、压缩和遮挡，急停后发尖回摆。星尾沿用 v1.1 的举爪与四指动作。

**[下载高清版 HD](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.2.0/downloads/StarTail_HD_VTS.zip)**　·　[下载轻量版 Lite](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.2.0/downloads/StarTail_Lite_VTS.zip)　·　[10 秒同期头发对比](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.2.0/downloads/Strands.mp4)　·　[18 秒模型演示](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.2.0/downloads/StarTail.mp4)

<p align="center">
  <img width="37%" src="preview/Full.png" alt="星尾全身预览">
  <img width="53%" src="preview/Closeup.png" alt="持续侧倾时的刘海近景">
</p>

## 导入 VTube Studio

1. 解压并将整个 **StarTail** 文件夹放进 **Live2DModels**。入口为 `StarTail/StarTail.model3.json`。升级前先备份旧模型的本机设置。
2. 首次加载选择 **Auto-Setup**，连接摄像头或手机并校准。手动确定眨眼、张口和头部角度映射。
3. 开启物理，在 **Idle Animation** 指定 `Motions/01_Breathe.motion3.json`。待机含呼吸、轻摆和微风。关闭待机也可观察急转、点头和侧倾的刘海物理。

| 版本 | 发束驱动 | 参数 | 网格 | 纹理 |
|---|---|---:|---:|---|
| [HD](StarTail/) | 34 束独立输出与共用惯性 | 113 | 221 | 2 × 4096² |
| [Lite](Lite/StarTail/) | 相同发束几何，部分物理输入共用 | 79 | 133 | 1 × 2048² |

两版均支持独立眨眼、五元音、18 种情绪、8 种特效与 12 段动作。对比视频中的左右模型接收同一套编排输入，微风关闭。已在原生和 Web Cubism Core 中测试，VTube Studio 的真人面捕仍待实机验证。

[直播设置](docs/QuickStart.md)　·　[验收记录](docs/QA.md)　·　[面捕参数表](docs/Parameters.csv)　·　[发束清单](docs/Strands.csv)　·　[上一版 v1.1.0](https://github.com/ccy54185-byte/live2dmyself/releases/tag/v1.1.0)

[下载离线表情工坊](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.2.0/downloads/StarTail_Expressions.zip)。可预览和叠加特效，调整强度与淡入时间，导出 `.exp3.json`。

本仓库提供运行包与使用文档。分层母稿与绑定源码单独交付给委托人。公开下载不代表授予角色商业使用或转售许可。
