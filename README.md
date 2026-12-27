# 分支更新
增加了宏控制器，在控制器内你可以用搭积木的方式轻松自定义宏，免去没有手柄直接操作的烦恼
摇杆积木有八向操作方式和数据输入两种方式，复杂地形建议连接手柄录制宏
增加了白天黑夜两种模式

该项目严禁在街霸6(street fighter6)，任天堂明星大乱斗特别版（Super Smash bros Ultimate/Special）等格斗竞技游戏使用，其所造成的账号封禁等损失本项目概不负责

## AI 辅助部署

本项目部署涉及 WSL2 内核编译、蓝牙固件、Python 3.14 patch 等复杂步骤,建议用 AI 助手辅助(如 Claude Code;opencode 有免费 deepseek 可用)。

### 提示词

在项目目录 `D:\项目\Switch\` 启动 AI 助手,粘贴以下提示词:

```
我要部署一个「用 PC 模拟 Nintendo Switch 手柄 + 宏录制 Web UI」项目。项目在当前目录,包含全部源码和编译好的内核。请先读 README.md 了解完整方案,然后:
0. 先识别硬件:查蓝牙适配器(设备管理器「蓝牙」或 usbipd list)确认芯片型号和是否走 USB 总线;查是否有 Xbox 无线手柄。根据蓝牙芯片选内核(复制对应预编译内核为 `kernel/bzImage3`):
   - MediaTek MT7921 -> 复制 `kernel/MT7921 网卡内核` 为 `kernel/bzImage3`
   - MediaTek MT7922/RZ616 -> 复制 `kernel/MT7922 网卡内核` 为 `kernel/bzImage3`
   - Intel AX201 -> 复制 `kernel/Ax201 网卡内核` 为 `kernel/bzImage3`
   - 以上都不匹配 -> 按 build_kernel.sh 自编译(蓝牙固件在 firmware/),产物命名为 `kernel/bzImage3`
   - 蓝牙不走 USB 总线(内置 PCIe/ACPI 等)-> usbipd 直通不可用,需走 USB 总线的蓝牙适配器(MT7921/MT7922/AX201 等 USB 蓝牙均可)
1. 检查/安装 WSL2 + Ubuntu(未装则 wsl --install -d Ubuntu,并开启 systemd)
2. 配置内核:把第 0 步生成/选定的 `kernel/bzImage3` 放 C:\Users\<用户名>\wslkernel\,按 README 配 .wslconfig(kernel + vmIdleTimeout=-1),wsl --shutdown 重启
3. 装 usbipd-win(项目里 msi 或 winget install usbipd.win),直通蓝牙适配器(usbipd list 查 busid,bind --force + attach --wsl)
4. WSL 里装 joycontrol + pluginloader(项目 joycontrol/ 和 joycontrol-pluginloader/ 已 patch Python 3.14,直接 pip3 install 这两个目录)+ aiohttp(Web UI 依赖,joycontrol 不含)+ bluez(禁 input 插件)
5. 配对 Switch:跑 joycontrol-pluginloader/plugins/tests/PairingController.py,Switch 进「更改握法/顺序」菜单,记下 MAC
6. 启动 Web UI:`sudo python3 /mnt/d/项目/Switch/web_ui.py`(Web UI 与连接解耦,自动重连)。Switch MAC 存到 `switch_config.json`(首次启动自动创建、git 已忽略):页面点「连接Switch」自动搜索/连接,或手动编辑该文件
7. (可选,Pro2 模式)WSL 装 `golang libusb-1.0-0-dev python3-dev` + `pip3 install evdev`,`modprobe uinput`;`cd procon2-driver && go build -o procon2-driver ./src`;USB 线连 Switch 2 Pro 手柄,usbipd 直通;`sudo ./procon2-driver --daemon &` 注入 evdev
8. 浏览器访问 http://<WSL IP>:8080 测试(虚拟/键盘/手柄/Pro2 模式 + 绑定/换绑/鼠标摇杆 + 录制/回放/宏列表)

