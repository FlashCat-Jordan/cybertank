<div align="center">

# CyberTank · 赛博鱼缸

**一块 ESP32-S3 开发板 + 一块 1.54 寸方屏，就是一个会自己生长的像素水族箱。**

8 种像素小生物 · 24 小时养成 · 手机热点控制台 · 全栈开源

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Platform: ESP32-S3](https://img.shields.io/badge/Platform-ESP32--S3-blue.svg)](https://www.espressif.com/)
[![Frame rate: ~25 FPS](https://img.shields.io/badge/FPS-~25-brightgreen.svg)]()

<img src="assets/device.jpg" width="760" alt="CyberTank 实拍：白色开发板上方的亚克力方块中显示像素鱼缸">

</div>

---

> **本项目基于「闪猫1号 DIY 套件」的摄像头版开发板实现**：ESP32-S3（N16R8）+ 240×240 ST7789 方屏 + BOOT 按键。
> 想自己动手做一个？[👉 去淘宝购买闪猫1号 DIY 套件](https://e.tb.cn/h.j3NzfVzkfnpr2ly?tk=bgcvTDHPUY7)

## 这是什么

CyberTank 是一个跑在桌面小方屏上的**像素生态鱼缸**：

- **8 种像素生物**：小丑鱼、小虾、水母、小蟹、海马、章鱼、小蜗牛、海星，随机 4~5 只、随机配色
- **会自己长大**：累计通电 24 小时从幼体长到完全体（喂得勤最快约 17 小时）
- **不会死**：最惨就是趴在底部、眼睛变 ✕、一动不动——喂食还能救回来
- **4 类植物**：海带、丛生水草、阔叶草、羽毛藻，会随时间越长越高、越长越密，还有石头、贝壳、珊瑚陆续出现
- **投喂互动**：按一下 BOOT 撒鱼食，食物缓缓落下，附近的生物按自己的速度慢悠悠游过来吃（趴底的会等食物沉到沙上再慢慢挪过去）
- **手机控制台**：手机连上鱼缸自己的热点 `CyberTank`（无密码），浏览器自动弹出控制台，能看每条生物的心情、生命值、成长进度、饥饿状态，也能远程投喂、重置鱼缸

<div align="center">
<img src="assets/preview-tank.jpg" width="760" alt="鱼缸全景：像素生物、水草、沙地与气泡">
<br><em>鱼缸运行画面（设计预览渲染，实际以屏幕为准）</em>
</div>

## 硬件

| 部件 | 说明 |
|---|---|
| 主控 | ESP32-S3，16MB Flash + 8MB Octal PSRAM（N16R8） |
| 屏幕 | ST7789 SPI 240×240 方屏（1.54 寸），SPI 模式 3，40MHz，反色开启 |
| 按键 | BOOT（GPIO0） |
| 外壳 | 闪猫1号 DIY 套件亚克力方块外壳（可选） |

**引脚定义**（与固件一致）：

| 信号 | GPIO |
|---|---|
| SCLK | 48 |
| MOSI | 45 |
| DC | 47 |
| RST | 1 |
| CS | 不接（-1） |
| BL 背光 | 38 |
| BOOT 按键 | 0 |

> 如果你用的是别的 ESP32-S3 板子，只需要改 `firmware/CyberTank.ino` 顶部的引脚常量即可。

## 快速开始

### 方式一：直接烧预编译固件（推荐，1 分钟）

1. 安装 esptool：`pip install esptool`
2. 用 USB 线连接开发板，确认串口：
   - macOS：`/dev/cu.usbmodem*`
   - Windows：`COM3` 之类
   - Linux：`/dev/ttyACM0`
3. 烧录：

```bash
esptool.py --chip esp32s3 -p <你的串口> -b 460800 write_flash 0x0 firmware/prebuilt/cybertank-merged.bin
```

> 也可以运行 `tools/flash.sh <串口>`（macOS / Linux）。

烧完自动重启，屏幕直接进入鱼缸，**开箱即用，不需要任何配网**。

### 方式二：从源码编译

**Arduino IDE 2.x**

1. 安装 ESP32 开发板支持（Boards Manager 搜索 `esp32`，版本 3.3.x）
2. 安装库：
   - Adafruit ST7735 and ST7789 Library（1.11.0）
   - Adafruit GFX Library（1.12.6）
   - Adafruit BusIO（1.17.4）
3. 打开 `firmware/CyberTank.ino`，开发板选择 **ESP32S3 Dev Module**，并设置：
   - Flash Size：**16MB**
   - PSRAM：**OPI PSRAM**
   - USB CDC On Boot：**Enabled**
   - Partition Scheme：**16M Flash (3MB APP/9.9MB FATFS)** 或默认 16M 方案
4. 编译上传。

**arduino-cli**

```bash
arduino-cli compile --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,CDCOnBoot=cdc" firmware/CyberTank
arduino-cli upload  --fqbn "esp32:esp32:esp32s3:FlashSize=16M,PSRAM=opi,CDCOnBoot=cdc" -p <串口> firmware/CyberTank
```

## 使用说明

### 设备按键

| 操作 | 效果 |
|---|---|
| **短按 BOOT** | 撒 5 颗鱼食 |
| **长按 BOOT 5 秒** | 重置鱼缸，重新随机一套生态 |

### 手机控制台

1. 手机 WiFi 连接热点 **`CyberTank`**（开放网络，无密码）
2. 一般会自动弹出控制台；没弹就打开浏览器访问 **http://192.168.4.1**
3. 页面上能看：
   - 鱼缸概况：第几天、生物数量、植物数量、上次喂食多久前
   - 每条生物：**心情**（满足 / 悠闲 / 游来游去 / 发呆 / 好奇 / 饿得慌 / 奄奄一息）、**生命值**、**距上次进食**、**体质**、**成长进度**、阶段（幼体 → 完全体）
   - 按钮：**投喂全体**、**重置鱼缸**
4. 打开页面时会自动把手机时间发给鱼缸，用来补算关机期间的成长（板子没有电池 RTC，只能靠这个兜底）

> 热点不联网是正常的：它就是鱼缸自己的局域网，不接外网也能用。

### 串口调试命令（115200）

| 命令 | 作用 |
|---|---|
| `FEED` | 投喂 |
| `STATE` | 打印每条生物的状态 |
| `SAVE` | 立即存档 |
| `RESET` | 重置鱼缸 |
| `SIM 24` | 模拟推进 24 小时（调试成长/饥饿用） |

## 玩法规则（大白话）

- **开局**：随机 4~5 只幼体，随机物种、随机配色，还有一缸第 0 天就很高的水草
- **长大**：累计通电 **24 小时**长满；每天喂 1 次约 **17 小时**就能长满；喂得断断续续会慢一些
- **饿了**：24 小时没喂 → 沉到水底；48 小时没喂 → 趴在沙子上、眼睛变 ✕；再久也只是"奄奄一息"，**不会死**
- **救回来**：哪怕已经趴底，只要食物沉到身边，它也会慢慢挪过去吃，然后花十几秒慢慢恢复
- **吃**：食物从上方慢慢落下，不是一拥而上——饿的积极、刚吃过的懒得动；趴底的会等食物落到沙面再爬过去
- **植物**：开局就有几根细长的海带/水草（最长接近屏幕中间），后面陆续冒新芽、越长越密
- **关机**：只累计"通电时间"；手机打开控制台时会用手机时间补算关机时长

## 项目结构

```
.
├── firmware/
│   ├── CyberTank.ino          # 主固件（生态模拟 + 渲染 + 热点控制台）
│   ├── sprites.h              # 8 种像素精灵 + 物种参数（自动生成）
│   └── prebuilt/
│       └── cybertank-merged.bin  # 预编译整包固件（0x0 烧录）
├── assets/                    # 产品图与效果图
├── docs/DESIGN.md             # 架构/实现说明
├── tools/flash.sh             # 一键烧录脚本
├── LICENSE
└── README.md
```

## 想改点什么？

| 想改什么 | 改哪里 |
|---|---|
| 成长速度 | `FULL_GROW_HOURS`（默认 24 小时） |
| 初始/最大体型 | `sprites.h` 里 `SPECIES[]` 的 `kmin` / `kmax` |
| 物种、颜色、参数 | `sprites.h` 的 `SPECIES[]` 与像素数组 |
| 饥饿节奏 | `careKeyOf()` 的 8 / 24 / 48 小时阈值 |
| 游动速度 | `CHASE_SPEED[]` 与各 creature 的 `speed` |
| 引脚/屏幕 | `CyberTank.ino` 顶部 `PIN_*` 常量 |
| 热点名称 | `AP_SSID` |

精灵格式：每个精灵是 `uint8_t` 数组 `{宽, 高, 角色...}`，角色 0=透明、1=描边、2=暗部、3=主色、4=亮部、5=鳍、6=眼白、7=瞳孔，绘制时按物种调色板映射成 RGB565。

## 常见问题

**Q：屏幕黑屏/花屏？**
确认接线和引脚表一致，ST7789 需要 `SPI_MODE3` + `invertDisplay(true)` + 40MHz；不同批次屏幕可能需要在初始化时改 invert。

**Q：手机连了 CyberTank 但打不开 192.168.4.1？**
等 2~3 秒再试；确认手机没有自动切回移动数据（iOS 选"保持连接"）。热点是开放的，没有密码。

**Q：为什么没有配网/联网校时？**
这版刻意做成"插电即用"：不连任何 WiFi，时间只算通电时长；需要补算关机时间时，打开一次手机控制台即可。

**Q：鱼真的不会死吗？**
不会。最差状态是趴底 + ✕ 眼 + 生命值 8%，喂食后可以恢复。

## 购买硬件

本项目基于**闪猫1号 DIY 套件**实现，套件包含 ESP32-S3 摄像头版开发板、240×240 方屏、亚克力外壳与结构件。

- 🛒 **闪猫1号 DIY 套件（淘宝）**：https://e.tb.cn/h.j3NzfVzkfnpr2ly?tk=bgcvTDHPUY7
- 🏪 闪猫科技淘宝店：https://shop343202573.taobao.com
- 🌐 官网：https://shanmaotech.cn

> 用其他 ESP32-S3 + ST7789 方屏也能跑，改一下引脚即可。

## License

本项目遵循 **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享），与闪猫1号的开源协议保持一致。详见 [LICENSE](LICENSE)。

---

## English

CyberTank is an open-source pixel aquarium firmware for the **ShanMao-1 (闪猫1号) DIY kit** (ESP32-S3 N16R8 + 240×240 ST7789 SPI display). It simulates a tiny ecosystem: 8 species of pixel creatures that grow over 24 powered hours, four kinds of plants, hunger states (they never die — worst case is lying on the sand with ✕ eyes), feeding via the BOOT button, and a phone console served from the device's own open hotspot `CyberTank` at `http://192.168.4.1`.

Prebuilt firmware: `firmware/prebuilt/cybertank-merged.bin` (flash at `0x0`).
