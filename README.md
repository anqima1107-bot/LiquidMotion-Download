# LiquidMotion

**VST3 · Beta · 7-day offline trial**

[Windows x64](https://github.com/anqima1107-bot/LiquidMotion-Download/releases/download/v1.0.0-beta.1/LiquidMotion_Beta_Windows_x64.zip)　·　[macOS · Apple Silicon](https://github.com/anqima1107-bot/LiquidMotion-Download/releases/download/v1.0.0-beta.1/LiquidMotion_Beta_macOS_arm64.zip)　·　[中文说明](#中文说明)

LiquidMotion 是一款实时音频插件，可将任意输入声音的质感转换为六类液态运动声音（水滴、气泡、雨、溪流、咕噜声、海浪）。

项目使用 Python 开展了水声分类、时间结构分析及非水声对照分析三组机器学习实验。基于 JUCE 开发的插件可在声音转换过程中独立控制音高、时间结构和材质特征的保留程度。

LiquidMotion is a real-time audio plug-in that transforms the texture of any input into six types of water sounds: droplets, bubbles, rain, streams, gurgles and waves.

The project included three sets of machine learning experiments in Python covering water sound classification, temporal structure analysis and comparisons with non-water sounds. The JUCE plug-in lets you independently adjust how much of the source’s pitch, temporal structure and material character is retained during the transformation.

**Droplet · Bubble · Rainfield · Stream · Gurgle · Wave**

[![LiquidMotion · Bubble preset](LiquidMotion-preview.jpg)](https://github.com/anqima1107-bot/LiquidMotion-Download/releases/download/v1.0.0-beta.1/LiquidMotion-Demo.mp4)

**[Download demo · 下载中英双语演示](https://github.com/anqima1107-bot/LiquidMotion-Download/releases/download/v1.0.0-beta.1/LiquidMotion-Demo.mp4)**　MP4 · 4 min · 34.7 MB

Recorded with an earlier prototype. The current interface may look slightly different.  
视频使用早期原型录制，界面与当前版本略有不同。

### Get started

1. Unzip the download. Copy the entire `LiquidMotion.vst3` folder to the VST3 folder for your system.
   - Windows x64 — `C:\Program Files\Common Files\VST3\`
   - macOS arm64 — `~/Library/Audio/Plug-Ins/VST3/`
2. Rescan VST3 plug-ins in your DAW and insert LiquidMotion on an audio track.
3. Click **Start Free 7-Day Trial**. The trial works offline.

Try **Droplet** on short, percussive sounds and **Stream** on a single melodic line. This research prototype can follow some rhythms more closely than pitch changes. Both builds are undergoing DAW testing. The Apple Silicon build is ad-hoc signed and has not been notarized by Apple. macOS may block it.

### Permanent licence

Email [anqima1107@outlook.com](mailto:anqima1107@outlook.com?subject=LiquidMotion%20licence) for pricing and purchase. Licences are issued manually for up to three active computers. Keep your Machine ID out of public posts.

---

## 中文说明

[下载 Windows 64 位 VST3 试用版](https://github.com/anqima1107-bot/LiquidMotion-Download/releases/download/v1.0.0-beta.1/LiquidMotion_Beta_Windows_x64.zip)　·　[下载 Mac 版（Apple 芯片）](https://github.com/anqima1107-bot/LiquidMotion-Download/releases/download/v1.0.0-beta.1/LiquidMotion_Beta_macOS_arm64.zip)

23 段水声素材已内嵌，无需另行下载。

1. 解压后，将整个 `LiquidMotion.vst3` 文件夹复制到对应目录。
   - Windows — `C:\Program Files\Common Files\VST3\`
   - Mac — `~/Library/Audio/Plug-Ins/VST3/`
2. 在 DAW 中重新扫描 VST3，把插件插入有声音的音轨。
3. 点击 **Start Free 7-Day Trial**，即可离线试用 7 天。

可以先用 **Droplet** 试一段敲击声，再用 **Stream** 试一段单音旋律。目前是研究原型，节奏通常比音高更容易保留。两个版本仍在进行 DAW 兼容性测试。Mac 版仅支持 Apple 芯片，尚未通过 Apple 公证，可能被系统拦截。

**购买永久授权**请发邮件至 [anqima1107@outlook.com](mailto:anqima1107@outlook.com?subject=LiquidMotion%20licence)。授权由人工签发，最多同时激活 3 台电脑。请勿在公开页面发送机器码。

Sound credits / 素材署名见压缩包内的 `SOUND_ASSET_CREDITS.txt`。
