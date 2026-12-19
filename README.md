[OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify) 最新汉化版，汉化源日期线为20261219  
部分汉化参考了[OpCore-Simplify-Chinese](https://github.com/firste2026/OpCore-Simplify-Chinese)  项目。  
为什么汉化？  
不要问为什么，hd4600核显天下第一🐶，现已支持tahoe  

<img width="935" height="628" alt="Screenshot 2026-11-05 103854" src="https://github.com/user-attachments/assets/fa966cd6-01e6-4e8f-9d8b-13c0462dc6a0" />


## 更新说明

### 20261219（第二次同步）

- 同步上游 `0c7ec2f`（2026-12-19）→ `14a09b8`（2026-12-19）的全部更新。
- `RealtekCardReader` 与 `RealtekCardReaderFriend` 的下载仓库由 `Baio1977` 切换到 `0xFireWolf`，并更新 `RealtekCardReaderFriend` 的描述。
- 非 Sinetek 路线的 Realtek 读卡器改为选择 `RealtekCardReaderFriend`（会按依赖自动带上 `RealtekCardReader`）。
- README 汉化源日期线保持为 `20261219`。

### 20261219

- 同步上游 `777069c`（2026-12-14）→ `0c7ec2f`（2026-12-19）的全部更新。
- 移除 `RealtekBluetoothFirmware` kext 支持：删除 `kext_data.py` 中的条目、`pci_data.py` 中 `RealtekBluetoothIDs` 列表及其在 `BluetoothIDs` 中的合并，并去掉 `kext_maestro.py` 里对应的蓝牙选择分支。
- `SMCRadeonSensors` 改用 GitHub Releases 获取（移除 `nightly.link` 的 `download_info`）。
- README 汉化源日期线更新为 `20261219`。

### 20261214

- 同步上游 `5bf600f`（2026-12-13）→ `777069c`（2026-12-14）的全部更新。
- `Scripts/acpi_scope.py`：重写 `_extend_producer_if` 的相邻 If 合并判定。改为按起始偏移从模块级控制块表中直接取出「守卫 If」，不再逐层向上寻找最近的控制块；仅当相邻 If 的条件与守卫 If 完全一致（`\x93` + 单字节字段引用，且字段宽度与标量尺寸表匹配）、该名称只对应一个在生产者之前声明的非表 `Field` 时才合并，避免复制重复谓词或引用尚未声明的字段。
- 合并后的替换区间、包长度编码与上下文校验统一以守卫 If 为基准；`_extend_producer_if` 新增 `declarations` 参数。
- README 汉化源日期线更新为 `20261214`。

### 20261213

- 同步上游 `cad86bb`（2026-12-11）→ `5bf600f`（2026-12-13）的全部更新。
- 重写 `Scripts/acpi_scope.py` 的 AML 解析：改用符号表（`ChainMap`）与延迟控制块遍历替代旧的 `_bind_nodes` 两遍绑定，扩展操作码按参数类型表统一遍历（支持 `NameOrRef`、`Byte/Word/DWordData`、`Else` 等），并把 Method 参数数量纳入符号解析。
- 减少 ACPI Scope 补丁体积：新增相邻保护块合并（`_pack_adjacent_guards`）与重复 Scope 拆分（`_separate_repeated_scope`），增加 `rebase` 类型补丁，重构为 `_plan_scope_patches`，并缓存字段的零偏移数据。
- 跳过父前缀无法解析的 AML `External` 声明，避免错误推断方法参数数量。
- 新增错误提示已汉化，README 汉化源日期线更新为 `20261213`。

### 20261211

- 同步上游 `f2ca2a7`（2026-12-06）→ `cad86bb`（2026-12-11）的全部更新。
- 新增 `NativeTouchID` kext 支持：识别指纹传感器 PCI ID（`27C6-533C`），生物识别设备不再一律标记为不兼容，命中的设备按 Darwin 22.0.0 起的兼容区间处理并自动选中 `NativeTouchID`（依赖 Lilu），同时提示需安装其用户态守护进程及 Windows Hello 双系统指南。
- `XHCI-unsupported` 下载地址更新为 v0.8.1（资产名改为 `XHCI-unsupported.zip`）。
- 顺带修正部分日志文案（Intel Wi-Fi / GPU 检测提示的英文冠词）。
- README 汉化源日期线更新为 `20261211`。

### 20261206

- 同步上游 `662067b`（2026-12-05）→ `f2ca2a7`（2026-12-05）的全部更新。
- 修复 iasl 下载时对 open-acpica GitHub Releases 版本标签的识别：改为从 `/acpica/releases/tag/` 链接中提取标签，不再依赖已失效的 `<li data-item-id="release-` 结构。
- README 汉化源日期线更新为 `20261206`。

### 20261205

- 同步上游 `37e5eaa`（2026-11-29）→ `662067b`（2026-12-05）的全部更新。
- 同步 SSDTTime 上游：重写 ACPI 表加载与预补丁流程，应用预补丁后自动重算 DSDT 校验和；增强表签名与二进制校验；iasl 下载优先使用 open-acpica GitHub Releases（同时获取 iasl.exe 与 acpidump.exe），失败时回退 Intel 官网，并屏蔽有问题的 `20260408` 版本；Linux 下导出 ACPI 表时补充读取权限。
- 新增 `Scripts/acpi_scope.py`：自动分析 DSDT/SSDT 的 Scope 引用，必要时重排或生成补丁，修复 macOS ACPICA 下的 Scope 查找错误（`AE_NOT_FOUND`）；移除旧的 RCSP（`remove_conditional_scope`）补丁。
- 调整 ACPI 补丁生成：PLUG 的 `_DSM` 改为在 `_OSI ("Darwin")` 内判断并补充 `Else` 返回；BUS0 SSDT 固定命名；修复 RTC0 唯一设备名与 `External` 声明；`apply_acpi_patches` 保留 `Enabled` 且不再按 Comment 排序。
- AMD 数据更新：补全 AMD CPU 代号（Naples、Rome、Genoa、Bergamo、Turin、Strix Halo 等）与芯片组列表；AMD 平台 MMIO 白名单改为按芯片组范围判断；新增 USB4 NHI PCI ID 检测并据此启用相关内核补丁；改进 AMD 内核补丁及 `_mtrr_update_action`、TRX40 的处理。
- Intel 芯片组数据同步并重排（补全 Meteor Lake、Arrow Lake、Panther Lake、Wildcat Lake 等），据此更新 `DevirtualiseMmio`、`ProtectUefiServices` 等 Quirks 判断（12 代及以上笔记本不再启用 `DevirtualiseMmio`）。
- NootRX 下载地址切换为 `git.chefkiss.dev`。
- 新增错误提示与界面文案已汉化，README 汉化源日期线更新为 `20261205`。

### 20261129

- 同步上游 `6241330`（2026-11-20）→ `37e5eaa`（2026-11-29）的全部更新。
- 选中 `BTLEAdvFixup` 时自动追加启动参数 `-btleadv`（Intel 蓝牙 AWDL 修复）。
- README 汉化源日期线更新为 `20261129`。

### 20261120

- 同步上游 `9aed67e`（2026-11-08）→ `6241330`（2026-11-20）的全部更新。
- 音频选择改为自动：AppleALC 默认选中，Tahoe 且无需 OCLP 时自动追加 SimpleHDA，不再需要交互选择。
- Broadcom Wi-Fi 选择改为自动：仅在需要 OCLP 时启用 IOSkywalkFamily（Tahoe 追加 AirPortBrcmNIC-Tahoe），不再提示选择 SimpleBCM。
- Intel Wi-Fi 原生驱动由 `AirportItlwm-laobamac` 更换为 `ForbiddenItlwm`，并新增配套 `BTLEAdvFixup`（Intel 蓝牙 AWDL）；Feixiao 改用 `JoMei9019-real` 分支。
- Realtek Wi-Fi 驱动 `AirportRTW89` 更换为 FranciumOS 的 `AirPort_RTW89`，同步 RTW89 网卡 ID 列表，移除旧内核补丁。
- IntelBluetoothFirmware 改为从 GitHub Releases 获取。
- 固定使用 OpenCorePkg 1.0.9（含混合 CPU 拓扑修复）。
- 同步 AppleALC 1.9.9 的 codec layout 列表。
- 移除 AMD Navi 显卡选择 Intel 核显时的 NootRX 提示暂停。
- 蓝牙 kext 选择逻辑提前到网络设备之前执行。
- README 汉化源日期线更新为 `20261120`。

### 20261108

- 同步上游 `eec4cfb`（2026-11-05）→ `9aed67e`（2026-11-08）的全部更新。
- 修正 C422 芯片组默认 Quirks 判断，补全 HEDT CPU（Gulftown / Bloomfield）识别，`AppleXcpmExtraMsrs` 不再限制 CPU 代号范围。
- AirPortAtheros40-Tahoe 下载地址更新为 `v1.0.1`。
- README 汉化源日期线更新为 `20261108`。

### 20261105

- 同步上游 `f0e1e44`（2026-10-16）→ `eec4cfb`（2026-11-05）的全部更新。
- 新增 WhateverXe（Intel Xe 核显）支持及相关提示汉化。
- 新增现代 NVIDIA（Turing / Ampere / Ada Lovelace / Blackwell）支持及相关提示汉化。
- 新增 SimpleBCM（Broadcom Wi-Fi 原生 Skywalk）与 AirportRTW89 支持。
- 新增 14 个 Intel VMD 控制器 ID。
- 重写自动更新流程：增加 SHA 校验、失败回滚、更新恢复和安全解压检查，并补全中文提示。
- 优化下载缓存、集中管理 SSL 上下文，更新 macOS 版本推荐逻辑。
- 补全新增 kext 描述、Wi-Fi / 显卡选择界面、Kext 兼容性检查等界面的汉化。
- README 汉化源日期线更新为 `20261105`。

## 自动更新说明

- 从本版本开始，程序启动时会检查并更新本仓库（`ZoomBili/OpCore-Simplify-CN`），不会再从上游英文仓库覆盖汉化文件。
- 使用 Git 克隆方式运行时，程序会检测到 `.git` 并跳过自动更新，请使用 `git pull` 更新。
- 旧版 ZIP 包内置的更新地址仍指向上游，需要手动下载一次本版本；之后即可从本仓库自动更新。
