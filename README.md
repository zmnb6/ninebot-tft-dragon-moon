# 绯龙斩月 2.0 · 九号 5 寸 TFT 仪表全主题归档

> **Ninebot TFT (025F / V2.5.15) · 60Hz 丝滑版 (`v32-pclk28-accel`) & 安卓 / 苹果 iOS 双端刷写工具（通用脱敏公开版）**
>
> 平台：**BES2003**（Cortex-M33 AP + 双核 Cortex-A7，NuttX + LVGL）
> 适用设备：九号（Segway-Ninebot）**5 寸 TFT 彩色仪表 D2X5（`0x025C` / `0x025F` · V2.5.15）**
> 当前最新：**[`v1.4.35`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/tag/v1.4.35)**（热修版：修复 `v1.4.34` 内置 `025F v32` 固件 ZIP 中央目录偏移校验报错；Android & iOS 双端同步更新）

---

## 一、主题演示（`025F` QEMU 实渲）

| 驻车 / 绯龙·动待机 | 骑行加速（F 挡 52 km/h） | 灵脉充能（充电页面） |
| :---: | :---: | :---: |
| ![绯龙斩月 2.0 驻车待机](images/dragon-moon-idle.png) | ![绯龙斩月 2.0 骑行加速](images/dragon-moon-riding.png) | ![绯龙斩月 2.0 灵脉充能](images/dragon-moon-charging.png) |

---

## 二、下载与平台兼容性

> **一键下载**：前往 **[Releases · `v1.4.35`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/tag/v1.4.35)** 下载安装包与全部成品文件（或使用下方直链）：
>
> - [Android · `FLOW-TFT-Flasher-1.4.35-bundled.apk`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/download/v1.4.35/FLOW-TFT-Flasher-1.4.35-bundled.apk)
> - [iOS · `FLOW-TFT-Flasher-1.4.35-adhoc-hotspot.ipa`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/download/v1.4.35/FLOW-TFT-Flasher-1.4.35-adhoc-hotspot.ipa)（巨魔 / 含热点权限证书）
> - [iOS · `FLOW-TFT-Flasher-1.4.35-adhoc.ipa`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/download/v1.4.35/FLOW-TFT-Flasher-1.4.35-adhoc.ipa)（通用 Ad-hoc）
> - [iOS · `FLOW-TFT-Flasher-1.4.35-unsigned.ipa`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/download/v1.4.35/FLOW-TFT-Flasher-1.4.35-unsigned.ipa)（未签名 / 全能签重签包）
>
> - **Android APK** **已内置** `025F` 原厂救砖包、`025F 60Hz 丝滑版 v32`（`v32-pclk28-accel`）固件、`drg_live.bin` 实况包以及全部 6 个主题包，只需安装 1 个 APK 即可完成全部操作。
> - **iOS `.ipa`** **已内置** `025F 60Hz 丝滑版 v32`（`v32-pclk28-accel`）固件、`drg_live.bin` 实况包及全部 6 个主题包（如需刷回原厂救砖包，可在 App 内点「导入本地 `.bin`」导入外部文件）。

### 支持主题与槽位分配

| 槽位 | 主题 | 包文件 | 大小 | 说明 |
| :---: | --- | --- | ---: | --- |
| `0` | 高达 RX-0 典藏版 | `gundam.ftpk` | `567.8 KiB` | 独立槽位，可与其它主题共存 |
| `1` | EVA-02 NERV / MAGI | `eva02.ftpk` | `598.8 KiB` | 纯原版座舱（无人物贴图），独立槽位 |
| `2` | Chiikawa 人鱼岛白昼 | `chiikawa_day.ftpk` | `731.8 KiB` | 已解锁，独立槽位 |
| `3` | 绯龙斩月 2.0 精简包 | `dragon_moon.ftpk` | `714.5 KiB` | 与星夜**共用槽位 3**，互推覆盖；配合 `drg_live.bin` 显示实况动效 |
| `3` | Chiikawa 人鱼岛星夜 | `chiikawa_night.ftpk` | `744.0 KiB` | 与绯龙**共用槽位 3**，切换回绯龙时重推绯龙精简包即可（`drg_live.bin` 不丢失） |
| `4` | KTM 赛道 Big 2.2 | `ktm_track.ftpk` | `128.1 KiB` | 橙色大数字赛道仪表，独立槽位不冲突 |
| `0xFE` | 绯龙实况人物动效 | `drg_live.bin` | `6.30 MiB` | 90 帧无损叠加层，需配合槽位 3 绯龙精简包显示 |

