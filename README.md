# ClearS3 · 极简大字表盘

**一眼看清时间，其他信息恰到好处。**

为 Xiaomi Watch S3 设计的极简数字表盘。以超大数字为视觉中心，黑底、高对比度，顶部只保留电量、天气、温度与必要时出现的口罩提醒。没有多余装饰，也不需要在一堆数据里寻找时间。

[下载 ClearS3 V24 (.bin)](ClearS3_v24.bin?raw=true) · [English](#english)

## 表盘预览

### 一位小时 · 6:08

![V24 一位小时，亮屏与息屏 AOD 对照](https://github.com/jiangciyang66-netizen/ClearS3/raw/fbf2eb9e11c8fc6455598826e6696e8a765c9e4a/ClearS3_v24_preview.png)

省去小时的前导零，三位数字整体居中。示例 Plume 80，口罩图标隐藏。

### 两位小时 · 12:08

![V24 两位小时，亮屏与息屏 AOD 对照](ClearS3_v24_preview_2digit.png)

四位数字使用独立的居中布局。示例 Plume 132，顶部显示口罩图标。

*以上四种效果均由已发布 V24 BIN 解包后的实际图像资源与布局数据渲染，左为亮屏，右为 AOD（息屏常显）；天气、电量及空气质量均为演示值，非实机截图。自动切换和口罩触发仍待完整实机验证。*

## 主要功能

- **超大时间**：一位和两位小时分别居中，避免前导零，抬腕即读。
- **AOD 常显**：保留大号时间，状态栏采用低亮度单色显示。
- **电量一目了然**：动态填充式电池图标，亮屏时低电量黄/红色提示。
- **天气与温度**：紧凑顶部栏显示天气图标和摄氏气温，随手机位置及同步数据更新。
- **按需口罩提醒（实验性）**：Plume 指数达到 125 时显示，否则隐藏。该阈值为个人预防设定，并非美国 EPA AQI 阈值；实际效果依赖数据同步、固件支持。

## 下载与安装

[最新版 ClearS3 V24 (.bin)](ClearS3_v24.bin?raw=true) · [V18 备用版](ClearS3_v18.bin?raw=true)

适用设备：Xiaomi Watch S3（M2313W1，466×466 AMOLED）；国行软件 4.8.0 已进行实机外观测试。

1. 使用 Android 上的 [Gadgetbridge](https://gadgetbridge.org/) 连接手表，通过文件安装器安装 BIN。
2. 使用 [Breezy Weather](https://github.com/breezy-weather/breezy-weather) 同步天气。当前位置使用 GPS，天气与空气质量可选 Open-Meteo。
3. 保留原厂表盘备用。V24 的自动双排版及口罩逻辑已完成结构验证，跨小时切换、空气质量触发仍待完整实机验证。

## 构建

[下载完整构建源码](ClearS3_v24_source.zip?raw=true)（含构建脚本、字体、第三方许可）。

解压源码包后进入解压目录。需要 Python 3、Pillow、Java 21 及 Noto Sans CJK Regular 字体（可通过 `NOTO_CJK_FONT` 指定字体路径）。

```sh
python3 -m pip install -r requirements.txt
bash build.sh
```

输出：`build/ClearS3_v24.bin`，同时生成预览并重新解包校验。

## English

**Time first. Essentials only.**

ClearS3 is a minimalist, high-legibility digital watch face for Xiaomi Watch S3. It features oversized time digits with separate centered layouts for single- and double-digit hours, a monochrome always-on display, a dynamic battery indicator, weather, temperature and an experimental mask indicator based on a personal-prevention threshold of Plume 125 in V24.

The previews above show each hour layout in active and always-on modes, rendered directly from the published V24 assets with illustrative data. On-device validation of automatic layout switching and the mask indicator is still pending.

Install the [V24 BIN](ClearS3_v24.bin?raw=true) via Gadgetbridge on Android and use Breezy Weather for data sync. Keep a stock watch face as a fallback.

## Credits

- 打包工具与格式参考：[xiaomi-watch-s3-diy](https://github.com/thecoolboyhan/xiaomi-watch-s3-diy)（工具源码 MIT，见源码压缩包 tools/LICENSE）和 [Mi-Create](https://github.com/ooflet/Mi-Create)。
- 字体：[Inter](https://rsms.me/inter/)（OFL 1.1，见源码压缩包 fonts/OFL-Inter.txt）、[Noto Sans CJK](https://github.com/notofonts/noto-cjk)。
- 布局及电池、天气和口罩图案独立制作。非官方第三方表盘，与 Xiaomi、Gadgetbridge 无官方关联。

**喜欢这种干净、实用的设计？欢迎点个 ⭐ Star！ If ClearS3 is useful to you, a star is appreciated.**
