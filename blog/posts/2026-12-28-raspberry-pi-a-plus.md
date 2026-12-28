
# 用一台 2014 年的树莓派 A+，搭起我的私人服务器

> 我用一块巴掌大的板子，从「只能跑 Alpine」一路折腾到「Wi-Fi 打印机服务器」。
> 硬件很烂，但每一步都看得见。

---

## 📌 先看配置

| 项目 | 参数 |
|---|---|
| 型号 | Raspberry Pi Model A+ Rev 1.1 |
| CPU | BCM2835，armv6l，**单核** 700MHz（我超到 800MHz） |
| 内存 | 512MB |
| 系统 | Alpine Linux 3.12.12，内核 5.4.99-0-rpi |
| 主机名/IP | zizong-pi / `192.168.2.45`（静态） |
| 网络 | USB 无线网卡 AR9271（ath9k_htc） |
| 存储 | SD 卡（没有 RTC，时间是网络同步的） |
| USB 口 | **只有一个**，接了个 Hub 全插满了 |

**机身温度：17°C。包数量：376。**

这台板子的难点在于**太老**，而不是性能差：armv6l 架构让 Debian/Ubuntu 的官方镜像直接不认它，只有 Alpine 还愿意支持它。整台机器上唯一的一个 USB 口，得同时接无线网卡、打印机、按键，还得给 OLED 供电。

---

## 🖥️ 第一战：让 OLED 屏幕有 8 个页面

屏是 **SSD1306**，I2C 地址 `0x3c`，接在树莓派的 GPIO 上，用 Python 驱动。

我给它写了 8 个页面，翻页用红外遥控器：

| 页面 | 内容 |
|---|---|
| 0 | 状态信息 |
| 1 | 天气（温度、湿度、天气码） |
| 2 | 动画 |
| 3 | 小恐龙跑酷（有最高分记录） |
| 4 | 温度折线图 |
| 5 | 钢琴 |
| 6 | 计算器 |
| 7 | 菜单（开机默认页） |

数据方面很简单：天气脚本定时把数据写进 `/root/weather.db`，表结构 `wx(ts, temp, hum, code)`，页面直接读。

程序由 `/etc/local.d/oled.start` 在开机时运行 `nohup python3 /root/oled_ui.py &` 启动，日志留在 `/tmp/oled_ui.log`。

### 红外遥控器：我亲手抄了一份码表

遥控器走 NEC 协议，接 GPIO22。我逐个对着按键把码记下来：

```
↑ 5F    ↓ 9F    ← 1F    → EF
OK DF   静音 7F   退出 3F   关机 FF
1 77  2 B7  3 37  4 D7  5 57  6 97  7 17  8 E7  9 67  0 F7
+ DB  - 5B  × 9B  ÷ 1B   小数点 27   退位 A7
```

两个物理按键（GPIO17 下一页、GPIO27 上一页），另外用 `dtoverlay` 把 GPIO3 做成了关机键。

### 蜂鸣器：PWM 的三个写入约束

蜂鸣器挂在 GPIO18 的 `pwmchip0/pwm0` 上。看起来很简单，其实有约束：

1. 写 `enable` 之前，`period` 不能是 0；
2. 写 `period` 之前，`duty` 必须 ≤ `period`；
3. 所以初始化顺序必须固定。

```python
# 正确的初始化顺序
open(f"{pwm}/enable", "w").write("0")
open(f"{pwm}/duty_cycle", "w").write("0")
open(f"{pwm}/period", "w").write("1000000")
open(f"{pwm}/duty_cycle", "w").write("0")
open(f"{pwm}/enable", "w").write("1")
```

因为晚上不能吵人，我给遥控器的「静音键」做成了总开关（写一个 `.oled_mute` 标记文件），所有发声的地方都先检查它。

---

## ⚡ 第二战：它到底会不会烧

我一开始最担心的问题是：这么折腾，它会不会烧了？

