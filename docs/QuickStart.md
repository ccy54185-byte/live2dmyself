# 星尾直播设置

## 首次导入与升级

1. 选用一个版本。解压后保留整个 StarTail 文件夹，放入 VTube Studio 模型目录。应能直接看到 `Live2DModels/StarTail/StarTail.model3.json` 和同级的 `.moc3`。请勿单独移动纹理、动作或物理文件。
2. 从 v1.2 升级时，旧版 Y 方向的最大输出通常是 ±20。新版是 ±30，可保留 ±20 作为更温和的面捕范围。升级前先在模型目录外备份旧文件夹和个人的 `.vtube.json`。两个版本同名，建议使用全新目录加载，避免把旧的动作、个人映射和两套贴图混在一起。
3. 重新打开模型列表，选择星尾。首次运行 **Auto-Setup** 生成本机配置，选择电脑摄像头或手机追踪，正对镜头校准。先不加载表情，分别眨眼、说话、转头。
4. 开启模型物理，在 **Idle Animation** 选择 `Motions/01_Breathe.motion3.json`。它包含 8 秒呼吸、重心、错峰抬爪、展指、耳朵、后脚、摆尾与微风。若有自动呼吸输入，将呼吸交给其中一路。其他播放器可能需要宿主循环触发 Idle 组第 0 项。
5. 加入几个热键，推荐表情切换、清除全部表情、挥爪和点头。设备不同，自动映射会有差异，按下表检查输入输出。说明和参数表给出的数值是调校起点。

## 电脑摄像头

| VTS 输入 | 输出参数 | 调整方法 |
|---|---|---|
| FaceAngleX、Y、Z | ParamAngleX、Y、Z | 模型范围 X、Y、Z 均为 ±30。近景先用 X ±24、Y ±20、Z ±18，避免前爪常挡到眼角 |
| FaceAngleX、Y、Z | ParamBodyAngleX、Y、Z | 头部已有肩颈联动，身体从 ±4、±3、±3 开始。如果已有独立身体追踪，可换成相应输入 |
| EyeOpenLeft、Right | ParamEyeLOpen、ParamEyeROpen | 闭眼 0，睁眼 1。角色左眼为画面右侧的红眼，镜像时以实际动作核对 |
| EyeLeftX、Y | ParamEyeBallX、Y | 双眼跟随，试用输出 ±0.75。如果普通摄像头视线飘动，可收窄范围 |
| BrowLeftY、BrowRightY | ParamBrowLY、ParamBrowRY | 放松时输出约 0。若只提供 Brows，左右可共用 |
| MouthSmile | ParamMouthForm | 中性 0，微笑约 0.9，负值留给委屈表情 |
| MouthOpen | ParamMouthOpenY | 合口时 0，充分张口时 1。常态露牙时先校准静止下限 |
| MouthSmile | ParamEyeLSmile、ParamEyeRSmile | 可选，微笑时抬下眼睑。ParamEyeSquintL、R 可以额外控制轻眯 |

瞳孔 ParamPupil 与整个虹膜 ParamEyeBallForm 分开。可使用惊讶、专注、紧张等表情改变，也可用 MouthOpen 小幅缩瞳。保留默认值即可进行基础面捕。手机输入中若有 MouthX、CheekPuff，可分别绑定 ParamMouthX、ParamPuff。不同设备和追踪器提供的输入会有差异。

## 说话与五元音

基础模式只需 MouthOpen 和 MouthSmile。需要元音口型时，在 VTube Studio 中启用麦克风和唇形同步，分别把 VoiceA、VoiceI、VoiceU、VoiceE、VoiceO 映射到 ParamA、ParamI、ParamU、ParamE、ParamO，输入和输出均从 0 至 1。可将开口改用 VoiceVolumePlusMouthOpen，避免多路同时写 ParamMouthOpenY。五元音只改变嘴形，开口量仍决定嘴是否打开。音素识别由宿主提供，视频通过编排参数演示。

## 头发、双爪与尾巴

- 待机用 ParamWind 驱动微风。关闭待机动作时，快速转头与点头仍会带动刘海和发尖，倾头时发尖随重力方向下垂。通常无需给物理输出再指定摄像头输入。逐束映射见 [Strands.csv](Strands.csv)。
- 每只前爪各有四组手指和指垫。ParamPawL、R 控制抬落，ParamSpreadL、R 控制每只爪的四指张开。手掌与上臂随躯干一起走。没有逐指摄像头识别。
- 尾根、卷尾和尾穗分别有惯性。若没有任何跟随动作，检查物理是否启用以及模型旁的 StarTail.physics3.json 是否保留。动作与物理交由宿主播放。
- 若低帧率影响直播，优先切换 Lite。它使用单张 2048 贴图，同样支持 34 束头发的转向与变形，部分物理输入由多束头发共用。

## 动作与表情

| 动作文件 | 表现与使用 |
|---|---|
| 01_Breathe | 8 秒待机，可在说话和眨眼的同时循环 |
| 02_Wave、03_Listen、04_Stretch | 单爪挥动、侧耳听、伸展 |
| 05_Pat、06_Swish | 交替拍爪、摆尾 |
| 07_Nod、08_Shake、09_Tilt | 点头、摇头和歪头，单独的动作通道叠加面捕 |
| 10_Hello、11_Hop | 双爪打招呼、蹦跳 |
| 12_Yawn | 哈欠会主动闭眼和张口，讲话时慎用 |

01 至 10 号情绪依次为微笑、大笑、露牙、单眼眨、惊讶、委屈、鼓腮、星星眼、睡意和好奇。11 至 18 号依次为专注、吐舌、撒娇、害羞、生气、疑惑、紧张和欢呼。FX01 至 FX08 依次为星光、爱心、泪光、红晕、汗滴、气鼓鼓、问号、困意。

建议用 08_Stars 配 FX01_Stars、13_Please 配 FX02_Hearts、06_Droop 配 FX03_Tears、16_Puzzled 配 FX07_Question。避免同时激活多个固定同一参数的表情。如果宿主每次加载表情都会清除上一个，在离线工坊中将情绪和特效导出为同一文件。

解压工坊压缩包后，在浏览器打开 StarTail_Expressions.html。选择情绪或只叠加特效，调整 25%、50%、75%、100% 四档强度及淡入淡出时间，选中保留面捕口型或眨眼来移除对应固定值。预览由原生静帧与特效图层合成，实际动效以播放器为准。导出后把新文件放到 Expressions 文件夹，重新加载模型并设置表情热键。其他宿主可能还需要将自定义表情加入 model3.json 的 FileReferences.Expressions。

## 兼容范围

入口为 StarTail.model3.json，二进制使用 MOC3 3.03。需要支持自定义 Cubism 3.03 或更新格式的宿主。只支持旧 .moc 或 VRM 的应用无法直接载入。VTube Studio 负责设备校准和热键，本包不附个人配置。模型透明，视频里的蓝色是录制背景。

[官方模型导入](https://github.com/DenchiSoft/VTubeStudio/wiki/Loading-your-own-Models)　·　[官方输入说明](https://github.com/DenchiSoft/VTubeStudio/wiki/VTS-Model-Settings)　·　[完整参数表](Parameters.csv)　·　[测试范围](QA.md)
