# CyberTank · 赛博鱼缸

一块 ESP32-S3 开发板加一块 240×240 方屏，做成一个会慢慢长大的像素水族箱。

运行在「闪猫1号 DIY 套件」的摄像头版开发板上。套件购买方式见文末。

<img src="assets/device.jpg" width="680" alt="CyberTank 实拍">

## 功能

- 8 种像素生物：小丑鱼、小虾、水母、小蟹、海马、章鱼、小蜗牛、海星。随机 4~5 只，随机配色。
- 累计通电 24 小时从幼体长到完全体；喂得勤会快一些，大约 16~20 小时。
- 饥饿分三个阶段：沉底、趴底、✕ 眼。不会死，喂食后还能恢复。
- 4 类植物（海带、丛生水草、阔叶草、羽毛藻），加上石头、贝壳、珊瑚，随游戏时间慢慢长出来。
- 按 BOOT 撒鱼食。食物慢慢往下沉，附近的生物按自己的速度游过去吃；趴底的会等食物落到沙面再挪过去。
- 手机连上鱼缸自己的热点，可以看每条生物的状态，也能投喂和重置。

<img src="assets/preview-tank.jpg" width="680" alt="鱼缸画面">

## 硬件

整机基于闪猫1号 DIY 套件的摄像头版开发板：

| 部件 | 参数 |
|---|---|
| 主控 | ESP32-S3，16MB Flash，8MB Octal PSRAM |
| 屏幕 | ST7789，SPI，240×240 方屏，1.54 寸 |
| 按键 | BOOT（GPIO0） |
| 外壳 | 套件自带的亚克力方块外壳 |

固件使用的引脚：

| 信号 | GPIO |
|---|---|
| SCLK | 48 |
| MOSI | 45 |
| DC | 47 |
| RST | 1 |
| CS | 不接 |
| 背光 | 38 |
| BOOT | 0 |

换别的 ESP32-S3 板子也能跑，改 `firmware/CyberTank.ino` 顶部的 `PIN_*` 常量就行。

## 烧录

### 预编译固件

```bash
pip install esptool
esptool.py --chip esp32s3 -p <串口> -b 460800 write_flash 0x0 firmware/prebuilt/cybertank-merged.bin
```

串口在 macOS 上是 `/dev/cu.usbmodem*`，Windows 是 `COM3` 之类，Linux 是 `/dev/ttyACM0`。也可以直接跑 `tools/flash.sh <串口>`。

烧完自动重启，屏幕直接出鱼缸。

### 从源码编译

Arduino IDE 2.x，安装 ESP32 开发板支持 3.3.x，以及这几个库：

- Adafruit ST7735 and ST7789 Library 1.11.0
- Adafruit GFX Library 1.12.6
- Adafruit BusIO 1.17.4

打开 `firmware/CyberTank.ino`，开发板选 ESP32S3 Dev Module，设置：

- Flash Size：16MB
- PSRAM：OPI PSRAM
- USB CDC On Boot：Enabled
- Partition Scheme：16M Flash

或者用 arduino-cli：

```bash
arduino-cli compile --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,CDCOnBoot=cdc" firmware/CyberTank
arduino-cli upload  --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,CDCOnBoot=cdc" -p <串口> firmware/CyberTank
```

## 使用

| 操作 | 效果 |
|---|---|
| 短按 BOOT | 撒 5 颗鱼食 |
| 长按 BOOT 5 秒 | 重置鱼缸，重新随机一套生态 |

### 手机控制台

1. 手机 WiFi 连接热点 `CyberTank`（开放网络，无密码）。
2. 一般会自动弹出控制台。没弹就打开浏览器访问 `http://192.168.4.1`。
3. 页面上是鱼缸概况和每条生物的状态：心情、生命值、距上次进食、体质、成长进度、当前阶段。下方有投喂和重置按钮。

打开页面时，页面会把手机时间发给鱼缸，用来补算关机期间的成长。板子上没有电池 RTC，只能靠这个。

热点本身不联网，连接时手机没有外网是正常的。

### 串口命令

波特率 115200。

| 命令 | 作用 |
|---|---|
| `FEED` | 投喂 |
| `STATE` | 打印每条生物的状态 |
| `SAVE` | 立即存档 |
| `RESET` | 重置鱼缸 |
| `SIM 24` | 模拟推进 24 小时，用于调试成长和饥饿 |

## 规则

- 每天喂一次，大约一天长满；不喂会慢慢变弱。
- 24 小时没吃：沉到水底。
- 48 小时没吃：趴在沙上，眼睛变 ✕。
- 继续不喂也不会死。喂食后，食物沉到身边，它会慢慢挪过去吃，再花十几秒恢复。
- 鱼食不是所有生物同时抢。每条有自己的反应时间，饿了才积极，刚吃过的往往懒得动。
- 关机不会继续计时。插着电就按实际时间算；拔电后重新插上，只接着累计通电时长。手机打开一次控制台可以补算关机的那段。

## 自定义

| 想改什么 | 位置 |
|---|---|
| 成长快慢 | `FULL_GROW_HOURS`，默认 24 |
| 初始和最大体型 | `sprites.h` 中 `SPECIES[]` 的 `kmin` / `kmax` |
| 物种、配色、体质 | `sprites.h` 中 `SPECIES[]` |
| 饥饿节奏 | `careKeyOf()` 里的 8 / 24 / 48 小时 |
| 标题和热点名 | `AP_SSID` |
| 引脚 | `CyberTank.ino` 顶部的 `PIN_*` |

精灵数据是 `uint8_t` 数组，格式为 `{宽, 高, 像素...}`。像素值 0 是透明，1 描边，2 暗部，3 主色，4 亮部，5 鳍，6 眼白，7 瞳孔，运行时按物种基色生成调色板。

## 文件

```
firmware/
  CyberTank.ino            主固件：生态模拟、渲染、热点控制台
  sprites.h                8 个物种的像素数据与参数
  prebuilt/
    cybertank-merged.bin   预编译整包固件，0x0 烧录
assets/                    实拍图和画面截图
docs/DESIGN.md             实现说明
tools/flash.sh             烧录脚本
```

## 常见问题

**屏幕花屏或黑屏。** 检查引脚是否和表里一致。不同批次的 ST7789 可能需要改初始化参数，比如 `invertDisplay()` 的开关。

**手机连上热点但打不开页面。** 等两三秒再刷新。iOS 如果提示无互联网，选保持连接。

**为什么还要连热点，不能直接联网？** 这版不联网，也就没有配网流程。鱼缸只需要一个本地网页看状态，用热点是最省事的做法。

**鱼会不会饿死。** 不会。最差是趴在底下、眼睛 ✕、生命值 8%，喂了就能恢复。

**能不能显示别的物种。** 可以。`sprites.h` 里加一组精灵和参数，`SPECIES[]` 里加一行。

## 购买

本项目基于闪猫1号 DIY 套件实现：

- 套件（淘宝）：https://e.tb.cn/h.j3NzfVzkfnpr2ly?tk=bgcvTDHPUY7
- 店铺：https://shop343202573.taobao.com
- 官网：https://shanmaotech.cn

## 许可证

CC BY-NC-SA 4.0，与闪猫1号的开源协议一致。见 [LICENSE](LICENSE)。
