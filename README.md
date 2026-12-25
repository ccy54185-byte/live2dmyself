# StarTail 星尾 · v1.4.1

这次修订集中在标记的头顶和侧发，以及左右斜向抬头时的下巴。白发增加有独立轮廓的卷翘与压叠，下巴收窄、减薄，并略向口鼻方向收拢。

**[修订前后同角度对照](preview/LocalFixes.png)** · [新版九宫格](preview/Nine.png) · [25 个关键角度](preview/Keys.png) · [验收记录](docs/QA.md)

[下载高清 HD](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.1/downloads/StarTail_HD_VTS.zip) · [下载轻量 Lite](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.1/downloads/StarTail_Lite_VTS.zip) · [看连续转头对比](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.1/downloads/Strands.mp4) · [看全身演示](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.1/downloads/StarTail.mp4)

## 导入 VTube Studio

1. 解压后，将完整的 **StarTail** 文件夹放入 Live2DModels。入口为 `StarTail/StarTail.model3.json`。升级前备份旧模型的本机设置。
2. 初次加载选择 **Auto-Setup**。头部 X、Y、Z 范围为 ±30，摄像头近景可先用 X ±24、Y ±20、Z ±18。
3. 启用物理。可将 Idle Animation 设为 `Motions/01_Breathe.motion3.json`。
4. 保留模型下的全部纹理目录。两版都用一个额外的 1024 补绘纹理页，原有纹理采样沿用 v1.4.0。

两版保留 18 种情绪、8 种特效和 12 段动作。视频采用编排输入，真人面捕仍待实机验证。

[直播设置](docs/QuickStart.md) · [面捕参数](docs/Parameters.csv) · [发束清单](docs/Strands.csv) · [离线表情工坊](https://raw.githubusercontent.com/ccy54185-byte/live2dmyself/v1.4.1/downloads/StarTail_Expressions.zip)

[迭代日志](CHANGELOG.md) · [项目接手说明](docs/Handoff.md) · [下载校验](downloads/SHA256SUMS)

分层画稿、局部修订稿和绑定源码单独交付。公开下载不代表授予角色的商业使用或转售许可。
