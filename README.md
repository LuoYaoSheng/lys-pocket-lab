# Pocket Lab

一台用微雪 ESP32-S3 带屏开发板做的便携测试终端。

做不同的硬件项目时，我经常要测屏幕、六轴和摄像头。手上刚好有一块微雪 ESP32-S3-Touch-LCD-2-C，就围着它画了四件打印外壳，装上 OV5640 摄像头、按钮、开关和电池。这样每次要试新点子，拿这台样机换个程序就能继续做。

![Pocket Lab 原型亮屏实拍](photos/prototype.jpg)

## 原型做到哪一步

- 已组装实物样机，拍到了 USB 接入后亮屏、LCD 色条和摄像头实时预览。
- 六轴手柄和天气站是接下来想尝试的用途。
- 外壳模型与固件待版本核对和授权确认后发布。本页先记录实物原型与制作过程。

## 制作过程

先围着开发板画外壳并检查装配顺序，再打印主壳、隔板、后托和后盖。上桌实装时，先装板屏和隔板，理线后试配后托，把电池放进去，最后合盖紧固。装好后用 USB 和验机程序检查屏幕、摄像头。

| 四件打印外壳取件 | 装配前的零件 |
| --- | --- |
| ![打印平台上的四件白色外壳零件](photos/print-bed.jpg) | ![工作台上的开发板、打印件和配件](photos/parts.jpg) |

| 合盖后的背面 | LCD 色条实测 |
| --- | --- |
| ![手持原型展示后盖和开孔](photos/assembled-back.jpg) | ![原型 LCD 显示红绿蓝及灰阶色条](photos/lcd-color-bars.jpg) |

## English summary

Pocket Lab is a DIY portable test terminal built around a Waveshare ESP32-S3-Touch-LCD-2-C. A four-part printed enclosure houses the display board, an OV5640 camera, buttons, a switch and a battery. The filmed prototype shows USB boot, LCD color bars and a live camera preview. Motion-controller and weather-station experiments are planned. This page presents the prototype and its build photos. Enclosure files and firmware are pending release.