**结论：不会。** CPU 温度常年 17°C，离 80°C 的降频线差着六十度，而且 `config.txt` 里也没写 `over_voltage`。`vcgencmd get_throttled` 读不到欠压记录，因为 A+ **根本没有电压传感器**，hwmon 里只有一个 `cpu_thermal`。

那真正的风险在哪儿？**供电链。**

我的供电是自制木板 + 铁丝 + 一个来路不明的充电头，而且 USB Hub 是总线供电的。之前我把手机插到 Hub 上充电，结果树莓派**反复欠压重启**，最狠的一天重启了三次。把手机拔掉，立刻稳定。

排查手段：
- 万用表量 TP1/TP2 电压，要求 ≥ 4.75V；
- 别用肖特基二极管串联「防反接」——它的正向压降有 0.15~0.45V，树莓派直接进欠压区；
- 铁丝换成杜邦线或铜线，换 5V 2A 以上电源。

这一战我学到的是：**树莓派不太怕热，怕的是电压不够。**

---

## 🌐 第三战：从 SSH 到 Tailscale

我都懒得一直盯着那块 0.96 寸的屏幕，所以全程远程：

- **SSH**：从手机的 Termux 直接连进去改代码；
- **vsftpd**：FTP 当文件传输，21 端口，chroot 到 `/root`，被动端口 40000-40100；
- **X11 + openbox + x11vnc**：想看图形界面时 `startx` 一下，手机 VNC 也能看；
- **Dillo 3.0.5**：装上之后打开网页，我一度以为自己穿越回了 2001 年。它没有 JS、没有 HTTPS，但那种复古感很对；
- **Tailscale**：装的是官方 1.106.6 的 arm 静态包（GOARM=5，所以 armv6 也能跑），登录后节点固定 IP 是 `100.85.187.86`，现在不在同一个局域网也能连进来。

顺手还写了个小脚本，把图片转成 ASCII 艺术：

```sh
python3 /root/ascii_art.py 图片.jpg 100 --dither
```

原理就是：灰度 → 按字符网格缩放（宽高比 0.5）→ 亮度映射到 `" .:-=+*#%@"` 这个 ramp → 可选 Floyd–Steinberg 抖动和边缘检测。终端里的壁纸就该这样。

---

## 🖨️ 第四战：让 HP DeskJet 1200 动起来

这是最难的一战，也是最有成就感的一战。

### 面对的现实

```
03f0:3754  HP DeskJet 1200 series
接口: 07/01/02 + ff/04/01 ×2   ← 没有 IPP-over-USB
设备 ID: CMD:PCL3GUI,PJL,Automatic,DW-PCL,DESKJET,DYN
```

第一次尝试 **driverless（IPP Everywhere）**：直接失败。因为这机器**不支持 IPP-over-USB**，设备 ID 里没有 IPP/URF，`lpinfo -m` 只有一堆通用 PPD。

第二个退路是 **hplip**，问题来了：**Alpine 仓库里没有 hplip**，官方（HP）也不提供。

### 那就自己编

```sh
./configure --prefix=/usr --sysconfdir=/etc \
  --with-cupsbackenddir=/usr/lib/cups/backend \
  --with-cupsfilterdir=/usr/lib/cups/filter \
  --enable-hpcups-only-build --disable-network-build \
  --disable-scan-build --disable-gui-build --disable-fax-build \
  --disable-dbus-build --disable-doc-build --disable-qt5
```

编译时遇到的坑：

- Makefile 里链接了 `-lImageProcessor`，而这个库我不需要 → 删掉后，在 `HPCupsFilter.cpp` 首行加上 `#define DISABLE_IMAGEPROCESSOR 1`（源码里有 `#ifndef` 保护，正好可以用）；
- 编好之后，我用一个脚本监视编译过程，成功就蜂鸣三声、失败就响一声，这样我不用一直盯着终端。

### CUPS 这关

```sh
lpadmin -p Deskjet1200 -E \
  -v "usb://HP/DeskJet%201200%20series?serial=CN276422RW" \
  -m "drv:///hpcups.drv/hp-deskjet_1200_series.ppd"
```

