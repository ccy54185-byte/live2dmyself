# StarTail 星尾 · v1.4.0

本版先以原立绘绘制平视三视图和六张俯仰效果稿，再据此重画耳部、侧后毛、白刘海和蓝额毛。34 束可动发束的根尖来自正脸效果稿。左右鼻尖和眼位、抬头时下巴露出的面积、低头时白刘海的覆盖，均以对应画稿作为建模目标。

**[下载高清版 HD](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.0/downloads/StarTail_HD_VTS.zip)**　·　[下载轻量版 Lite](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.0/downloads/StarTail_Lite_VTS.zip)　·　[转头与物理对比](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.0/downloads/Strands.mp4)　·　[全身演示](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.0/downloads/StarTail.mp4)

<p align="center">
  <img width="58%" src="preview/Nine.png" alt="九宫格实际渲染">
  <img width="38%" src="preview/Closeup.png" alt="斜向低头的发束遮挡">
</p>

[查看 25 个关键角度](preview/Keys.png) · [查看实际图层拆分](preview/LayerBreakdown.png) · [验收记录](docs/QA.md)

## 在 VTube Studio 中使用

1. 将压缩包内整个 **StarTail** 文件夹放进 **Live2DModels**。入口为 `StarTail/StarTail.model3.json`。
2. 首次加载选择 **Auto-Setup**，连接摄像头或手机后校准。头部 X、Y、Z 的范围是 ±30。近景直播可先用 X ±24、Y ±20、Z ±18。
3. 开启物理。需要呼吸和微风时，在 **Idle Animation** 指定 `Motions/01_Breathe.motion3.json`。关闭待机后仍可看到转头和点头产生的惯性。

| 版本 | 发束 | 参数 | 网格 | 纹理 |
|---|---:|---:|---:|---|
| [HD](StarTail/) | 34 束独立局部驱动 | 113 | 218 | 2 × 4096² |
| [Lite](Lite/StarTail/) | 34 束，部分物理通道共用 | 79 | 132 | 1 × 2048² |

两版支持独立眨眼、五元音、18 种情绪、8 种特效与 12 段动作。举爪和四指动作沿用 v1.3。视频使用真实模型与编排输入，VTube Studio 的真人面捕仍待实机验证。

[直播设置](docs/QuickStart.md) · [面捕参数](docs/Parameters.csv) · [发束清单](docs/Strands.csv) · [离线表情工坊](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.0/downloads/StarTail_Expressions.zip)

分层母稿、原始效果稿和绑定源码单独交付。公开下载不代表授予角色的商业使用或转售许可。
