# ClearS3 · 极简大字表盘

**一眼看清时间，其他信息恰到好处。**

专为 Xiaomi Watch S3 设计的极简数字表盘。黑底、大字、高对比度，没有不必要的装饰和复杂数据。

![ClearS3 V23 与 V24 息屏渲染对比](ClearS3_v24_preview.png)

*V23 与 V24 AOD 构建渲染对比，示例数据，非实机截图。*

## 功能

- **超大数字**：一位、两位小时分别居中排版。
- **AOD 息屏常显**：大号时间，单色低亮度状态栏。
- **动态电量**：无数字填充式电池图标，低电量黄/红色提醒（亮屏）。
- **实时天气**：天气图标与摄氏气温，随手机位置更新。
- **空气质量提醒（实验性）**：Plume 指数达到 125 时显示口罩图标；实际效果依赖数据同步与固件支持，不能用来替代官方健康建议。

## 下载与安装

[下载最新版 ClearS3 V24 (.bin)](ClearS3_v24.bin?raw=true) · [V18 备用版](ClearS3_v18.bin?raw=true)

适用设备：Xiaomi Watch S3（M2313W1，466×466 AMOLED）；国行 4.8.0 已进行实机外观测试。

Android 使用 [Gadgetbridge](https://gadgetbridge.org/) 连接手表，通过其文件安装器安装 BIN。使用 [Breezy Weather](https://github.com/breezy-weather/breezy-weather) 向 Gadgetbridge 同步天气；当前位置使用 GPS，天气与空气质量可选 Open-Meteo。

V24 的自动双排版与口罩逻辑已完成结构验证，跨小时切换、空气质量触发仍待完整实机验证。保留一个原厂表盘备用。第三方表盘并非官方固件或官方应用。

## 构建

解压下方源码包，再进入解压目录。需要 Python 3、Pillow、Java 21 及 Noto Sans CJK Regular 字体（可通过 `NOTO_CJK_FONT` 指定字体路径）。

```sh
python3 -m pip install -r requirements.txt
bash build.sh
```

输出：`build/ClearS3_v24.bin`，同时生成预览并重新解包校验。

[下载完整构建源码](ClearS3_v24_source.zip?raw=true)（含构建脚本、字体、第三方许可）。

## Credits

- 打包工具与格式参考：[xiaomi-watch-s3-diy](https://github.com/thecoolboyhan/xiaomi-watch-s3-diy)（工具源码 MIT，见源码压缩包 tools/LICENSE）和 [Mi-Create](https://github.com/ooflet/Mi-Create)。
- 字体：[Inter](https://rsms.me/inter/)（OFL 1.1，见源码压缩包 fonts/OFL-Inter.txt）、[Noto Sans CJK](https://github.com/notofonts/noto-cjk)。
- 布局及电池、天气和口罩图案独立制作。与 Xiaomi、Gadgetbridge 无官方关联。

**喜欢这种干净、实用的设计？欢迎点个 ⭐ Star！**

## English

A minimalist, high-legibility digital watch face for Xiaomi Watch S3: oversized time, always-on display, battery indicator, weather and an experimental Plume-based mask reminder. Install the BIN via Gadgetbridge, with Breezy Weather for weather sync. Keep a stock face as a fallback. V24's conditional layouts and AQI indicator are experimental.

If you find it useful, a star is appreciated!

