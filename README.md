# myborad | 电路板三维模型

用于机械布局、安装位置及对插检查。不是制板、接线或供电依据。

| 文件 | 内容与来源 |
| --- | --- |
| [RAMPS 1.6 实物参考 V01](boards/RAMPS_1.6_V01.blend) | 根据 [BIGTREETECH RAMPS 1.6 工程](https://github.com/bigtreetech/ramps-1.6) 的焊盘、孔位和层图重建。板厚和部分器件高度为估算。 |
| [Arduino Mega 2560 Rev3e + RAMPS 1.6](boards/Mega2560_Rev3e_RAMPS16.blend) | 含 Mega 单板及与 RAMPS 1.6 对插两个场景。Mega 轮廓、孔位和排针位置由 [Arduino 官方 EAGLE CAD](https://docs.arduino.cc/hardware/mega-2560/) 转为三维，器件高度和叠装深度为参考。 |

Blender 5.0.1。板层贴图已打包在模型里。GitHub 文件页可用 **Download raw file** 下载。

Mega 派生参考几何基于 Arduino S.r.l. 官方设计，按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 标注；第三方资料保留各自权利。