硬件:USB 蓝牙适配器(推荐 MediaTek/Realtek;内置非 USB 蓝牙无法 usbipd 直通)。Xbox 手柄可选。Switch 2 Pro 手柄(Pro2 模式,USB 线)可选。
遇到问题排查:蓝牙 detach、Switch 断开(Connection reset)、固件加载 -2(CONFIG_EXTRA_FIRMWARE built-in)、Switch 12.0+ 连不上(蓝牙设备类 0x002508,/etc/bluetooth/main.conf 兜底)、Python 3.14 get_event_loop(patch utils.py/loader.py)、端口 8080 占用(pkill web_ui.py)、Pro2 无输入(procon2 是否在跑、uinput 是否加载、手柄是否 usbipd 直通)。
```

AI 助手能读项目文件 + 记忆,按步骤部署 + 排查问题。

### 扩展功能(本项目暂不支持,AI 可协助开发)

本项目当前支持:**Xbox/XInput 手柄、原装 NS Pro 手柄、Switch 2 Pro 手柄、键盘、虚拟手柄(Web UI)**。原装 NS Pro 与 Switch 2 Pro 可通过浏览器 Gamepad API 识别；Switch 2 Pro 同时支持 Pro2 模式(USB 直通 WSL)。以下**暂不支持**,但可通过 AI 协助扩展:

- **Joy-Con 与旧款 NS 手柄的 WSL 直通**:Joy-Con 单只/成对；旧款 Pro Controller 在 WSL 中需额外 HID 驱动(本项目的原装 NS Pro 支持走浏览器 Gamepad API,不走 WSL HID)
- **移植安卓**:把 Web UI / joycontrol 移植到 Android(需 Termux + 蓝牙 HID + aiohttp,架构改动大)
- **其他手柄**:PS5/PS4、第三方手柄(Gamepad API 可识别,可在「手柄映射」手动绑定;录制输入源选「任意手柄（自动）」)

如需扩展,告诉 AI 具体需求,它能基于现有架构(`web_ui.py` + WebSocket + joycontrol)开发。

## 支持的硬件

| 硬件 | 说明 |
|---|---|
| **PC 蓝牙适配器** | 蓝牙需走 USB 总线(usbipd 可直通)。测试用 MediaTek RZ616 / MT7922(VID 0e8d:0616);Intel AX201 蓝牙亦走 USB 总线可用(项目附预编译内核)。非 USB 总线(内置 PCIe/ACPI)蓝牙无法 usbipd 直通。 |
| **Nintendo Switch** | 任意 Switch 主机(未破解),蓝牙可达(约 10 米) |
| **Switch 2 Pro 手柄**(可选) | USB 线连 PC,用于 Pro2 模式(输入转发到 Switch) |
| **Xbox 手柄**(可选) | Xbox 无线手柄 + Xbox 无线适配器(USB dongle),用于手柄模式实时控制/录制 |
| **键盘**(可选) | 任意键盘,用于键盘模式 |
| **WSL2** | Windows 11 + WSL2 + 自编内核(见下) |

### 蓝牙适配器兼容性

本项目要求蓝牙**必须走 USB 总线**(usbipd 直通到 WSL)。**可验证的**分类:

| 状态 | 芯片/类型 | 依据 |
|---|---|---|
| ✅ **推荐** | MediaTek MT7921 | 预编译内核 `MT7921 网卡内核` 已内置固件 |
| ✅ **推荐** | MediaTek MT7922 / RZ616 | 本项目实测(RZ616 / MT7922,VID 0e8d:0616),预编译内核 `MT7922 网卡内核` 已内置固件 |
| ✅ **可用** | Intel AX201 | AX201 蓝牙走 USB 总线(usbipd 可直通),预编译内核 `Ax201 网卡内核` 已内置固件 |
| ✅ **推荐** | Realtek USB 蓝牙 | build_kernel.sh 已 enable `BT_HCIBTUSB_REALTEK`,固件在 firmware/ |
| ❌ **不兼容** | 非 USB 总线蓝牙(内置 PCIe/ACPI 蓝牙) | 不走 USB 总线,usbipd 直通不可用(架构硬性限制,与品牌无关) |

> **注**:joycontrol 官方 issue 里没有具体芯片型号的兼容性清单(多为 BlueZ 版本、树莓派、VMware 等软件问题)。除上表(本项目实测 + 架构限制)外,社区偶有关于 Killer(Intel AX200 芯片)、Broadcom、廉价 CSR 适配器的断连报告,但**未经验证,不列入清单**。

判断方法(第 0 步硬件识别):
- 设备管理器「蓝牙」看芯片型号
- `usbipd list` 确认蓝牙是否走 USB 总线(能列出就是 USB)
- 非 USB 总线蓝牙(内置 PCIe/ACPI)-> 换走 USB 总线的蓝牙适配器(MediaTek MT7922 / Intel AX201 / Realtek USB)

## 原理

```
Xbox/XInput、原装 NS Pro、Switch 2 Pro(浏览器识别)/键盘 ──> 浏览器 Web UI ──WebSocket──> WSL2(joycontrol)──蓝牙──> Switch
Switch 2 Pro(USB 直通 WSL)──> procon2-driver ──evdev──> Web UI 后端 ─┘
                      ↑ 录制/回放/列表/循环