### 平台支持说明

| 平台 | 支持状态 | 安装包与说明 |
| --- | --- | --- |
| **Android（8.0 / API 26 及以上）** | ✅ **已支持（实车主力）** | 下载 `FLOW-TFT-Flasher-1.4.35-bundled.apk` 直接安装；内置 `025F 60Hz v32` 固件，采用 3 页签简洁分页 UI（连接与刷入 / 主题管理 / 内存管理），支持九号车型识别过滤、车辆保存一键直连、独立内存管理与自动云更新。 |
| **Apple iOS（15.0 及以上）** | ✅ **已适配（原生 SwiftUI 公测版）** | 提供 3 种 `.ipa`（均需侧载 / 巨魔 / 证书签装）：<br>• **`adhoc-hotspot.ipa`**：已封入 `HotspotConfiguration` 权限（适合 **TrollStore 巨魔** 或支持热点权限的证书，可一键加入车机热点）。<br>• **`adhoc.ipa`**：通用 Ad-hoc 签包（无热点权限时自动复制密码并跳转系统 Wi-Fi）。<br>• **`unsigned.ipa`**：未签名包（供 Sideloadly / AltStore / SideStore / 爱思助手 / 个人开发者证书重签）。<br>*注：iOS 版已完成 CI 核心协议单测与编译签名验证，真机 BLE/Wi-Fi 与实车刷入仍待更多车友实测反馈。* |

---

## 三、保姆级详细使用教程

### ⚡ 旧版 FLOW15 直接覆盖升级 `60Hz v32`（4 步速览）

> 已刷过旧版 FLOW15（如 `drg-full-5`～`drg-full-12`）的车辆**无需回退原厂，也无需重推任何主题包**：
> 1. **连接车辆并读取版本**：强停「九号出行」后打开 `v1.4.35` 连接车辆，确认仪表型号为 `025F`。
> 2. **选择 `60Hz v32` 固件**：接通仪表热点后，在刷写区选择内置 **`025F 绯龙斩月 60Hz 丝滑版（v32-pclk28-accel）`**（iOS 点 **「选内置 60Hz v32」**）。
> 3. **直接覆盖刷写**：核对摘要后开始写入（保持亮屏、勿切走 App），等待进度条至 100%。
> 4. **重启即用**：仪表自动校验重启后即进入 60Hz 丝滑 UI（原已推送主题直接保留；仅在实况动画异常时补推一次 `drg_live.bin`）。

### 步骤 0：刷写前准备与核对（安卓 / 苹果通用）

1. **确认车型与版本**：仅适用于九号 **5 寸彩屏 D2X5（`0x025C` 或 `0x025F` · V2.5.15）**。其他版本进入工具后自动锁定只读，禁止写入。
2. **确认电量与环境**：车辆停稳驻车、电量充足（**切勿在骑行中操作**）；刷写期间手机保持亮屏、靠近仪表。
3. **开机密码干扰**：若车辆开启开机数字密码，请先输入密码进入主界面后再连接配对，避免 `Auto` 键被密码框占用。
4. **强停「九号出行」**：车辆 BLE 为单连接槽位，连接前务必在系统设置 / 后台彻底关闭「九号出行」（安卓建议点「强行停止」，iOS 上划彻底杀掉后台）。
5. **预留 `/data` 空间**：仪表 `/data` 总容量约 `13.0 MB`。刷入前建议在仪表「设置 → 切换主题」删掉多余主题，确保能装下 `dragon_moon.ftpk`（`714.5 KiB`）+ `drg_live.bin`（`6.30 MiB`）。

