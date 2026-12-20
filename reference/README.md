# 参考资料说明（`reference/`）

本目录提供用于后续排障、驱动核对与复现编译的脱敏纯文本参考资料。不包含任何设备原厂全分区镜像、个人配置、闭源内核二进制或真实设备标识。

| 文件 | 说明 |
| --- | --- |
| `dotconfig-sr7010` | 早期（2026-12-16）SR7010 编译 `.config` 快照，可作为配置基线参考。使用前请对照根目录 `开发日志.md` 额外确认 `nlbwmon`、`luci-app-nlbwmon`、`luci-i18n-nlbwmon-zh-cn`、`luci-lib-chartjs`、`luci-theme-bootstrap`、`kmod-mt7990-firmware` 等选项。 |
| `stock-sr7010.dts` | 原厂固件中提取并反编译的 SR7010 设备树（DTS），供核对引脚、时钟、分区、PCIe 与外设地址。 |
| `stock_pcie_serdes.txt` | 原厂系统下的 PCIe / SerDes 寄存器快照。 |
| `stock_phy4000_ssch.txt` | 原厂系统下的 PHY / 时钟相关寄存器快照。 |
| `stock_regs.txt` | 原厂系统下的通用关键寄存器快照。 |
| `stock_pcie_npu_dmesg.txt` | 原厂系统启动期间的 PCIe / NPU / Wi-Fi 相关 `dmesg` 摘录（设备 MAC 地址已脱敏替换为占位值）。 |
| `dmesg_net_wifi.txt` | 网络与 Wi-Fi 驱动初始化相关的 `dmesg` 摘录。 |
