# CyberTank · 赛博鱼缸

一块 ESP32-S3 开发板加一块 240×240 方屏，养在桌上的像素生态鱼缸。

鱼会慢慢长大，水草会自己冒出来；饿了会趴在底下、眼睛打叉，投喂就能救回来。手机连上鱼缸的热点，能看到每条鱼的心情和状态，也能远程喂食。

运行在「闪猫1号 DIY 套件」的摄像头版开发板上。套件购买方式见文末。

<img src="assets/device.jpg" width="680" alt="CyberTank 实拍">

## 它会做什么

- 8 种像素小生物：小丑鱼、小虾、水母、小蟹、海马、章鱼、小蜗牛、海星。每缸随机 4~5 只，配色也随机。
- 会自己长大。通电养着，一天左右就从幼体长到完全体。
- 会饿。饿久了沉到水底，再久就趴在沙上、眼睛变 ✕，但不会死，喂了还能恢复。
- 会吃。按下 BOOT 撒鱼食，食物慢慢落下来，附近的生物游过去吃，趴底的会等食物落到沙面再挪过去，不是一拥而上。
- 水草、石头、贝壳、珊瑚会随时间慢慢长出来，一缸会越养越热闹。
- 手机连上热点 CyberTank，可以看每条生物的心情、生命值、成长进度，也能投喂和重置鱼缸。

<img src="assets/preview-tank.jpg" width="680" alt="鱼缸画面">

## 硬件

整机基于闪猫1号 DIY 套件的摄像头版开发板：

| 部件 | 参数 |
|---|---|
| 主控 | ESP32-S3，16MB Flash，8MB Octal PSRAM |
| 屏幕 | ST7789，SPI，240×240 方屏，1.54 寸 |
| 按键 | BOOT（GPIO0） |

## 烧录

预编译固件：

```bash
pip install esptool
esptool.py --chip esp32s3 -p <串口> -b 460800 write_flash 0x0 firmware/prebuilt/cybertank-merged.bin
```

串口在 macOS 上是 `/dev/cu.usbmodem*`，Windows 是 `COM3` 之类，Linux 是 `/dev/ttyACM0`。也可以直接跑 `tools/flash.sh <串口>`。

从源码编译：Arduino IDE 2.x，ESP32 开发板支持 3.3.x，加上 Adafruit ST7735/ST7789、GFX、BusIO 三个库，开发板选 ESP32S3 Dev Module，Flash Size 16MB、PSRAM 选 OPI、USB CDC On Boot 选 Enabled。或者用 arduino-cli，命令见 `docs/DESIGN.md`。

## 使用

| 操作 | 效果 |
|---|---|
| 短按 BOOT | 撒 5 颗鱼食 |
| 长按 BOOT 5 秒 | 重置鱼缸，重新随机一套生态 |

手机控制台：连上热点 `CyberTank`（开放网络，无密码），一般会自动弹出页面，没弹就打开 `http://192.168.4.1`。热点本身不联网，手机连上时没有外网是正常的。

页面打开时会把手机时间发给鱼缸，用来补算关机期间的成长。板子没有电池 RTC，只能靠这个。

## 玩法

没什么复杂的。插上电让它自己跑，想起来就按一下 BOOT 喂鱼，看它们游过来吃。手机连上看一眼每条鱼最近过得怎么样。养着就好。

不喂也不会死，只是会一直趴在底下；喂食能救回来。

## 自定义

| 想改什么 | 位置 |
|---|---|
| 成长快慢 | `FULL_GROW_HOURS` |
| 初始和最大体型 | `sprites.h` 中 `SPECIES[]` 的 `kmin` / `kmax` |
| 物种、配色、体质 | `sprites.h` 中 `SPECIES[]` |
| 饥饿节奏 | `careKeyOf()` |
| 热点名 | `AP_SSID` |

精灵数据是 `uint8_t` 数组，格式为 `{宽, 高, 像素...}`。0 透明、1 描边、2 暗部、3 主色、4 亮部、5 鳍、6 眼白、7 瞳孔。

## 常见问题

**屏幕花屏或黑屏。** 检查屏幕接线和固件里的引脚定义是否一致。不同批次的 ST7789 可能需要改初始化参数，比如 `invertDisplay()`。

**手机连上热点但打不开页面。** 等两三秒再刷新。iOS 提示无互联网时选保持连接。

**鱼会不会饿死。** 不会。

## 购买

本项目基于闪猫1号 DIY 套件实现：

- 套件（淘宝）：https://e.tb.cn/h.j3NzfVzkfnpr2ly?tk=bgcvTDHPUY7
- 店铺：https://shop343202573.taobao.com
- 官网：https://shanmaotech.cn

## 许可证

CC BY-NC-SA 4.0，与闪猫1号的开源协议一致。见 [LICENSE](LICENSE)。