---

### A. Android（安卓）使用教程

#### 1. 安装工具与云更新
1. 在 [Releases · `v1.4.35`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/tag/v1.4.35) 下载 **`FLOW-TFT-Flasher-1.4.35-bundled.apk`**（约 `57.2 MiB`）并安装。
2. 打开 **FLOW / TFT**（左上角显示 `v1.4.35`；界面分为 **连接与刷入 / 主题管理 / 内存管理** 3 个页签）：
   - 进入 App 后会自动静默检查本仓库最新 Release（连接仪表热点无互联网时不会弹窗报错）；
   - 若有新版，会弹出**更新弹窗并显示完整更新内容、包体积与 SHA-256**，点击「立即下载 APK」或「打开发布页」即可更新，也可勾选「忽略此版本」；
   - 顶部状态卡片右侧随时提供「检查更新」按钮。
3. 点击顶部黄色横幅 **「立即授权」**，授予蓝牙扫描/连接及定位权限，并打开手机蓝牙与定位开关。

#### 2. 自动扫描连接车辆 & 保存密钥
1. 确保车辆**正常开机亮屏**且「九号出行」已**强行停止**。
2. 点击 **「扫描附近车辆（BLE）」**（默认自动识别九号车型特征并过滤周围杂项蓝牙），点击自己车辆的广播名（也支持「按地址直连车辆」手动输入 BLE MAC）。首次连接后车辆信息将保存在本地，支持自定义备注名并在下次首页一键直连。
3. 保持勾选 **「记住本车密钥」**，按车把 **`Auto` 确认键**完成配对。
   - 配对成功后 App 以 `AndroidKeyStore` AES-GCM 加密保存专属 `0x5D` 密钥，后续即使黑屏/关机也可免按 `Auto` 直连刷回原厂救砖包。
4. 配对后自动读取版本并拉起仪表热点 `DIRECT-xxxx`：系统弹窗提示连接到设备 Wi-Fi 时点击 **「连接 / 始终允许」**，若提示无互联网**不要切回流量或家里 Wi-Fi**。

#### 3. 刷入 `025F` 60Hz 丝滑版 `v32-pclk28-accel`
1. 在 **`03 · 选择仪表固件 OTA`** 中选择内置的 **`025F 绯龙斩月 60Hz 丝滑版（v32-pclk28-accel）`**（旧版 `025C` 历史固件默认折叠，界面更简洁）。
   - ⚠️ **不要误选官方原厂救砖包 `Ninebot_TFT_025F_original_recovery.bin`**（原厂固件没有 UDP `:16869` 主题服务，选它刷入后推主题会出现 `Poll timed out`）。
2. 核对摘要与 SHA-256，勾选确认核对。
3. 速度模式建议默认 `TURBO`；若出现较多重传可切换 `STANDARD` 或 `SAFE`。
4. 点击开始写入，等待进度条到 100% 且仪表自动校验重启（途中勿锁屏、勿切走 App、勿断电）。

#### 4. 推送主题与实况动效
1. 重启亮屏后重新连接车辆并接通仪表 Wi-Fi 热点。
2. 在 **`02 · Wi-Fi 极速推主题`** 点击 **「探测主题引擎状态」**，确认显示 `FLOW15 引擎` 及 `/data` 剩余空间。
3. 推送绯龙斩月：
   - **推荐**：点 **「一键装齐（精简包 → 实况）」**，自动先推 `dragon_moon.ftpk`（槽位 3），间隔 `1.8s` 后再推 `drg_live.bin`（6.30 MiB）。
   - **分步**：先推槽位 3 绯龙精简包，完成后再推 `drg_live.bin`。
4. 推送其他主题：直接点击对应的 **高达 / EVA-02 / Chiikawa 白昼 / Chiikawa 星夜 / KTM 赛道 2.2** 按钮即可。
   - 注意：槽位 3 由 **绯龙斩月** 与 **Chiikawa 星夜** 共用，互推会覆盖对方；若需切回绯龙，重新推送绯龙精简包即可（`drg_live.bin` 不会丢失）。