```

- WSL2 里 joycontrol 模拟 Pro Controller,通过 usbipd 直通的蓝牙连 Switch
- 浏览器 Web UI 提供虚拟手柄 + 键盘/手柄映射（XInput/原装 NS Pro/Switch 2 Pro 经 Gamepad API 识别）+ 宏录制/回放
- Pro2 模式:Switch 2 Pro 手柄经 USB 直通 WSL,procon2-driver 读输入注入 evdev,Web UI 后端转发到 Switch
- 回放在 WSL2 后端执行(Python asyncio,微秒级精度)

## 文件

| 文件 | 说明 |
|---|---|
| `web_ui.py` | Web UI 后端(独立运行,aiohttp WebSocket server,端口 8080;与 Switch 连接解耦;含 `宏/` 宏库 JSON 读写 API) |
| `web/index.html` | Web UI 前端(虚拟/键盘/手柄/Pro2 模式 + 连接/断开 + 录制/回放/列表/循环 + 宏编辑模式) |
| `宏/` | 宏库目录,宏编辑器可读取/保存/删除其中的 JSON 宏文件 |
| `build_kernel.sh` | WSL2 自定义内核编译脚本(蓝牙+USB+vhci+固件+uinput+hidraw built-in) |
| `kernel/MT7921 网卡内核` | 预编译 WSL2 自定义内核(蓝牙+USB+vhci+uinput+hidraw built-in),内置 MediaTek MT7921 蓝牙固件。MT7921 适配器用:复制为 `kernel/bzImage3` 再放到 `C:\Users\<用户>\wslkernel\` |
| `kernel/MT7922 网卡内核` | 预编译 WSL2 自定义内核(蓝牙+USB+vhci+uinput+hidraw built-in),内置 MediaTek MT7922/RZ616 蓝牙固件。MT7922/RZ616 适配器用:复制为 `kernel/bzImage3` 再放到 `C:\Users\<用户>\wslkernel\` |
| `kernel/Ax201 网卡内核` | 预编译 WSL2 自定义内核(蓝牙+USB+vhci+uinput+hidraw built-in),内置 Intel AX201 蓝牙固件。AX201 适配器用:复制为 `kernel/bzImage3` 再放到 `C:\Users\<用户>\wslkernel\` |
| `joycontrol/` | [joycontrol](https://github.com/mart1nro/joycontrol) 源码(已 patch Python 3.14 兼容,utils.py) |
| `joycontrol-pluginloader/` | [joycontrol-pluginloader](https://github.com/Almtr/joycontrol-pluginloader) 源码(已 patch,loader.py) |
| `procon2-driver/` | [procon2-driver](https://github.com/dalmatheo/procon2-driver) 源码(MIT,已 vendor)。读 Switch 2 Pro 手柄 USB 输入并注入为 evdev 虚拟手柄,供 Pro2 模式转发 |
| `.wslconfig` | WSL 配置(kernel + vmIdleTimeout),复制到 `C:\Users\<用户>\` 使用 |
| `usbipd-win_5.3.0_x64.msi` | usbipd 安装包 |
| `firmware/` | MediaTek 蓝牙固件(`BT_RAM_CODE_MT7922_1_1_hdr.bin` 已 built-in 内核,此备份用于重编译) |
| `杏仁巢穴宏.json` | 预制宏(用户录制),Web UI 点"读宏"加载 |
| `纠错宏.json` | 预制宏(用户录制),Web UI 点"读宏"加载 |
| `switch_config.json` | Switch MAC 等隐私配置(**git 已忽略,不上传**),首次启动自动创建 |

## 一次性安装(已完成则跳过)

### 1. WSL2 + Ubuntu
```powershell
wsl --install -d Ubuntu
```

### 2. 配置 WSL 内核
WSL2 默认内核无蓝牙驱动,需自编。项目已附带预编译内核:`kernel/MT7921 网卡内核`、`kernel/MT7922 网卡内核`(MediaTek)、`kernel/Ax201 网卡内核`(Intel AX201)。**把匹配你蓝牙芯片的那个复制为 `kernel/bzImage3`**(再放到 `C:\Users\<用户>\wslkernel\`,见下),即可直接用,无需编译。其他蓝牙芯片才需按 `build_kernel.sh` 自编:
- 开启 `CONFIG_BT`/`BT_HCIBTUSB`/`BT_HCIBTUSB_MTK`(蓝牙,MediaTek)
- 开启 `CONFIG_USB`/`USB_SUPPORT`(USB)
- 开启 `CONFIG_INPUT_UINPUT`/`CONFIG_HIDRAW`(Pro2 模式需要,uinput 默认为模块需 `modprobe uinput`)
- `CONFIG_EXTRA_FIRMWARE` 把蓝牙固件 built-in(绕过固件加载器问题)
- 编译后把 `bzImage` 命名为 `kernel/bzImage3`,放到 `C:\Users\<用户>\wslkernel\`,在 `C:\Users\<用户>\.wslconfig` 设:
  ```
  [wsl2]
  kernel=C:\\Users\\<用户>\\wslkernel\\bzImage3
  vmIdleTimeout=-1
  ```
  (`vmIdleTimeout=-1` 让 WSL 永不空闲停止)

### 3. usbipd(直通蓝牙到 WSL)
下载:https://github.com/dorssel/usbipd-win/releases
```powershell
usbipd bind --busid <蓝牙busid> --force
usbipd attach --wsl --busid <蓝牙busid>
```

### 4. joycontrol + pluginloader(WSL 内)
项目已 vendor patched 副本,直接装这两个目录(不要重新 git clone,否则会覆盖成未 patch 版,Python 3.14 报错):
```bash
sudo apt install python3-dbus libhidapi-hidraw0 python3-pip
sudo pip3 install --break-system-packages joycontrol/ joycontrol-pluginloader/ aiohttp
```
`aiohttp` 是 Web UI 后端依赖(joycontrol 不含,需单独装)。**Python 3.14 兼容**:joycontrol 0.15 用 `asyncio.get_event_loop()`(3.14 移除),需 patch `utils.py` 和 `loader.py`(用 `new_event_loop + set_event_loop`)。本项目的 `joycontrol/`、`joycontrol-pluginloader/` 已 patch,可直接 `pip3 install`。

### 5. bluez(禁 input 插件)
```bash
sudo apt install bluez
sudo systemctl edit bluetooth
# 加: ExecStart= /usr/libexec/bluetooth/bluetoothd --noplugin=input
sudo systemctl restart bluetooth
```

### 6. 蓝牙固件(若需要)
MediaTek 蓝牙需固件 `BT_RAM_CODE_MT7922_1_1_hdr.bin`。装 `linux-firmware`,若 `.zst` 压缩且内核不支持 zstd,`zstd -d` 解压。或用 `CONFIG_EXTRA_FIRMWARE` built-in(推荐)。

### 7. Pro2 模式(Switch 2 Pro 手柄转发,可选)
让 Switch 2 Pro 手柄(USB 线连 PC)的输入经 WSL 转发到 Switch。**仅用 Pro2 模式才需要装**,不用可跳过。

1. WSL 内装依赖(编译 procon2-driver 需要 Go + libusb,运行需要 evdev + uinput):
   ```bash
   sudo apt install -y golang libusb-1.0-0-dev python3-dev
   sudo pip3 install evdev
   ```
2. 编译 procon2-driver(项目已 vendor 源码):
   ```bash
   cd /mnt/d/项目/Switch/procon2-driver
   go build -o procon2-driver ./src
   ```
3. 加载 uinput 模块(内核需 `CONFIG_INPUT_UINPUT`,默认为模块 `=m`):
   ```bash
   sudo modprobe uinput
   ls /dev/uinput   # 应存在
   ```
4. USB 线把 Switch 2 Pro 手柄连 PC,usbipd 直通到 WSL:
   ```powershell
   usbipd list                    # 找手柄 busid(VID:PID 057e:2069)
   usbipd bind --busid <busid>
   usbipd attach --wsl --busid <busid>
   ```
5. 后台运行 procon2-driver(读手柄并注入 evdev):
   ```bash
   cd /mnt/d/项目/Switch/procon2-driver
   sudo ./procon2-driver --daemon &
   ```
   看到 `🎮 Player 1` 即成功;`/dev/input/event*` 会出现 "Nintendo Pro Controller 2 (Player 1)" 设备。Web UI 的 NS 手柄读取器会自动按名查找该设备。

## 日常使用

### 启动
1. 确保 Switch 开机、蓝牙可达
2. usbipd 直通蓝牙(若 detach):
   ```powershell
   usbipd attach --wsl --busid <蓝牙busid>
   ```
3. 启动 Web UI(WSL,独立模式,Web UI 与 Switch 连接解耦):
   ```bash
   sudo python3 /mnt/d/项目/Switch/web_ui.py
   ```
   - **Switch MAC 配置**(隐私信息,不进 GitHub):存在项目根目录 `switch_config.json`(已被 .gitignore 忽略,部署时首次启动自动创建)。两种方式填写:
     1. 页面点「**连接Switch**」自动搜索并连接,找到后自动保存到该文件(已配对/已配置时直接连接,不用搜索)
     2. 或手动编辑该文件:
        ```json
        { "switch_mac": "AA:BB:CC:DD:EE:FF" }
        ```
   - 也可临时用环境变量覆盖:`sudo SWITCH_MAC=<MAC> python3 /mnt/d/项目/Switch/web_ui.py`(`sudo` 会丢弃环境变量,必须写在 `sudo` 之后)
   - Web UI 立即启动,与 Switch 连接互相独立:连不上/断连时页面照常可用,后台自动重试(每 2-15 秒)
   - 蓝牙连接卡住时先重置:WSL 里 `hciconfig hci0 reset`(之后 web_ui 会自动重连,不用重启)

### Web UI 功能
- **连接/断开**:「连接Switch」连接(已配置 MAC 直接连;未配置时自动蓝牙搜索,Switch 需进「更改握法/顺序」菜单被发现);「断开」关闭蓝牙连接并停止自动重连,状态栏实时显示连接状态
- **虚拟手柄模式**:鼠标点页面按键(ABXY/LR/ZLZR/十字键/摇杆)-> Switch
- **键盘模式**:键盘按键按映射表 -> Switch(默认 A/S/Z/X/I/J/K/L/U/O/Q/E 等)。WASD 控制左摇杆、IJKL 控制右摇杆(可换绑)
- **手柄模式（Gamepad API）**:支持 XInput/Xbox、原装 NS Pro、Switch 2 Pro（被浏览器识别时）及第三方标准手柄,按物理位置默认映射(ABXY/LB/RB/LT/RT/Back/Start/摇杆/十字键/Home/截图),也可手动改「手柄映射」
- **Pro2 模式**:Switch 2 Pro 手柄(USB 线直通 WSL)输入直接转发到 Switch,无需映射绑定(仅此模式生效)
- **鼠标**:键盘模式下点"鼠标锁定",鼠标移动控制摇杆(默认右摇杆,可换绑),灵敏度可调
- **绑定**:键盘/手柄模式下点 Switch 按键(高亮),再按键盘键/手柄按钮即可绑定,按钮上显示绑定键
- **摇杆换绑**:点摇杆下方"换绑" -> 键盘模式选 keyboard/mouse;手柄模式转一圈自动检测
- **宏列表**:主界面的宏控制统一在右侧「宏列表」面板：顶部显示当前宏的文件名（未命名时显示「未命名」）与事件数，以及 存为文件/读入文件/清空当前，下面统一设置 循环/宏间隔/循环间隔，再往下是宏列表与 回放当前/加入列表/回放列表/清空列表；列表项显示为「宏N: 文件名 · 事件数 · 时长」，加入列表时记录当前宏文件名
- **映射设置**:顶部页签在「主界面 / 映射设置 / 宏编辑器」间切换;「映射设置」独立页集中管理键盘映射与手柄映射(增删/改键、手柄检测),下方 JSON 高级可批量编辑键盘 code / 手柄按钮索引,点「从JSON同步」应用
- **录制**:点"录制"开始,操作(虚拟/键盘/手柄),"停止"结束
- **回放**:宏列表内点「▶ 回放当前」回放当前宏；点「▶ 回放列表」按顺序回放宏列表
- **循环**:宏列表内 `循环` 输入框(1=一次,3=三次,0=无限)，当前宏与列表共用
- **间隔**:`循环间隔`=单宏回放与列表回放每轮之间的间隔(顶栏旧的「间隔」已合并到此)，`宏间隔`=同一轮列表内宏与宏之间的间隔
- **停止**:中断回放/录制(列表宏的长间隔也能即时中断)
- **存宏/读宏/清空**:集成在宏列表的当前宏行（存为文件/读入文件/清空当前，仅作用于当前宏）；读入文件或存为文件后文件名会显示为当前宏名称，清空当前恢复「未命名」；「清空列表」只清空宏列表，不丢当前宏
- **宏编辑模式(搭积木)**:顶部页签在「主界面 / 映射设置 / 宏编辑器」间切换,也可点宏列表/额外列表每项的「编辑」直接打开对应列表项的编辑器;编辑器是独立整页视图,切换到主界面或映射设置不会丢失未应用的编辑,「关闭」才会结束编辑
  - 编辑器内录制:编辑器顶部录制条点「开始录制」,可选「覆盖当前积木」或「追加到末尾」(追加间隔默认 300ms);录制条新增「输入源」选择,可在编辑器内直接切换虚拟手柄面板、键盘、XInput 手柄（Xbox）、原装 NS Pro 手柄、Switch 2 Pro（Pro2）或任意手柄（自动），旁边实时显示设备检测状态;XInput/原装 NS Pro/NS Pro2 的按键按「手柄映射」发送（默认按物理位置，兼容标准 Gamepad 映射），其中 Switch 2 Pro 同时支持浏览器 Gamepad API 与 Pro2 后端（USB 直通 WSL）；事件实时写入积木;「停止录制」或 Esc 结束,再点「应用」/Ctrl+S 写回。未检测到所选浏览器手柄时会提示先连接并按任意键唤醒;录制中禁用输入源切换
  - 积木盒:按键积木(按键名+按下/松开)、八向摇杆积木(选左/右后点击 ↖↑↗←·→↙↓↘ 直接添加,正向 ±1、对角 ±0.7071、回中(·) 0,0,无需手填 h/v)与精细摇杆积木(左/右+可自由拖拽的罗盘圆盘小球，实时显示推杆角度 0°~360°、力度 0%~100% 与笛卡尔坐标 H/V -1~1；拖动手柄 ⠿ 插入序列或点「添加」插入),按键/精细摇杆可拖动到下方序列或点「添加」插入;新积木默认间隔 100ms 可改
  - 每块积木显示序号/事件内容/绝对时间 @/与上一块的间隔 Δ;改 Δ 会保持后续相对间隔并整体平移本块及后续块;拖动 ⠿ 或点 ↑/↓ 调整顺序(保留原时间槽位);克隆(+100ms)/删除
  - 筛选(全部/按键/摇杆/按下/松开)、多选/全选、批量平移/缩放时间、复制/粘贴到末尾、删除所选
  - 时间校对(实时):提示相邻时间相同、同侧摇杆间隔 <10ms(回放会跳过该块)、按键未松开;支持「校对间隔」「取整 0.1ms」「修复摇杆 <10ms」「补齐按键松开」「定位」
  - 撤销/重做(最多 100 步)、预览(从头/从选中事件开始,需 Switch 已连接)
  - 时间轴:编辑器中部以时间刻度显示按键按下/松开条与左右摇杆事件点,按键条/标记上方显示紧凑按键名(随缩放和两行避让重绘),悬停按键条或键名会提示按键、起止时间与持续时长,长条中部也可点击命中;点击/拖动移动播放头,靠近标记或键名点击可选中并滚动到对应积木;支持缩小/放大/适应宽度与横向滚动(长宏自动出现滚动条);窗口缩放与主题切换时自动重绘,录制中锁定;时间轴只读展示,不修改宏事件
  - 宏辅助与生成工具(位于宏编辑器左侧独立「宏工具」栏,可折叠,录制中锁定,所有操作支持撤销/重做):连点器(Turbo/Rapid Fire,自定义按键、次数、按住/松开/前导间隔,追加到末尾)、60 FPS 帧对齐(整个宏时间戳取整到最近 1/60s 帧,保留 0.1ms)、速率倍速(全局或当前作用范围按 0.8x/1.2x 等倍率缩放时间)、插入空隙与平移(在指定时刻把该时刻及之后的积木整体后移)、批量按键替换(作用范围内指定按键的按下/松开批量改为另一按键)、摇杆降噪与平滑(幅度≤死区的抖动回中、去除连续重复值、按窗口指数平滑,作用于整段宏)、宏循环生成器(把完整宏复制为 N 轮含原宏,可设轮次间隔);
  - 「应用」写回当前宏/宏列表/额外宏列表;支持导入/导出 JSON
   - 宏库:`宏/` 目录下 JSON 文件列出、读取、保存(重名确认覆盖)、删除;下拉选择宏文件会立即同步右侧名称但不自动读取内容,点「读取」才载入(编辑器有未应用修改时读取会先确认);服务端校验宏名称与事件格式(时间非负、按键名、摇杆范围 -1~1、最多 20 万条事件)
  - 快捷键:Ctrl+Z 撤销、Ctrl+Y 重做、Ctrl+S 应用、Esc 关闭(录制中 Esc 停止录制)、Delete 删除选中(输入框内不触发)
- **日间/夜间配色**:页面右上角和宏编辑器标题栏各有一个主题按钮,一键切换白底日间 / 黑底夜间整体配色(主界面、按键、宏列表与编辑器同步变化);首次访问跟随系统 prefers-color-scheme,手动选择保存在浏览器 localStorage(switch_ui_theme),刷新和重启后保持
- **预制宏**:两个用户录制的宏,Web UI 在宏列表点「读入文件」加载:
  - `杏仁巢穴宏.json`
  - `纠错宏.json`

## 限制

- **60Hz 量化**:蓝牙/Pro Controller 16ms 报告率(Switch 60fps),按键/摇杆时机量化到 16ms,无法消除(Python 端已微秒精度)
- **无陀螺仪**:Xbox 手柄无陀螺仪,Switch 陀螺仪是 joycontrol 默认 IMU(静态),游戏建议关陀螺仪瞄准
- **手柄识别**:XInput/原装 NS Pro/第三方手柄需被浏览器 Gamepad API 识别（连接后先点击页面内部，再按手柄任意键唤醒；Chrome 通常在页面聚焦并收到手柄输入后才触发 gamepadconnected；非标准映射手柄可在「手柄映射」手动绑定）；原装 NS Pro 的 WSL 直通需要额外 HID 驱动，本项目走浏览器路径；Switch 2 Pro 在 WSL 下仍可用原有 Pro2 模式
- **蓝牙稳定性**:Switch 超时/睡眠可能断开;web_ui 后台自动重连,不用手动重启。若蓝牙适配器 detach(usbipd 断开)才需重新 `usbipd attach`

## 踩坑记录

关键:
- WSL2 内核默认无蓝牙 -> 自编
- 固件加载 -2 -> `CONFIG_EXTRA_FIRMWARE` built-in
- Python 3.14 `get_event_loop` -> patch utils.py / loader.py
- pluginloader 类名必须 = 文件名
- 回放时间戳毫秒/1000 转秒
- L2CAP 阻塞 connect 冻结事件循环 -> 线程池 + settimeout
- Switch 断开后持连接槽约 8 秒(重连报 Connection refused)-> 断开/重连已自动重置蓝牙(hci0 reset)释放
- 蓝牙设备类须为 `0x002508`(Switch 12.0+ 要求)-> 项目 joycontrol 已在 SDP 注册后 set_class;若仍连不上,`/etc/bluetooth/main.conf` 设 `Class = 0x002508` 兜底(见下文,[joycontrol#20](https://github.com/mart1nro/joycontrol/issues/20))

### 蓝牙设备类 0x002508(Switch 12.0+ 连不上)
Switch 12.0+ 要求蓝牙设备类为 `0x002508`(Gamepad/joystick),否则连不上或即断。joycontrol 会自动设置,但注册 SDP 记录后可能被重置([joycontrol issue #20](https://github.com/mart1nro/joycontrol/issues/20))。本项目 joycontrol 已按 #20 修法把 `set_class()` 放到 `register_sdp_record()` 之后(`joycontrol/joycontrol/server.py`),一般无需手动处理。个别适配器上仍不生效时,持久化兜底:
```bash
# /etc/bluetooth/main.conf 加一行
Class = 0x002508
```
改完 `sudo systemctl restart bluetooth`。或临时:`sudo hciconfig hci0 class 0x002508`(每次运行 joycontrol 前执行,joycontrol 启动会重置)。

## 更新日志

### 2026-12-28
- **精细摇杆罗盘圆盘**：宏编辑器积木盒的精细摇杆改为可拖拽罗盘圆盘小球，实时显示推杆角度（0°~360°）、力度百分比（0%~100%）与笛卡尔坐标（H/V -1~1）；支持鼠标/触摸拖拽、方向键微调、Home 或「回中」归零，松手保持位置，隐藏字段继续兼容原有添加与拖拽插入逻辑。
- **宏辅助与生成工具**:宏编辑器新增位于左侧独立「宏工具」栏的「宏辅助与生成工具」面板:连点器(批量生成 N 次按住/松开且可设前导间隔)、60 FPS 帧对齐(16.667ms 网格取整)、速率倍速(全局/选中 0.8x 加速或 1.2x 慢放)、插入空隙(指定时刻后续积木整体后移)、批量按键替换、摇杆降噪与平滑(死区回中+去重+窗口平滑)、宏循环生成器(按总轮数与轮次间隔展开到事件);全部操作支持撤销/重做,录制中锁定
- **时间轴按键提示**:按键条/孤立标记上方直接显示紧凑按键名(A/B/X/Y/L/R/ZL/ZR/−/+/HOME/CAPTURE/L3/R3/方向箭头),两行避让并随缩放重绘;悬停按键条、键名或按键事件显示按键与起止/持续时长浮动提示,长条中部可点击命中
- **宏编辑器时间轴**:新增画布时间轴,按时间刻度展示按键按下/松开条与左右摇杆事件点;按键条/标记上方绘制紧凑按键名称,悬停按键条或键名显示按键与起止/持续时长提示,长条中部也可点击命中;点击/拖动移动播放头,选中并滚动到对应积木;支持缩放/适应宽度/横向滚动,深浅主题与窗口缩放自动重绘,录制中锁定;时间轴只读展示,不改变事件数据
- **八向摇杆积木显示修复**:修正方向盘按钮被编辑器全局按钮内边距/字号覆盖导致的错位问题,统一为 24×24 紧凑按钮;中心回正按钮改为「·」
- **当前宏显示文件名**:主界面「宏列表」的当前宏标签改为显示当前宏的文件名（读入/存为文件后更新，未命名或清空后显示「未命名」）；「加入列表」与额外宏列表的列表项显示为「宏N: 文件名 · 事件数 · 时长」，列表项保留加入时的文件名
- **主界面布局精简**:顶部栏只保留模式、录制/停止、连接/断开/重连、鼠标锁定与鼠标灵敏度；移除顶部的回放、循环/间隔、存宏/读宏/清空控件，统一并入右侧「宏列表」面板：当前宏事件数与 存为文件/读入文件/清空当前、循环/宏间隔/循环间隔、▶ 回放当前/加入列表/▶ 回放列表/清空列表；单宏回放与列表回放共用「循环间隔」，旧的顶层「间隔」已合并
- **八向摇杆积木**:宏编辑器积木盒新增「八向摇杆」,选左/右摇杆后点击 3×3 方向盘(↖ ↑ ↗ / ← · → / ↙ ↓ ↘)直接按当前新积木间隔添加摇杆积木;正向 ±1、对角 ±0.7071、回中(·) 0,0,无需再手填 h/v;支持撤销重做,原精细 h/v 摇杆积木保留
- **宏库选择只同步名称、不自动读取**:宏编辑器下拉选择宏文件后右侧名称立即同步为所选宏名,但不会载入或修改编辑器内容/草稿;点击「读取」才载入(有未应用修改时仍先确认)
- **修复主界面录制与宏编辑器数据不同步**:在主界面录制后进入宏编辑器会自动载入刚录制的主界面当前宏(录制中直接点宏编辑器页签会自动停止录制并载入);隐藏编辑器期间主界面当前宏有变化(录制/清空/读入/应用)时,切回编辑器会同步最新内容,若编辑器有未应用修改会先确认是否载入
- **映射设置独立视图**:顶部新增「映射设置」页签,把「键盘映射」「手柄映射」(以及相关 JSON 高级)从主界面移入独立页面,与「主界面 / 宏编辑器」自由切换;映射页打开时不向 Switch 发送键盘/手柄输入
- **宏编辑器录制新增手柄输入源**:录制条支持切换虚拟面板/键盘/XInput（Xbox）/原装 NS Pro/Switch 2 Pro（Pro2）/任意手柄（自动），实时显示设备识别状态；按设备类型匹配 Gamepad（不误用其他手柄），修正手柄状态切换时的无效松开/摇杆归零事件；原装 NS Pro 与 Switch 2 Pro 可通过浏览器 Gamepad API 直接录制，Switch 2 Pro 仍兼容 USB 直通 WSL 的 Pro2 后端
- **宏编辑器独立视图**:顶部新增「主界面 / 宏编辑器」切换页签,宏编辑器从弹窗改为独立整页视图;切换页签保留未应用的编辑状态(标题带 *),「关闭」才结束编辑
- **宏编辑器内录制**:录制条 + 录制中显示的虚拟手柄面板(按键 + 双摇杆),支持覆盖/追加录制、实时写入积木与计时;键盘/手柄/Pro2 输入同样路由进编辑器;录制中锁定编辑并可用 Esc 停止
- **日间/夜间配色**:全站黑白主题切换(页头与编辑器入口),首次跟随系统 prefers-color-scheme,手动选择保存在浏览器 localStorage;修复宏编辑器摇杆积木被全局 `.stick` 样式压窄的问题

### 2026-12-26
- **宏编辑模式改进**:宏库下拉选择文件后右侧名称立即同步并自动读取;事件编辑改为「搭积木」:按键/摇杆积木拖拽插入、每块可改绝对时间与间隔(Δ 保持后续间隔整体平移)、拖拽/上下移重排、克隆/删除;实时时间校对(重复时间/同侧摇杆 <10ms/按键未松开)及一键修复(取整 0.1ms、修复摇杆间隔、补齐松开);回放计时改用单调时钟,避免系统时间调整影响宏间隔
- **新增完整宏编辑模式**:Web UI「编辑宏」全屏编辑器,支持事件表内联编辑/添加/克隆/删除、筛选与多选、批量平移/缩放时间、复制粘贴、撤销重做、时间轴定位、预览(从头或选中事件起,需已连接 Switch)、应用到当前宏/宏列表/额外宏列表、导入导出 JSON
- **新增宏库 API**:`GET /api/macros`(列出 `宏/` 目录)、`GET /api/macro?name=`(读取)、`POST /api/macro`(保存,重名需覆盖)、`DELETE /api/macro?name=`(删除);服务端严格校验名称与事件格式,原子写入
- 宏列表/额外宏列表显示时长并带「编辑」按钮

### 2026-08-14
- **列表回放吞键修复**:状态可视化广播改非阻塞(慢客户端不再拖慢播放导致事件突发吞键);每个宏播完回正(宏间释放,独立宏不残留状态)
- **回放兼容 66Hz**:播放摇杆节流 16ms→10ms,兼容旧 66Hz 宏(15ms 间隔),不再吞掉一半摇杆事件导致左偏;只丢 >100Hz 极密事件
- **播放回正**:宏/列表播放结束、每个循环播完都自动回正(释放全部按键 + 摇杆居中),不残留末轮状态
- **手柄状态可视化(测吞键)**:后端广播实际发送给 Switch 的状态,Web UI 虚拟手柄实时镜像——按键按下高亮、摇杆旋钮跟随;手动点击即时高亮
- **手柄摇杆顺滑 + 回中**:手柄模式 gpLoop 本地即时移动旋钮(不再卡),回中事件强制广播保证旋钮精确回正
- **摇杆中心修正**:旋钮中心坐标 35px→42px(对齐摇杆框真实中心),拖动后能完全回到正中

### 2026-08-13
- **新增 MT7921 预编译内核**:`kernel/MT7921 网卡内核`(MediaTek MT7921 蓝牙固件 built-in),与 MT7922/AX201 一样按芯片复制为 `kernel/bzImage3` 直接使用
- **Xbox Series 手柄适配**:「检测手柄」按钮(仅手柄模式显示);全模式自动识别手柄(`getXboxGamepad` 优先 Xbox/XInput,不再死取第一个);「手柄映射」面板常驻检测显示;默认映射补 Xbox 键(16)→Home、Share 键(17)→截图
- **录制/播放 60Hz 对齐**:摇杆录制与播放都按 16ms 节流,和 Switch 60Hz 采样对齐,快速摇杆动作不再因采样丢位置被吞
- **宏回放连接卡死修复**:`controller_state.connect()` 加 15s 超时(Switch 握手中途断开时不再永久卡死 conn_manager,自动重试)
- **停止复位**:点「停止」释放全部按键 + 摇杆回中,宏停到一半不再卡住按键
- **录制禁回放**:录制中点回放被禁止(前端 toast 提示 + 后端忽略);改用非模态 toast,避免弹窗确定键的点击穿透被录进宏
- **宏重放竞态修复**:代计数器 `_play_gen`,重放/停止时旧任务即退、不误停新任务、停止不丢(上一提交遗漏,补记)

### 2026-08-12
- **文档:蓝牙设备类 0x002508 兜底**:Switch 12.0+ 要求蓝牙类 0x002508,项目 joycontrol 已在 SDP 注册后 set_class;个别适配器不生效时 `/etc/bluetooth/main.conf` 设 `Class = 0x002508` 兜底([joycontrol#20](https://github.com/mart1nro/joycontrol/issues/20))
- **新增 Intel AX201 预编译内核**:`kernel/Ax201 网卡内核`(AX201 蓝牙走 USB 总线,可 usbipd 直通,固件已内置);MT7922 预编译内核重命名为 `kernel/MT7922 网卡内核`。部署按蓝牙芯片复制对应内核为 `kernel/bzImage3`(MT7922/AX201 均有预编译,其他芯片自编译)
- **额外宏列表**:主列表循环 N 次或 T 时间后,在该轮结束插入运行一次额外宏列表(周期重复);前端实时提示未设触发条件
- **宏重放竞态修复**:代计数器 `_play_gen`,重放/停止时旧任务即退、不误停新任务、停止不丢

### 2026-08-11
- **Pro2 模式支持录制宏**:Pro2 输入(后端)广播回前端录制;按钮全录,摇杆只录变化(>0.05 阈值,防高频事件撑爆宏)
- **断开/重连自动释放 Switch 连接槽**:断开、重连、连接按钮遇 Connection refused 时自动重置蓝牙(`hciconfig hci0 reset`)强制释放,不再需要等 8 秒或手动重置
- **procon2-driver 全面修复**(vendored 源码,编译通过):
  - `runReadLoop` 瞬时 USB 错误不再死亡(原:断连循环)
  - goroutine 加 recover,panic 不再杀死整个驱动
  - `SendInitSequence` 失败返回错误(原:吞错误导致"连上即断")
  - uinput 写 EAGAIN 重试 + 全部 ioctl 错误检查
  - `parseReport` 校验 report ID(消除幽灵按键)
  - 移除 SetAutoDetach(会 detach usbhid 导致 hidraw 消失)
  - 扫描 goroutine 停止机制、设备句柄泄漏修复、`os` 包替换废弃 `ioutil`
- **蓝牙断连后自动恢复**:修复 joycontrol `connection_lost` 对 Task 调 `set_exception` 的 RuntimeError(原:断连后卡死不重连)

### 2026-08-10
- **Xbox 手柄后台断连修复**:gpLoop 从 `requestAnimationFrame` 改 `setInterval`(浏览器后台标签页不再暂停手柄轮询)
- **宏间隔/列表间隔吞按键修复**:去掉 busy-wait(阻塞事件循环)、间隔改用真实时间、每个宏/循环开始时释放所有按键
- **Web UI 按键无法按下修复**:按钮 `onmousedown` 的 `\'` 是 JS 语法错误,改普通引号
- README 链接修复(joycontrol `mart1nroo` → `mart1nro`)

