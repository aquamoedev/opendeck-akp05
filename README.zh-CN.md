# OpenDeck 的 Mirabox N4 / Ajazz AKP05 插件

[English](README.md)

`opendeck-akp05` 是 OpenDeck 的设备插件，支持 Mirabox N4 系列、Ajazz AKP05 系列及其他兼容设备。完整型号和 USB VID:PID 见 [英文说明](README.md#supported-devices)。

## Mirabox N4 界面优化

**新版 N4 界面需要配合 [aquamoedev/OpenDeck](https://github.com/aquamoedev/OpenDeck) 使用。** 请选用包含 N4 布局改动的 OpenDeck 构建，再安装本插件。设备预览由 OpenDeck 主程序绘制，单独安装或升级插件不会切换界面。

新版预览按标准版 Mirabox N4（USB `6602:1001`）的硬件布局排列：

- 上方是两行各 5 个 LCD 按键。
- 中间是一块横向触摸屏，从左到右分为 4 区，各区显示对应 Encoder 动作的图像或反馈。
- 下方是 4 个实体旋钮，与屏区逐一对齐。旋钮本体没有显示屏，界面也只绘制旋钮外观。
- 每个屏区和下方旋钮共用同一个 Encoder 动作位，可从任一位置配置，已有动作无需迁移。

插件负责转发触摸、旋钮按压和旋转事件，并按屏区比例适配图像，减轻拉伸。上面的布局专用于标准版 Mirabox N4。N4E、N4 Pro 等型号的设备支持及整条屏幕图像传输条件见 [兼容性说明](README.md#experimental-continuous-strip)。

## 安装

1. 安装并运行包含上述布局的 [aquamoedev/OpenDeck](https://github.com/aquamoedev/OpenDeck)。
2. 下载 `opendeck-akp05.plugin.zip`，在 OpenDeck 中选择 **插件 → 从文件安装**。可从 [插件发布页](https://github.com/aquamoedev/opendeck-akp05/releases) 查看发布包，或使用本地构建的 ZIP。
3. Linux 用户将 [udev 规则](40-opendeck-akp05.rules) 安装到 `/etc/udev/rules.d/`，执行 `sudo udevadm control --reload-rules`。
4. 重新插拔设备并重启 OpenDeck，在设备列表中选择 **Mirabox N4**。将支持 Encoder 的动作拖到屏区或对应旋钮，即可配置该位置。

如果设备已识别，但预览仍把图像画在旋钮上，请确认正在运行的 OpenDeck 构建包含 N4 布局改动。

## 更多说明

- [旋钮灯光、亮度和振动配置](README.md#configuration)
- [从源码构建及打包](README.md#building)