5. 仪表内「设置 → 切换主题」可随时切换或删除主题；驻车 P 挡首页双击确认键也可快捷热切。在 App 独立 **「内存管理」** 页也可免更新固件实时查看 `/data` 空间与 `/data/flow_themes` 内容，支持逐项删除及一键清理固件残留/恢复原厂。

#### 5. 黑屏 / 关机救砖
1. 强行停止「九号出行」。
2. 打开 **FLOW / TFT** → **「关机/黑屏救砖直连（免按 Auto · 免开机）」**，填入车辆 BLE MAC。
3. 自动用已保存 `0x5D` 密钥登录并接通仪表热点后，选择内置 **`官方 V2.5.15 (025F) 原厂救砖 OTA`** 写入恢复。

---

### B. Apple iOS（iPhone / iPad）使用教程

> 原生 SwiftUI 版（`iOS 15.0+`）通过 POSIX BSD Socket 直连车机无外网 Wi-Fi（规避 `Network.framework` 路由异常），核心协议层已完成 `OP_DATA2` 逐包 CRC32、Encryption2 与 Keychain 密钥持久化适配。

#### 1. 下载并安装 `.ipa`
前往 [Releases · `v1.4.35`](https://github.com/zmnb6/ninebot-tft-dragon-moon/releases/tag/v1.4.35)（Android 与 iOS 均已同步升级至 `v1.4.35`）按你的安装方式选择：
- **TrollStore（巨魔）**：下载 **`FLOW-TFT-Flasher-1.4.35-adhoc-hotspot.ipa`** 直接导入安装（支持一键自动加入车机热点）。
- **个人开发者证书（含 Hotspot 权限）**：下载 **`adhoc-hotspot.ipa`** 用签名工具重签安装。
- **免费 Apple ID / 侧载工具（全能签 / Sideloadly / AltStore / SideStore / 爱思助手等）**：下载 **`FLOW-TFT-Flasher-1.4.35-unsigned.ipa`** 或 **`FLOW-TFT-Flasher-1.4.35-adhoc.ipa`** 重签安装（无热点权限也可正常使用，只是连车机 Wi-Fi 改为自动复制密码 + 跳系统设置手动连接）。
- 侧载安装后，如系统提示「未受信任的开发者」，请前往 **「设置 → 通用 → VPN 与设备管理」** 信任对应描述文件；iOS 16+ 需开启「开发者模式」。

#### 2. 首次打开授权
1. 上划彻底关闭「九号出行」App，确保车辆亮屏解锁进入首页。
2. 打开 **FLOW / TFT Flasher iOS**，弹窗请求 **「蓝牙」** 与 **「本地网络」** 权限时务必点击 **「好 / 允许」**（漏点请到「设置 → FLOW Flasher」里重新打开）。
3. 顶部右侧「检查更新」可随时检查新版（启动也会静默检查）。

#### 3. 蓝牙配对与连接车机热点（卡片 `01`）
1. 保持勾选 **「记住本车密钥（存 iOS Keychain）」**。
2. 点击 **「扫描车辆」**，在列表中点击你的车辆名称，按车把 **`Auto` 确认键**完成配对（首次配对后密钥加密存入 iOS Keychain，后续可免按键直连）。
3. 配对成功后点击 **「读取版本/热点」**，界面会显示热点名 `DIRECT-xxxx` 与仪表版本号（如 `0x025F`）。
4. 点击 **「一键加入热点」**：
   - **有热点权限版（`adhoc-hotspot.ipa`）**：系统弹窗时点 **「加入」**，App 自动等待 DHCP 并探测 `192.168.1.1:16868`。
   - **免费自签 / 无热点权限版**：App 会自动将热点密码复制到剪贴板并跳转 **「设置 → 无线局域网」**，手动选中 `DIRECT-xxxx` 并粘贴密码连接；连上后返回 App 点击 **「实测连通」**，看到原版 `status=8` 确认即已接通。
   - ⚠️ 系统若提示「无互联网连接」，请务必选择 **「保持使用无线局域网」**，勿切回蜂窝或家里 Wi-Fi。

#### 4. 刷入固件（卡片 `03`）
1. 若仪表当前是官方原厂 `025F` 固件（或需要从旧版 FLOW15 直接升级），先在 **`03 · 仪表固件 OTA（TCP :16868）`** 点击 **「选内置 60Hz v32」**。
2. 传输节奏默认 `TURBO`（若信号弱或重传多可切 `STANDARD` / `SAFE`）。
3. 点击 **「开始刷写已校验固件（不自动续写）」**，保持手机亮屏在前台直至 100% 且仪表自动重启。
4. 如需刷入外部固件或原厂救砖 `.bin`，点击 **「导入本地 .bin」** 从「文件」App 选择（支持文件共享导入）。

#### 5. 推送主题与实况动效（卡片 `02`）
1. 仪表重启亮屏后重新蓝牙认证并连上车机 Wi-Fi 热点。
2. 在 **`02 · Wi-Fi 极速推主题（UDP :16869）`** 点击 **「探测引擎」**，确认返回 `FLOW15 引擎` 与 `/data` 剩余空间。
3. 推送绯龙斩月（iOS 版按顺序**分两步**点）：
   - 第一步：点击 **「推送 绯龙斩月 2.0 精简包（槽位 3 · 714.5 KiB）」**，等待完成；
   - 第二步：点击 **「推送 绯龙实况人物动效（6.30 MiB 高清融合）」**，等待进度完成并自动索引启用。
4. 推送其他主题：直接点击 **「推送高达 RX-0」/「推送 EVA-02」/「Chiikawa 白昼」/「Chiikawa 星夜」/「推送 KTM 赛道 2.2」**，也支持 **「导入本地 .ftpk」** 及顶部热切换按钮。
5. 如推送异常或需要排查，可在底部 **「实时运行日志」** 一键 **「复制日志」**（日志不记录车机 Wi-Fi 密码）。

---

## 四、常见报错与排查

| 现象 / 报错 | 原因 | 解决办法 |
| --- | --- | --- |
| 探测或推主题报 `Poll timed out` | 当前仪表运行的是官方原厂 025F 固件（无 UDP `:16869` 主题服务） | 先在 `03` 卡片选择并刷入 **`60Hz v32`**，重启后再推主题 |
| 扫描不到车 / 一连就超时 | 「九号出行」后台占用了 BLE 单连接槽位，或停在开机密码页 | 彻底关闭「九号出行」；输入开机密码进入主界面后再连接 |
| 按 `Auto` 键没反应（跳数字） | 当前停留在开机密码页面 | 完成密码解锁进入仪表首页后再点配对 |
| `Wi-Fi` 连上后自动断开 | 手机系统自动切回流量/家里 Wi-Fi | 弹窗选「保持连接/始终允许」，安卓暂关「WLAN 助理/智能切换」；iOS 保持在前台并暂关「无线局域网助理」 |
| iOS 点「一键加入热点」直接跳系统设置 | 当前签名不含 `HotspotConfiguration` 权限（免费自签属正常现象） | 密码已自动复制，手动连 `DIRECT-xxxx` 后切回 App 点 **「实测连通」** |
| iOS 提示无法连接 `192.168.1.1` | 拒绝了「本地网络」权限，或未成功连入仪表网段 | 到「设置 → FLOW Flasher」开启「本地网络」权限并确认已连 `DIRECT-xxxx` |
| 主题推送后不显示，仍是原厂 | 仅推了 `drg_live.bin` 没推槽位 3 精简包 | 先推 `dragon_moon.ftpk`（槽位 3），再推 `drg_live.bin`（安卓可用「一键装齐」） |
| 提示剩余空间不足 | 仪表 `/data` 存了其他主题包 | 进仪表「设置 → 切换主题」删除多余主题后重新探测 |
| 报错码 `11` / `12` / `13` / `14` | `drg_live.bin` 校验 / 刷盘 / `DLV3` 索引 / `rename` 异常 | 靠近仪表切换 `STANDARD`/`SAFE` 重试，必要时重启仪表或导出日志排查 |
| 启动后云更新显示暂未连上网络 | 手机正在连仪表热点（无互联网）或网络受限 | 断开仪表热点恢复外网后再点顶部「检查更新」 |

---

## 五、发布文件与 SHA-256 校验

| 文件 | 大小（Bytes） | SHA-256 | 所在位置 |
| --- | ---: | --- | --- |
| `FLOW-TFT-Flasher-1.4.35-bundled.apk` | `59,988,345` | `82aa23f5966fb5498b232eaa45bb4337a209283635c4d6fc7be8a0269f58bc4e` | Release（Android） |
| `FLOW-TFT-Flasher-1.4.35-unsigned.ipa` | `13,985,440` | `b54e05dbc87300591b04af7e08bbfc18508737cdb4ff8f7ff1f30634bb2b9d58` | Release（iOS 未签名） |
| `FLOW-TFT-Flasher-1.4.35-adhoc.ipa` | `13,998,173` | `465d5626788aa689d3dfbdb602782a6dfaaaecff5e54d0e077e83826f66bc249` | Release（iOS 通用 Ad-hoc） |
| `FLOW-TFT-Flasher-1.4.35-adhoc-hotspot.ipa` | `13,998,514` | `366f32ab930accbd2334172861276e75bb62d5f7f38238624759c04d17dfa1c1` | Release（iOS 含热点权限） |
| `Ninebot_TFT_025F_FLOW15_DRG_60HZ_V32.bin` | `4,213,864` | `5e8c784f930e1645cb216636396d183fba911584eb573fb278d0e63bb947f779` | Release（APK / IPA 已内置） |
| `dragon_moon.ftpk` | `731,677` | `df66c2c87d74e05376f917872526b4649927de9a9dbb4ae96d0050474a1f9f7e` | `themes/` & Release（已内置） |
| `drg_live.bin` | `6,604,188` | `61174a62cf95954a580551a85220813449582d70723d957b38afe5f58fea2ee0` | Release（APK / IPA 已内置） |
| `ktm_track.ftpk` | `131,195` | `be80f96f1149e29a1d2573f501df4041cfd828c187dc41ddc8ada9ae5b92033c` | Release（APK / IPA 已内置） |
| `gundam.ftpk` | `581,404` | `8d8938b07cbd46f08d38ff4cd6d054e9d3d639750cd0391f77f5aba7b8861295` | Release（APK / IPA 已内置） |
| `eva02.ftpk` | `613,214` | `c5bf8e6f13b1bc39c50d7c803eda768284a8f358711c8857045a1335c133d66d` | Release（APK / IPA 已内置） |
| `chiikawa_day.ftpk` | `749,393` | `73fdd575d4e142a751b8a7bfd345ebe0437c7c64da544bbe328a6208d1c22a93` | Release（APK / IPA 已内置） |
| `chiikawa_night.ftpk` | `761,848` | `0232484a532928566a5b8b511bb341a293f8e28e37adf9ebc34eddc7da5a1cda` | Release（APK / IPA 已内置） |
| `SHA256SUMS.txt` | `1,088` | `f34778b763651d0a6a706fcd384fef3cee9cad2c50a7a81cbe4a94e10396f753` | Release（以上全部 12 项校验清单） |

> 本公开归档**不包含源代码**，所有二进制成品统一挂在 GitHub Releases。

---

## 六、更新记录

### `v1.4.35`（热修版，2026-12-27 · Android & iOS 双端同步）
- **修复 `v1.4.34` 内置 `025F v32` 固件包校验报错**：修复因 ZIP 中央目录多算 128 字节偏移导致报 **「校验失败：ZIP 中央目录边界错误」** 的问题（内核 0 改动，已通过安卓/苹果校验器实测）。
- **补齐内置 `025F` 固件单测**：构建测试流程新增调用编译产物 `FirmwareImage.validate()` 直接校验内置 `v32` 与 `025F` 原厂救砖包，防止后续回归。
- *请直接使用 `v1.4.35` 替代 `v1.4.34`。*

### `v1.4.34` + `60Hz v32`（`v32-pclk28-accel`，2026-12-27 · Android & iOS 双端同步）
- **真 60Hz 丝滑 UI（`pclk=28`）+ 30fps 实况壁纸**：UI 刷新提升至 60Hz，保留原版 90 帧 30fps `drg_live.bin` 实况叠加层。
- **全屏加速光效**：含顶部时间栏在内的全屏加速光效与同步红色脉冲闪烁。
- **开机与流畅度修复**：修复部分车型开机卡顿与偶发掉帧（首帧异步解码 + 取消主线程同步读 Flash 降级 + 降低总线争抢）。
- **胎压显示**：主界面底部新增前/后胎压实时显示（`F/R BAR`，低压或故障标红）。
- **安全性说明**：纯 UI 核改动，`nuttx_ota` / `nuttx_ap` / `nuttx_a7` 与官方 `025F` 原厂包逐字节一致。
- **双端同步打包**：Android `FLOW-TFT-Flasher-1.4.34-bundled.apk` 与 iOS 3 版 `.ipa`（`unsigned` / `adhoc` / `adhoc-hotspot`）均已内置 `v32` 固件，旧版 FLOW15 可直接覆盖升级，无需回退原厂或重推主题。

### `v1.4.33`（2026-12-26 · 仅更新安卓 App，固件保持 `drg-full-12` 冻结）
- **3 页签简洁分页 UI**：拆分为「连接与刷入」「主题管理」「内存管理」3 个独立页签，旧版 `025C` 历史固件默认折叠，降低误选与首屏复杂度。
- **独立「内存管理」页**：免更新固件实时查看 `/data` 空间与 `/data/flow_themes` 内容，支持逐项删除主题以及一键清理固件残留/恢复原厂。
- **九号车型自动识别与杂项蓝牙过滤**：默认识别九号车型蓝牙特征并过滤周围无关蓝牙设备，减少选错概率。
- **已保存车辆一键直连**：车辆信息本地保存并支持自定义备注名，下次打开首页即可一键直连。
- **修复 Wi-Fi OTA 极速模式偶发中断**：针对 `WRITE status=3` 序号失步自动回退序号、关闭合并并降速续传。
- *说明：本次仅升级安卓端 App，固件（`Ninebot_TFT_025F_FLOW15_DRG_FULL_12.bin`）、全部 6 个主题包、`drg_live.bin` 与 iOS 端（`v1.4.32`）均保持冻结未更新。*

### `v1.4.32` + `drg-full-12`（2026-12-25）
- **内置「动态主题 5 步操作引导」与完整离线教程（Android & iOS 双端）**：实时识别认证/热点/引擎版本/槽位 3 精简包/实况包/`/data` 剩余空间，高亮当前待办并提供一键跳转/执行（低空间预警、缺槽位 3 补推提醒）；内置 6 章节图文说明与报错速查。
- **修复部分手机蓝牙连接后 1～2 秒直接断开（Android & iOS 双端）**：停止扫描/建链/MTU/通知间增加稳定间隔、Android 切用 `MTU=247`（带超时兜底）及 API 33+ 非弃用 GATT 读写回调、日志输出精确 HCI `status` 与阶段耗时；若在 `0x5D` 预检阶段闪断，0.8s 后自动重连并直发 `0x5C` 配对兼容重试一次（不自动重试任何固件刷写）；iOS 扫描补充识别 14 位字母数字 SN 广播名。

### `v1.4.31` + `drg-full-12`（2026-12-25）
- **新增苹果 iOS 原生 SwiftUI 客户端（公测版）**：同步上架 `unsigned.ipa` / `adhoc.ipa` / `adhoc-hotspot.ipa`，内置 `drg-full-12` 与全部 6 主题 + `drg_live.bin`，支持 Keychain 免按键密钥保存、POSIX BSD Socket 直连、自动/手动加入热点、逐包 CRC32（`OP_DATA2`）推包及本地 `.bin`/`.ftpk` 导入。
- **彻底修复区块黑屏与闪屏**：`scanout.inc` 缓存同步由误丢弃脏像素的 `DCIMVAC`（`up_invalidate_dcache`）改为 **`up_clean_dcache`（`DCCMVAC`/`DCCSW` + `dsb sy`）** 并移除全屏 `INT_LOCK`；`drg_live` 全量缓冲及底图迁入 Main SRAM、等待开机 `fbmem` 释放后启动，新增 90 帧逐帧 CRC32、双遍跨度校验与连续失败自动回退精简包；充电直刷补 `invalidate(1×1)`。

### `v1.4.30` + `drg-full-11`（2026-12-25）
- 实况推送升级逐包 IEEE CRC32（`OP_DATA2`）、Main SRAM 64B 对齐 `8 KB` 批量写入及写前后防篡改校验（错误码 `15`），解决 `0x3824C642` CRC 失败并大幅减少 `rpmsgfs` 调用。
- 补全充电页叠加弹窗保护（`hub_chg_overlay_active`）与空脏矩形回切全屏重绘。

### `v1.4.29` + `drg-full-10`（2026-12-25）
- 新增 App 云更新检查（启动自动检查 + 顶部手动按钮 + 弹窗显示完整更新内容、SHA-256 与忽略版本选项）。
- `drg-full-10`（`v3.7.0`）修复黑块/马赛克、3 位数速度遮挡、导航花屏与箭头锯齿、`柔和`/`极暗` 亮度不均、音乐「频」字显示，并解锁 App 全部 6 个主题（新增 KTM 赛道 Big 2.2）。

### `v1.4.27` + `drg-full-5`（2026-12-25）
- 公开首发通用脱敏版：移除个人车辆信息、修复充电页 PSRAM 崩溃、加固 `drg_live.bin` 提交与错误码 `11`～`14`。

---

## 七、验证边界说明

- **Android / 固件已完成**：主机 192 项核心与回环测试及全部静态检查 PASS（含云更新、3 页签 UI、车辆保存、蓝牙过滤、内存管理与 `status=3` 恢复检查）、APK 签名/`zipalign` 校验、QEMU 全 6 主题骑行态与充放电回切验证（`0` 崩溃）。
- **iOS 已完成**：`FlowFlasherCore` 9 项 XCTest 单元测试（Encryption2/TEA/CRC32/FTPK/OTA/OP_DATA2/云更新）、XcodeGen + `iphoneos arm64` Release 编译、签名与 8 项内置资源封包校验。
- **待实车反馈**：QEMU 不含真实 Wi-Fi / `usrsock_rpmsg` 驱动、看门狗复位与部分车型物理叠加层；**iPhone 真机 BLE / Wi-Fi 热点加入与实车刷入尚未完成实测**，欢迎反馈日志协助完善。

---

## 八、版权声明与免责声明

1. **版权限制（All Rights Reserved）**：Copyright © 2026 本项目版权所有。本项目公开发布内容**仅允许个人非商业免费下载与自用**；未经书面许可，**严禁**对原创 `FLOW15` 引擎定制功能、主题包、`drg_live.bin` 及 `FLOW / TFT` 工具界面/协议进行**二次修改、反编译、拆包提取、衍生创作、二次搬运分发或任何形式的倒卖/商业盈利**（详见 [LICENSE](LICENSE)）。
2. **第三方与开源声明**：刷写工具 BLE / Encryption2 相关组件源自 MIT 协议开源项目 **NinebotDebug 2.6.8**，保留其原始 MIT 许可（详见 [LICENSE-NinebotDebug](LICENSE-NinebotDebug)）。
3. **免责声明**：本项目与九号公司（Segway-Ninebot）及其关联企业无任何隶属、合作或授权关系；固件与主题刷写存在风险，请在充分理解步骤并自行承担全部风险的前提下操作。
