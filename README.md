# ZTE ZXSLC SR7010（巡天 BE3600 Pro 青云版）ImmortalWrt 适配

基于上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（ImmortalWrt 25.12 + Linux 7.3.8）完成的中兴 **ZXSLC SR7010（巡天 BE3600 Pro 青云版，SoC ZX279129）** 开源内核与固件适配。部分内容（PCIe 上电时序驱动、`zte-fwslot` 多板识别、`02_network` 端口发现、`mkfw` 打包脚本等）沿用同一作者的 [ZTE-SR7110-ImmortalWrt](https://github.com/lovedongkui/ZTE-SR7110-ImmortalWrt)（BE5100 Pro+ / ZX279133）适配仓库，并在其基础上完成了 ZX279129 的芯片级差异适配。

> **⚠️ 免责声明**：本固件只在自家设备上测试成功，Wi-Fi 硬件哪怕是同一型号也有可能因为批次不同硬件略有差异，刷机前一定要备份好原厂的所有分区并提前测试 TTL，本固件不一定适用于所有同型号设备，刷机风险自负。

> ZX279129 与 ZX279133 同族但存在关键差异：仅 8K 条 PPU 指令 SRAM、SE SMMU0 的 ERAM/PLCR/STAT 布局不同、NPU 微码独立（本仓库携带 `zx279129-npu.bin`）。全部差异均通过 `eth->ppu_iram_8k` / `zte,zx279129-*` 兼容串严格隔离，对上游 SR1010 / SR7110 / G7615 等机型零影响。

## 更新日志（2027-01-01）

- **修复 MT7993 / MT7990 管理帧 TX token 与 `sk_buff` 泄漏**：新增 `zwrt-overlay/package/kernel/mt76/patches/0203-wifi-mt76-mt7996-reclaim-stale-mt7990-tokens.patch`（严格限定 `is_mt7990()`，不影响 MT7992 / MT7996）。
  - **现象**：设备连续运行 ~68 小时后，内核 `SUnreclaim` 从 `~19 MB` 持续攀升至 `~66.4 MB`（约 `0.7–1.3 MB/h`）。
  - **根因**（经 `CONFIG_SLUB_DEBUG=y` + `slub_debug=U,skbuff_small_head,skbuff_head_cache` 抓取调用栈定位）：`hostapd` 发出的 `ieee80211_mgmt_tx` 帧及其 `ack_skb` 副本（占 `skbuff_small_head` 活跃对象的 **99.65%**）在 `WFDMA0` 取走并清空队列（`MAIN0/MAIN1=0`）后，MT7993 固件偶发不回传对应的 `TX_FREE` 事件，导致 `dev->token` / `txwi`、`wcid->pktid` 中的 `skb` 以及 `local->ack_status_frames` 中的 `ack_skb` 永久泄漏（`MT7996_TOKEN_SIZE = 16384`，可静默泄漏数天）。
  - **修复**：在 `mt7996_tx_prepare_skb()` 中记录发送时间戳 `cb->jiffies`，在 `mt7996_mac_work()` 中新增 `mt7996_tx_token_gc()`：仅当 `MT_TXQ_PSD` / 需要 `TX status` 的 token 滞留超过 `5 * HZ` 且对应 TX DMA 队列已完全排空（`q->queued == 0`）时，安全摘除 token 并走 `mt7996_txwi_free()` → `mt76_tx_status_check()` 回收 `token + txwi + skb + ack_skb`。
  - **实测结果**：连续运行 1 小时 24 分钟（3 台无线终端、43.8 万 TX 包），`skbuff_small_head` 从 `109/115` 稳在 `121/138`（修复前同期 `+308`），`SUnreclaim` 稳定在 `19.5 MB`，`MAIN0/MAIN1/MCUWM` 全为 `0`，`dmesg` 零告警。
  - **同步更新成品固件**：`firmware/sr7010-immortalwrt-25.12-sysupgrade.bin` 及 `firmware/SHA256SUMS`。

## 更新日志（2026-12-29）

- **修复 ZX279129 有线桥接持续大流量（~7–8 MB）卡死问题**：新增 `zwrt-overlay/target/linux/zte/patches-7.3/737-net-zx279129-sr7010-red-qmg-fix.patch`（全部改动严格限定 `eth->ppu_iram_8k`，不影响 ZX279133 / SR7110 等机型）。
  - **现象**：任意有线口（`lan1..lan3` ↔ `wan`）持续传输 SMB/大流量约 `4600–5900` 包（`~7–8 MB`）后，`SOPC_RR` 指针锁死、`SSCH_STATE` 置位 `sopc2ssch_ful`，有线流量中断（Wi-Fi 正常）；经硬件 L2 桥与纯 Linux 软件桥二分对比证实问题在共享有线 TM/SIPC/SMCT/RED/QMG/SSCH/DMA 配置，而非 `l2br`/`PPU` 微码。
  - **根因与修复**（基于原厂 `np.ko` `isCpuType_129()` 反汇编 + 原厂 SR7010 实机 9 组寄存器全量对照）：
    - `SIPC`：`0x4000` 对齐原厂 `0x0f`（补齐 `sch_mode_sw` / `short_err_drop_en`），并对齐原厂权重表 `0x4020..0x4030`；
    - `SMCT`：修正 12-bit 门限寄存器（避免 ZX279133 的 14-bit 值 `0x1200..0x17ff` 截断回绕），对齐 `inport_pairs[4/5] = 0x0bff0bff` 与 `NP1_TH = 0x08800880`；
    - `RED`：`RED_IN_SHARE_MAX = 0x050a`、对齐 `0x20060/64/70/74/84/88/344/348/34c` 并禁用 `wifi_red_relax` 覆盖（消除 `TX timeout stalled`）；
    - `QMG`：`desc_out = 0x5d00`、`woe_out = 0x0`、`desc_in_hi = 0x3000`；
    - `SSCH`：`CFG = 0x3003`、`SPEND_BYTE = 0x0818`、`FILL_TIME = 0x04e1`、`MODE0/1 = 0xffffffff`；
    - `DMA` / `WSCH` / `BMU`：`DMA_RDSE_GAP = 5`、`WSCH_FILL_TIME = 0x4e1`、`WOE_SCH_FILL_TIME = 0x7cf`、`BMU_NORMAL_COUNT = 0x800`（`BPPI_THRESH` 保持原厂 `0x01058080`）。
  - **实测结果**：修复后开启硬件 L2 桥接连续传输 `167,777` 帧（>240 MB，`tx_timeouts=0`、`SSCH_STATE=0x0`、各口 `SOPC_RR` 收发一致），无卡死。
  - **同步更新成品固件**：`firmware/sr7010-immortalwrt-25.12-sysupgrade.bin` 及 `firmware/SHA256SUMS`。

## 更新日志（2026-12-21）

- **修复 MT7993 / MT7990 5G Wi-Fi 下行锁速（~80 Mbps）**：新增 `zwrt-overlay/package/kernel/mt76/patches/0202-wifi-mt76-mt7996-process-PPDU-TXS-with-zero-pid.patch`（5 行最小修复）。
  - 根因：MT7993 硬件封装的 802.3 数据帧 PPDU TXS（`fmt=2`）回报 `pid=0`，原驱动 `mt7996_mac_add_txs()` 中的 `if (pid < MT_PACKET_ID_NO_SKB) return;` 将其全部丢弃，只剩 OFDM `6.0 MBit/s` 的管理/EAPOL 帧更新 `wcid->rate`，导致默认开启的 mac80211 AQL（`aql_enable=1`）严重高估空口时间并顶满 `12000 us` BE 上限、饿死 A-MPDU 聚合。
  - 修复后：默认 `aql_enable=1` 下 `tx bitrate` 正常报告 `1200.9 MBit/s`（`80MHz HE-MCS 11 HE-NSS 2`），无需禁用 `STA_REC_HW_AMSDU` 或关闭 AQL。
- **补齐归档遗漏的 `735` 补丁**：新增 `zwrt-overlay/target/linux/zte/patches-7.3/735-net-zx279133-sr7110-dual-2g5.patch`。该补丁在非 PON 机型（SR7110 / SR7010）上正确置位 `ZX279133_ROUTE_CLK_EN`；缺少时从源码重编会导致 2.5G `wan` 口虽显示 `Link Up 2.5Gbps/Full` 但收发包均为 0。
- **构建环境说明**：请确保源码与构建目录使用 `umask 022`（避免 `0700`/`0600` 权限导致 `ubusd` 或 `hostapd` 无法读取配置/模块）。
- **流量统计与主题更新**：
  - `DEVICE_PACKAGES` 新增 `nlbwmon`、`luci-app-nlbwmon`、`luci-i18n-nlbwmon-zh-cn`、`luci-lib-chartjs`（累积流量统计）；
  - 新增 `zwrt-overlay/luci-patches/30_network.js`（替换 `feeds/luci/modules/luci-mod-status/htdocs/luci-static/resources/view/status/include/30_network.js`），移除重复 `poll.add` 并在进度条右侧直接显示 `Kbps/Mbps` 实时速率；
  - 默认切换回 ImmortalWrt 原版 `luci-theme-bootstrap` 主题（移除 `luci-theme-design`）。
  - 说明：纯 AP 模式（二层桥接、无 `wan` 接口、关闭 `dnsmasq`）下，概览页 WAN 速率条与 `luci.client-traffic`（仅统计 L3 `flowtable` 卸载流量）不会显示数据，路由模式 + 开启流量分载后正常生效。

## 硬件规格与适配状态

| 项目 | 硬件规格 | 适配状态 |
|---|---|---|
| SoC | ZTE ZX279129（双核 Cortex-A53，256 MiB DDR3） | ✅ 正常 |
| 内存 | 移除原厂 32 MiB `se_ddr_reserved`，可用内存 165 → **197 MiB** | ✅ 正常 |
| 闪存 | 128 MiB Winbond SPI-NAND（双 45 MiB 系统槽位 + 30 MiB `Plugin`） | ✅ 正常 |
| 1G LAN1..LAN3 | `SMAC0..2` + 内置 GEPHY（`mdio0` `0xa..0xc`） | ✅ 千兆双向 / SSH / LuCI 实测通过 |
| 2.5G WAN | `XMAC1` + `pon_serdes`（ZX279129 专属 2.5GBASE-X profile）+ `ZX279051 @ mdio0:01` | ✅ 2.5Gbps/Full + DHCP + NAT 上网实测通过 |
| Wi-Fi 7 | MediaTek MT7993 / MT7990（PCIe Gen2 x2，2.4G + 5G） | ✅ 冷启动全自动 `link up` + 驱动注册 `phy0` 实测通过 |
| 双槽位切换 | `zte-fwslot` + `sysupgrade`（Slot 0 `0x800000` / Slot 1 `0x3500000`） | ✅ 原生双槽无缝升级 / 回滚实测通过 |
| 共享 Overlay | `Plugin`（JFFS2）自动挂载为 `/overlay/.owrt`，配置跨固件持久化 | ✅ 实测通过 |
| 温度传感器 | `zx279133-pvt`（`/sys/class/thermal/thermal_zone0/temp`） | ✅ 实测通过 |
| 状态灯 | 绿色状态灯（`gpio0 5`）/ 红色故障灯（`gpio0 4`） | ✅ 正常 |

## 仓库目录结构

- `firmware/`：编译好的 `sysupgrade` 成品固件及 `SHA256SUMS`（含中文 LuCI 界面）
- `开发日志.md`：完整移植、5G 下行锁速根治（`0202`）、`735` 补丁与构建踩坑记录（本仓库已进入归档状态，欢迎 Fork 自行维护）
- `zwrt-overlay/`：面向 `fxfall/ZWRT`（基于 commit `7e5ef9d`）的完整适配补丁与新增文件
  - `zwrt-sr7010-modified.patch`：对上游已有文件的修改（`zte-fwslot`、`platform.sh`、`routers.mk`、`image/Makefile`、`02_network`、内核补丁 `210/240/242/729` 等）
  - `target/linux/zte/files/arch/arm64/boot/dts/zte/zx279129-sr7010.dts`：SR7010 设备树（注意：本机 WAN PHY `ZX279051` 实测在 **mdio0@1**，与 SR7110 的 mdio1 布局不同，勿照抄）
  - `target/linux/zte/zx279133/base-files/etc/uci-defaults/15_fix_zx279129_target_platform`：首次启动把 LuCI「目标平台」显示修正为 `zte/zx279129`（改写 procd 实际读取的 `/usr/lib/os-release: OPENWRT_BOARD` 及 `/etc/openwrt_release: DISTRIB_TARGET`，per-board 幂等，仅显示用途）
  - `target/linux/zte/patches-7.3/735-net-zx279133-sr7110-dual-2g5.patch`：非 PON 机型 `ZX279133_ROUTE_CLK_EN` 路由时钟与第二 XMAC 支持（沿用 SR7110 适配，SR7010 2.5G `wan` 正常通包必需）
  - `target/linux/zte/patches-7.3/736-net-zx279129-sr7010-support.patch`：ZX279129 核心支持补丁（8K PPU IRAM 越界保护、129 专属 SE SMMU0 ERAM/PLCR/STAT 布局、CPU TX 异常指令修复、`reset-gpios`、`zte,zx279129-pon-serdes` 2.5G profile）
  - `target/linux/zte/patches-7.3/737-net-zx279129-sr7010-red-qmg-fix.patch`：ZX279129 有线桥接大流量卡死修复（基于原厂实机寄存器对照对齐 `SIPC`/`SMCT`/`RED`/`QMG`/`SSCH`/`DMA`/`BMU`/`WSCH`，全部限定 `eth->ppu_iram_8k`）
  - `package/kernel/mt76/patches/0202-wifi-mt76-mt7996-process-PPDU-TXS-with-zero-pid.patch`：MT7993 / MT7990 允许 `wcid->sta` 的 `fmt=2` PPDU TXS 在 `pid=0` 时正常更新 `wcid->rate`，彻底修复默认 `aql_enable=1` 下的 5G 下行锁速（~80 Mbps）
  - `package/kernel/mt76/patches/0203-wifi-mt76-mt7996-reclaim-stale-mt7990-tokens.patch`：MT7993 / MT7990 定时回收固件未回传 `TX_FREE` 的滞留管理帧 / `TX status` token（限定 `is_mt7990()` 与 `q->queued == 0` 且超 `5 * HZ`），根治 `skbuff_small_head` / `SUnreclaim` 长期泄漏
  - `target/linux/zte/mkfw/sr7010-mkfw.py`：SR7010 双槽固件打包与 U-Boot 内存窗口补丁脚本
  - `package/firmware/zte/flies/`：`sr7010-uboot.bin`（带串口/鉴权解锁补丁的 stage-2 U-Boot）、`sr7010-header.bin`（版本头模板）、`zx279129-npu.bin`（129 专属 NPU 微码）
  - `Dockerfile.zwrt`：Ubuntu 24.04 编译环境镜像定义
- `tools/`：
  - `config_sr7010_telnet_clean.bin`：通用开启 Telnet 配置包（导入后 Web 后台 `admin/admin`，Telnet `root` / `abc123!@#`）
  - `zte-fwslot-sr7010`：静态编译的原厂系统兼容刷机工具（用于原厂 Telnet 首次刷入备用槽位；命令：`info` / `check` / `flash`）
  - `uart.py`：零依赖 Python 串口终端脚本（TTL 救砖用，115200 8N1）

## 快速刷机说明

> ⚠️ **刷机前务必备份原厂全部分区（尤其是 `tags` 与 `wifi`）！本固件设备树已将二者设为只读，但备份永远是你自己的责任。**

### 0. 开启原厂永久 Root Telnet（无拆机）
1. 登录 SR7010 原厂 Web 管理后台（默认 `http://192.168.5.1`），进入 **路由设置 → 恢复备份配置**，上传 `tools/config_sr7010_telnet_clean.bin` 并等待重启。
2. 重启后：
   - 原厂 Web 后台默认密码为 `admin`（Wi-Fi 名称/密码恢复机身标签默认值）；
   - 使用任意终端（Windows 可用 PowerShell `telnet` / PuTTY / MobaXterm，Linux/macOS 直接 `telnet`）连接 `192.168.5.1` 端口 `23`：账号 `root`，密码 `abc123!@#`。

### 1. 首次从原厂系统刷入（通过原厂 Telnet）
在电脑的仓库目录下启动临时 HTTP 服务（如 `python3 -m http.server 8000`），然后在路由器 Telnet 中下载 `tools/zte-fwslot-sr7010` 和 `firmware/sr7010-immortalwrt-25.12-sysupgrade.bin` 到 `/tmp/` 后执行：
```sh
cd /tmp
wget http://<电脑IP>:8000/tools/zte-fwslot-sr7010
wget http://<电脑IP>:8000/firmware/sr7010-immortalwrt-25.12-sysupgrade.bin
chmod +x zte-fwslot-sr7010
./zte-fwslot-sr7010 info
./zte-fwslot-sr7010 check sr7010-immortalwrt-25.12-sysupgrade.bin
./zte-fwslot-sr7010 flash sr7010-immortalwrt-25.12-sysupgrade.bin
reboot
```
**双槽位启动机制说明**：SR7010 的 U-Boot 并非固定从 A 槽或 B 槽启动，而是开机时同时读取 Slot 0（A 槽 `0x800000`）与 Slot 1（B 槽 `0x3500000`）的固件头，**自动启动 `serial` 序号更大的有效槽位**。`zte-fwslot flash` 会自动写入当前未运行的备用槽位，并将其 `serial` 设为当前最大值 + 1，因此重启后自动进入新固件，原厂系统完整保留在另一槽位作为出厂备份。

> ⚠️ **双槽防呆必读**：正因如此，`zte-fwslot flash` / `sysupgrade` **总是写入当前未运行的另一槽位**。**连续刷写两次就会覆盖另一槽位里的原厂备份**！
> - 升级前务必先执行 `zte-fwslot info` 看清两个槽位当前的版本与 `serial`；
> - 新槽位确认稳定前**不要**刷第二次；
> - 遇到小问题（如某网口不通、配置异常）先换网口/查日志，切勿盲目反复刷机。

### 2. 已在 ImmortalWrt 内在线升级
直接在 LuCI 网页 **系统 → 备份与升级 → 刷写新固件** 上传 `.bin`（勾选「保留配置」），或在 SSH 执行：
```sh
sysupgrade /tmp/sr7010-immortalwrt-25.12-sysupgrade.bin
```
共享 Overlay 会自动保留你的全部配置（并在检测到根文件系统更换时只保留设置、清理陈旧文件）。

### 3. TTL 串口救砖说明（双槽回退）
SR7010 支持双系统槽位（Slot 0 `0x800000` / Slot 1 `0x3500000`，每槽大小 `0x2d00000`）。本固件内置的 stage-2 U-Boot 已解锁串口与免密命令行（`serial=open`、`auth_required=0`）。如果刷入的新槽位无法正常启动，只需用 TTL 串口擦除坏槽即可自动回退到另一正常槽位：

1. **连接串口**：将 USB 转 TTL 模块按 `TX→RX`、`RX→TX`、`GND→GND`（**不要接 VCC**）连接到路由器串口焊盘，电脑端使用仓库自带脚本打开终端（115200 8N1）：
   ```sh
   python3 tools/uart.py /dev/ttyUSB0 115200
   ```
   （Windows 用户可将 `/dev/ttyUSB0` 替换为对应 `COM` 口，或使用 PuTTY / MobaXterm。）
2. **进入 U-Boot 命令行**：给路由器重新上电，在串口看到 `*** Press 1 means entering boot mode ***` 提示时立即按 `1` 进入 Boot Mode（若提示输入密码，请输入你本机原厂对应的 Boot Mode 密码；已刷入本仓库编译固件的槽位默认关闭密码校验），直至出现 `=>` 提示符。
3. **擦除异常槽位并重启**（**务必确认另一槽位完好，只擦出问题的那个槽位**）：
   - 如果不确定上一轮启动的是哪个槽，先输入 `reset` 让它跑一轮重启（不要按 `1`），看清日志里的启动地址（`0x800000` = Slot 0，`0x3500000` = Slot 1）后再按 `1` 进来操作。
   - 若 **Slot 1（B 槽）** 启动异常，且确认 Slot 0（A 槽）完好：
     ```sh
     mtd erase.spread spi-nand0 0x3500000 0x2d00000
     reset
     ```
   - 若 **Slot 0（A 槽）** 启动异常，且确认 Slot 1（B 槽）完好：
     ```sh
     mtd erase.spread spi-nand0 0x800000 0x2d00000
     reset
     ```
   - （ZTE U-Boot 命令行可能不支持 `&&` 串联，请**分两行输入**。）

> 🛑 **救砖防呆红线（血泪教训）**：
> - **绝对不要盲擦两个槽位！** 如果擦完一个槽位重启后依然无法进入系统，**立刻停手**，拍下完整串口日志求助，切勿继续擦第二个槽位。
> - 如果此前已经**连续刷写过两次**导致双槽均非原厂、或串口已出现整槽 `block @0x800000 ... @0x34e0000 is bad block` 后接 `CAN NOT FIND VALID VERSION!!!`，说明双槽内已无有效引导/固件，**TTL 串口已无法软救**，只能拆下 SPI-NAND 闪存用编程器烧录原厂备份恢复。
> - **切勿**在 U-Boot 中盲目执行来路不明的 `nand erase` / `nand write` 命令（尤其是未经确认的偏移或 AI 自动生成的命令），错误的擦写参数会破坏 OOB / ECC 导致整槽被识别为坏块。
> - **严禁**在 U-Boot 中擦写 `0x0`（`bootloader`）、`0x100000`（`tags`，含 SN/MAC）、`0x200000`（`wifi`，含无线校准）分区！

### 4. 旁路由用户注意
如内网接有旁路由（单臂非对称路由），建议在 **网络 → 防火墙** 中关闭「软件流量分载」与「硬件流量分载」（`flow_offloading=0`、`flow_offloading_hw=0`），避免 NPU 硬件流卸载导致非对称回包被丢弃。

## 从源码复现编译

```bash
git clone --depth=1 https://github.com/fxfall/ZWRT.git
cd ZWRT
git apply /path/to/zwrt-overlay/zwrt-sr7010-modified.patch
cp -r /path/to/zwrt-overlay/{target,package} ./
# 在配置中选择 Target: zte/zx279133 -> Profile: ZTE ZXSLC SR7010 后编译
make -j$(nproc)
```
> 注：`zte/zx279133` 是 ZX27913x 家族（SR1010 / SR7110 / SR7010 / G7615 …）共用的构建子目标目录，ZX279129 的全部差异都在设备层（`zx279129-sr7010.dts`、`zte,zx279129-*` 兼容串、129 NPU 微码）实现，因此无需也不应改动 subtarget。为避免 UI 误导，固件内置 `uci-defaults` 脚本会在首次启动时把 `/usr/lib/os-release` 的 `OPENWRT_BOARD`（procd `system board` 的数据源）与 `/etc/openwrt_release` 的 `DISTRIB_TARGET` 修正为 `zte/zx279129`（仅显示用途，per-board 幂等），因此 LuCI 概览页「目标平台」显示 **`zte/zx279129`**；menuconfig 的 Target/Subtarget 帮助文本也已按家族口径标注（ZX27913x，含 ZX279129/132/133），Target Profile「ZTE ZXSLC SR7010」的帮助文本明确标出本机 SoC 为 **ZX279129**。
> 推荐使用 `zwrt-overlay/Dockerfile.zwrt` 构建 Docker 编译环境（`docker build -t zwrt-builder -f Dockerfile.zwrt .`），本仓库发布固件即在该环境中编译。

## 致谢

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT)：提供完整的 ZX279133 开源内核、NPU 驱动、SerDes/XPCS 及 `zte-fwslot` 框架
- [lovedongkui/ZTE-SR7110-ImmortalWrt](https://github.com/lovedongkui/ZTE-SR7110-ImmortalWrt)：本仓库的 PCIe 上电时序驱动（`242-pci`）、`02_network` 端口发现、`zte-fwslot` 多板识别与 `mkfw` 打包脚本均源自该 SR7110（BE5100 Pro+）适配仓库
- [GaoYuCan/sr7100-openwrt](https://github.com/GaoYuCan/sr7100-openwrt)：参考同系列硬件与打包思路
