# StarTail 星尾 · v1.3.0

新版把 34 束头发的发根、发中和发梢绑定到同一个椭球头骨坐标系，通过透视投影生成各视角的 Live2D 关键形，再独立调整四个斜向角。蓝额毛反光、白刘海、侧后发和内层遮挡均可分层编辑。

**[下载高清版 HD](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.3.0/downloads/StarTail_HD_VTS.zip)**　·　[下载轻量版 Lite](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.3.0/downloads/StarTail_Lite_VTS.zip)　·　[基础转头与物理对比视频](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.3.0/downloads/Strands.mp4)　·　[全身演示](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.3.0/downloads/StarTail.mp4)

<p align="center">
  <img width="52%" src="preview/Nine.png" alt="v1.3 的正面、侧面、抬头低头和四角九宫格">
  <img width="37%" src="preview/Closeup.png" alt="v1.3 斜向低头的刘海近景">
</p>

[25 个实际渲染的角度](preview/Keys.png) · [v1.2 九宫格](preview/v1.2-grid.png) · [v1.1 九宫格](preview/v1.1-grid.png) · [验收记录](docs/QA.md)

## 导入 VTube Studio

1. 解压后将整个 **StarTail** 文件夹放进 **Live2DModels**。入口为 `StarTail/StarTail.model3.json`。升级前备份旧模型的本机设置。
2. 首次加载选择 **Auto-Setup** 并校准摄像头或手机。新版 Angle X、Y 的范围均是 ±30，常用映射可先从 X ±24、Y ±20 开始。
3. 启用物理。在 **Idle Animation** 指定 `Motions/01_Breathe.motion3.json` 可启用呼吸与微风。关闭待机后，快速转头或点头仍能观察到发梢惯性。

| 版本 | 发束 | 参数 | 网格 | 纹理 |
|---|---:|---:|---:|---|
| [HD](StarTail/) | 34 束独立输出 | 113 | 224 | 2 × 4096² |
| [Lite](Lite/StarTail/) | 34 束，部分物理通道共用 | 79 | 136 | 1 × 2048² |

两版均支持独立眨眼、五元音、18 种情绪、8 种特效和 12 段动作。视频由 Cubism Core 通过编排参数绘制。VTube Studio 真人面捕仍需实机验证。

[直播设置](docs/QuickStart.md) · [面捕参数表](docs/Parameters.csv) · [发束清单](docs/Strands.csv) · [离线表情工坊](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.3.0/downloads/StarTail_Expressions.zip)

运行包与展示视频公开交付。分层母稿和可重建绑定源码单独交给委托人。公开下载不代表授予角色商业使用或转售许可。
