# AirCard-iOS 中文版

<p align="center">
  <img src="ios-app/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="AirCard-iOS 图标" style="border-radius: 28px; box-shadow: 0 8px 24px rgba(0,0,0,0.18);" />
</p>

<p align="center">
  在 iOS 27+ 上直接定制 Apple 钱包卡面、锁屏密码盘主题与 PosterBoard 壁纸。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/平台-iOS%2027+-blue?style=flat-square&logo=apple" alt="平台" />
  <img src="https://img.shields.io/badge/Swift-5.0-orange?style=flat-square&logo=swift" alt="Swift" />
  <img src="https://img.shields.io/badge/Rust-FFI%20核心-red?style=flat-square&logo=rust" alt="Rust" />
  <img src="https://img.shields.io/badge/界面语言-简体中文-brightgreen?style=flat-square" alt="简体中文" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License" />
  <a href="https://www.paypal.com/donate/?hosted_button_id=98QRTC2HFRA4Y"><img src="https://img.shields.io/badge/Donate-PayPal-00457C?style=flat-square&logo=paypal" alt="Donate with PayPal" /></a>
</p>

## 关于本仓库

本仓库是 [Mak5er/AirCard-iOS](https://github.com/Mak5er/AirCard-iOS) 的**简体中文汉化版**，由 SheldonJoO 维护。

- 已完成 App 内所有界面文案、提示信息、日志输出与代码注释的简体中文翻译；
- 已完成 `README` 的中文化，英文原版保留在 [README_EN.md](README_EN.md)；
- **未改动任何功能逻辑**：漏洞利用流程、文件路径、Bundle ID、配对服务名等均与原版保持一致，仅替换展示用文本；
- 应用显示名仍为 `AirCard-iOS`——它会作为 Bonjour 配对服务名出现在「设置 › 隐私与安全性 › 开发者模式 › 与 AirCard-iOS 配对」中，改名会导致系统配对入口对不上。

> 若你希望跟进上游更新，请以原项目为准；本仓库不修改核心功能，方便对照合并。

## 项目简介

AirCard-iOS 可在**不越狱**的情况下，直接在本机定制 Apple 钱包卡片图案、锁屏密码拨号盘主题以及锁屏壁纸。

App 通过 LocalDevVPN 提供的本地回环隧道（`10.7.0.1` 或 `127.0.0.1`）与系统内部服务通信，文件读写则由 Rust 编写的 `AirliftFFI` 库完成，它对接的是系统的 AirTraffic 服务。

> **兼容性说明**：当前版本要求 **iOS 27.0 及以上（iOS 27+）**。

## 功能特性

### Apple 钱包卡面
- 将自定义卡面写入 Passbook 缓存目录（`cardBackgroundCombined@3x.png`、`@2x.png`，以及 Suica 等交通卡使用的 `cardBackgroundCombined.pdf`）。
- 清除正面图与缩略图缓存，打开「钱包」时立即生效。
- 呼出 Apple Pay 时实时识别卡片标识符。
- 支持为单张卡片应用图案，也可批量刷入所有已识别的卡片。

### 密码盘主题
- 拨号盘实时预览，支持手势平移与缩放取景。
- 支持整张海报铺满十个按键，或单独切割每个圆形按键。
- 作用于系统拨号盘缓存目录（`TelephonyUI-10`）。
- 提供本地化数字副标题选项，包括乌克兰语与俄语西里尔字母版式。
- 支持以 `.passthm` 文件导入、导出主题。

### PosterBoard 壁纸（.tendies）
- 可直接从「文件」App 导入并解包 `.tendies` 壁纸压缩包。
- 自动检测 PosterBoard 壁纸容器与当前生效的描述项 UUID。
- 将壁纸配置与素材注入 PosterBoard 存储目录。
- 刷入后自动触发 NeoSpring 注销，无需重启 iPhone 即可应用壁纸。

### 配对方式
- **导入配对文件**：支持来自 **SideStore**、**LiveContainer**、**iLoader**、**AltStore**、**Jitterbug** 或从 Mac/PC 导出的配对文件（`.mobiledevicepairing`、`.plist`、`.mobilepair`）。
- **本机配对（iOS 27+）**：通过 Bonjour 在本地广播服务，让这台 iPhone 通过「设置 › 隐私与安全性 › 开发者模式 › 与 AirCard-iOS 配对」与自身完成配对。
- **安全解绑**：可随时删除当前生效的配对文件，以便重新配对或更换配对凭据。

## 前置条件

1. **iOS 27+**（用于在「设置」中本机配对），或在使用导入的配对文件时**任意受支持的 iOS 版本**（例如来自 SideStore / iLoader）。
2. **LocalDevVPN / WireGuard**：需以回环模式运行（`10.7.0.1` 或 `127.0.0.1`），使本地连接能够访问设备内部服务。
3. **配对记录**：完成本机配对，或准备一个已导入的配对文件。

## 配对设置指南

AirCard-iOS 需要一份配对记录才能与设备的 lockdown 守护进程通信。请选择最适合你实际情况的方式：

### 方案 A：SideStore（推荐）
如果你的设备上已经在使用 SideStore，那么它已经创建好了一个有效的配对文件：
1. 打开 **AirCard-iOS**，进入**配对**标签页。
2. 点击 **导入配对文件…**。
3. 在「文件」选择器中，定位到：
   ```text
   我的 iPhone › SideStore › ALTPairingFile.mobiledevicepairing
   ```
4. 选择 `ALTPairingFile.mobiledevicepairing`。App 会立即载入该文件（显示「配对文件已载入 ✅」）。

### 方案 B：LiveContainer（内嵌 SideStore）
如果你在 LiveContainer 中运行 SideStore：
1. 打开 **AirCard-iOS** › **配对**标签页 › 点击 **导入配对文件…**。
2. In the Files document picker, navigate to:
   ```text
   我的 iPhone › LiveContainer › SideStore › Documents › ALTPairingFile.mobiledevicepairing
   ```
   *（视你的 LiveContainer 版本，也可以查看 `我的 iPhone › LiveContainer › Data › App › ... › SideStore › Documents`）*
3. 选择 `ALTPairingFile.mobiledevicepairing`。

### 方案 C：iLoader / Jitterbug / AltStore / 电脑
- **iLoader / Jitterbug**：在对应 App 中将配对文件（`<UDID>.mobiledevicepairing`）导出到「文件」App，然后在 AirCard-iOS 中导入。
- **Mac / PC**：使用 `jitterbugpair`、`pymobiledevice3` 生成配对记录，或直接从电脑上复制（macOS 位于 `/var/db/lockdown/<UDID>.plist`，Windows 位于 `%ProgramData%\Apple\Lockdown\<UDID>.plist`），再通过隔空投送等方式传到设备上，最后在 AirCard-iOS 中导入。
- **手动放置**：你也可以通过「文件」App 把任意 `.mobiledevicepairing` 或 `.plist` 直接放入 `我的 iPhone › AirCard-iOS`，它会出现在*「在文档中发现」*列表中，随时可用。

### 方案 D：本机配对（仅限 iOS 27+）
在运行 iOS 27 及以上的设备上：
1. 在**配对**标签页中，点击 **配对此 iPhone**。
2. 记下屏幕上显示的 6 位配对码。
3. 打开 **设置 › 隐私与安全性 › 开发者模式 › 与 AirCard-iOS 配对**。
4. 输入配对码以批准配对。AirCard-iOS 将完成握手并保存凭据。

## 安装

使用你惯用的侧载方式安装 `AirCard-iOS.ipa`：

- SideStore or AltStore
- TrollStore
- LiveContainer
- Xcode or iOS App Signer

## 从源码构建

### 环境要求
- macOS 14.0 及以上，且 Xcode 16 及以上
- XcodeGen（`brew install xcodegen`）
- Rust 工具链（仅在重新构建 `rust-core` 时需要）

### 构建 IPA
```bash
git clone https://github.com/mak5er/AirCard-iOS.git
cd AirCard-iOS
./build-ipa.sh
```

构建完成的安装包输出到 `build/AirCard-iOS.ipa`。

### 重新构建 Rust 框架
如需编译 `rust-core` 中的改动：
```bash
./build-ios.sh
```

## 仓库结构

```
AirCard-iOS/
├── ios-app/                   # SwiftUI 应用
│   ├── AirCardApp.swift       # App 入口与生命周期
│   ├── AppViewModel.swift     # 状态管理与漏洞利用编排
│   ├── ContentView.swift      # 主界面视图
│   ├── TendiesView.swift      # PosterBoard 壁纸视图
│   ├── TendiesEngine.swift    # Tendies 解包与注入逻辑
│   ├── RespringHelper.swift   # NeoSpring WebKit 注销实现
│   ├── Models.swift           # 图像切割、主题布局、归档打包
│   ├── PairingController.swift # Bonjour 主机与配对同步
│   ├── NetworkStatus.swift    # VPN 回环检测
│   ├── Utilities.swift        # 后台保活与辅助函数
│   ├── GrappaHelper.[h,m]     # ATC 协议辅助代码
│   ├── Info.plist             # Bundle 配置
│   └── Assets.xcassets/       # App 图标与图像集
├── AirliftFFI.xcframework/    # 已编译的 arm64 Rust 静态库与头文件
├── rust-core/                 # Rust 核心源码
├── project.yml                # XcodeGen 工程定义
├── build-ipa.sh               # IPA 构建脚本
├── build-ios.sh               # Rust 框架构建脚本
├── LICENSE                    # MIT 许可证
└── README.md                  # 项目文档
```

## 致谢

- **[@mak5er](https://github.com/mak5er)**：主导开发者，负责界面、密码盘主题、Tendies 引擎与本机配对。
- **[@merybist](https://github.com/merybist)**：最初的基础移植。
- **[AirLift](https://github.com/0xjohnnydev/airlift)**（作者 **[0xjohnny (@0xjohnnydev)](https://github.com/0xjohnnydev)**）：`AirliftFFI` 所依赖的 AirTraffic 与 ATAirlock 沙盒逃逸研究。
- **[NeoSpring](https://github.com/rooootdev/neospring)**：Swift 实现由 **[@skadz108](https://github.com/skadz108)** 与 **[@rooootdev](https://github.com/rooootdev)** 完成，WebKit GPU 进程注销技术来自 **[@neonmodder123](https://github.com/neonmodder123)**。
- 参考了 **AirCard** 项目的设计思路。

## 支持与捐赠

如果你想支持 **[@mak5er](https://github.com/mak5er)** 对 AirCard-iOS 的开发：

- **Twitter / X**：[@mak5er](https://x.com/mak5er)
- **GitHub**：[@mak5er](https://github.com/mak5er)
- **PayPal**：[通过 PayPal 捐赠（Maksym Reva）](https://www.paypal.com/donate/?hosted_button_id=98QRTC2HFRA4Y)
- **TON**：`UQBm9KPhtMw-XVVjirUoa09wzrlyWsbeZhKfefl1Uw-qNZ-r`
- **USDT (TRC20)**：`TDkDMCyjYxgvkWUnQiF5Erk2RyPQMT6G1n`
- **USDT / BNB (BEP20)**：`0x0954dc491c502849d04956ef74634aa5931a08e8`

## 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE)。