还有几道坎要过：

- **usblp 内核模块抢占了设备** → `blacklist usblp`；
- 后端以 `lp` 用户运行时没有权限 → `/dev/mdev.conf` 里把 USB 设备设成 `root:lp 0660`，再用一个 `/etc/local.d` 脚本把目录权限修成 755；
- **网络共享**：`Port 631` + `<Location />` 里加 `Allow @LOCAL`，再加上 `avahi` 广播，`avahi-browse` 就能看到 `Deskjet1200 @ zizong-pi` 在广播 `_ipp._tcp`；
- **默认省墨**：`lpadmin -p Deskjet1200 -o OutputMode=FastDraft -o ColorModel=KGray`。之前用 600dpi 彩色打测试页要 73 秒，改完之后一份 1.18MB 的文档只要 10 秒。

### 最后的小反派：Mopria 用不了

手机里的 Mopria 插件怎么都过不了 Validate-Job。抓包加翻源码之后发现：**CUPS 2.3.3 有个已知 bug**——它声称支持 `ipps://`，却又返回 `uri-security-supported = none`。RFC 8011 要求 ipps 必须配 tls，Mopria 一看不对，就发了个空 `printer-uri` 的 Validate-Job，于是服务端返回 `client-error-not-found`。

试过 `DefaultEncryption Never` → 没用；`CreateSelfSignedCert Never` → 2.3.3 不支持这指令，cupsd 直接起不来；删证书 → CUPS 又自己生成一张，继续广播 `_ipps`。都绕不过去。

要修就得重编 CUPS 打补丁，但那太久了。所以我换了个 App：**NokoPrint**。

### 结果

```
15:28:42  Print-Job   1,177,866 字节
15:28:52  Job complete
```

**10 秒，一页。**

印出来的第一张纸，是我拍的自己的 neofetch 截图。因为是 KGray + FastDraft，出来的是带点阵感的 8 级灰阶黑白照片，看着像 90 年代的东西，我觉得挺搭。

---

## 🧩 踩坑速查（给未来的自己）

| 坑 | 解法 |
|---|---|
| pkill 把自己杀掉（rc=255） | `pkill -f "[o]led_ui"` 这种方括号写法 |
| `*.bak*` 无匹配报错 | zsh 里没有匹配时，加 `setopt nullglob` 或用 `find` |
| 通配符加了引号失效 | `rm -f /etc/cups/ssl/*.crt` 不要引号 |
| busybox pgrep 找不了脚本名 | 用 `ps \| grep "[o]led_ui"` |
| HPLIP 链接 `-lImageProcessor` 失败 | 去掉链接项 + 加 `DISABLE_IMAGEPROCESSOR` 宏 |
| CUPS 任务卡 “Waiting for printer” | 查 usblp 占用 + lp 用户权限 |
| MCP 命令超时 | `setsid nohup ... &` 后台跑再轮询 |
| 手机插在 Pi 上充电 | **别这么干**，会欠压重启 |

---

## 📅 接下来

- 重编 CUPS 2.3.3，打上 `uri-security-supported` 的补丁，让 Mopria 也活过来；
- Dillo 3.3.0 还在那儿等着编（2026-04 的新版，终于带 TLS 了）；
- 试试 libcaca，在终端里用 ASCII 播放视频；
- 把供电换成正经的 5V 2A 电源，木板和铁丝就退休吧。

---

## 🎯 写在最后

有人觉得这么老的板子什么都干不了。

但它现在能看天气、能弹琴、能跑小恐龙、能远程登录，还能让我在手机上点一下，就把一张照片打印出来。

折腾它是因为**每一步都看得见**：`/sys` 里的温度、`/dev/bus/usb` 里的设备、`/var/log/cups` 里的每一条请求，全都是我能理解、能改的东西。

---

*写于 2026-12-28 · 主机名 zizong-pi · 温度 17°C*

---