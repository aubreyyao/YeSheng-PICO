# Ye Sheng · 叶生

*A six-act interactive VR shadow play adapted from Pu Songling’s Strange Tales from a Chinese Studio.*

[Download the latest festival build for PICO (APK, 428 MiB)](https://github.com/aubreyyao/YeSheng-PICO/releases/latest/download/YeSheng-PICO.apk) · [中文说明](#中文说明)

![Ye Sheng, a scholar in a blue robe, climbing a staircase of books toward an examination gate.](the-staircase-of-books.jpg)

## The experience

Open a book, lift a paper scholar from its pages, and set him on a staircase made of books. Ye Sheng longs to have his writing recognised. When he fails the imperial examinations, a pupil gives him a chance to pass on what he knows. Six miniature shadow theatres unfold around a courtyard. As you carry Ye Sheng from one stage to the next, the same hand that turns the first page becomes the puppeteer’s hand.

The artists drew the figures in the style of Shaanxi shadow puppetry. Each head, sleeve and limb moves on its own joint against layers of painted scenery.

## For festival reviewers

**Watch on FilmFreeway.** The full playthrough runs **9 min 34 sec** and includes English subtitles. Open the video player on the *Ye Sheng* project attached to your submission to watch all six acts and the end credits.

**Play in a headset.** Allow about **10 minutes** for one person, seated. The downloadable build uses hand tracking on **PICO 4 Ultra**. The original literary text and the headset menus are in Chinese.

1. Download the APK above, transfer it to the headset and open it in the headset’s file manager to install. If your headset is already set up for Android debugging, you can install it from a computer with `adb install -r YeSheng-PICO.apk`.
2. Open **叶生·比赛展示** in the app library. Enable hand tracking if prompted. Select **邀您启卷** (“Open the book”) to begin.
3. When a light appears, pinch to lift Ye Sheng, carry him to the illuminated spot, and release to set him down. At the end, select **退出观看** (“Exit”).

## Credits

**Director**　Yuchen Yao  
**Art and design**　Chenxi Yang and Yuchen Yao

---

## 中文说明

《叶生》是一部取材自蒲松龄《聊斋志异·叶生》的六幕交互皮影剧场。观众用手翻开书册，提起和安放叶生，与纸影人物一同经历故事。

### 下载比赛版

[下载《叶生》比赛版 APK（约 428 MiB）](https://github.com/aubreyyao/YeSheng-PICO/releases/latest/download/YeSheng-PICO.apk)

也可以在本仓库首页打开 **Releases**，选择带有 **Latest** 标记的版本，展开 **Assets**，下载扩展名为 `.apk` 的安装包。适用设备为 PICO 4 Ultra，使用手势追踪，可坐姿体验。

### 安装与观看

1. 将 APK 传到头显，通过文件管理器打开安装。已设置 Android 调试工具的评审也可使用下方命令安装。
2. 在头显应用库打开「叶生·比赛展示」。如系统询问手势追踪权限，请允许。
3. 按「邀您启卷」进入，依提示开书。光点出现时，捏住叶生，移至发光处并松手。片尾结束后可选择「退出观看」。

在下载目录运行以下命令时，请将引号内的路径换成实际下载的 APK 文件名。

```sh
adb install -r "YeSheng-PICO.apk"
```

### 安装包校验

当前比赛版为 `pico-contest-3`（2026 年 11 月 30 日）。APK 大小为 448,665,640 字节。SHA-256 校验值为 `ab5c84c1d59afb0b8a1cc3c3b0c4c0c89aa3f04471b42deb96090b6acb5caa88`。