### 2026-08-08
- **Web UI 与 Switch 连接解耦**:web 服务器先启动,连接放后台重试,断连/连不上页面照常可用
- **连接/断开/重连按钮**:「连接Switch」(已配置直连,未配置自动蓝牙搜索)、「断开」(清理状态)、「重连」
- **Switch MAC 配置**:`switch_config.json`(git 忽略、部署自动创建),页面设置或环境变量 `SWITCH_MAC`
- **Pro2 模式**:Switch 2 Pro 手柄(USB 直通 WSL)输入转发到 Switch,无需映射;vendor procon2-driver 源码
- **状态实时推送**:连接状态(连接中/已连接/已断开)实时显示
- 修复:A/B 按钮映射(procon2 用 Xbox 命名)、宏列表停止(长间隔可中断)、蓝牙连接挂死(sock_connect 线程池 + 超时)

## 维护说明
- 可能会更新，但如有更大改动请单开fork
## 致谢

本项目使用了以下开源项目:
- [switch-controller-macro](https://github.com/Orangeeeeeeeeeeeeeeeeee/switch-controller-macro) - Switch宏控制器
- [joycontrol](https://github.com/mart1nro/joycontrol) - Nintendo Switch 蓝牙手柄模拟
- [joycontrol-pluginloader](https://github.com/Almtr/joycontrol-pluginloader) - joycontrol 插件加载器
- [procon2-driver](https://github.com/dalmatheo/procon2-driver) - Switch 2 Pro Controller Linux 驱动(MIT)
- [aiohttp](https://github.com/aio-libs/aiohttp) - Python 异步 HTTP/WebSocket
