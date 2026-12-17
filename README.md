# 机场使用教程（小白版）

买了机场之后怎么用？三步：**下载代理工具 → 粘贴订阅链接 → 打开代理**。照着做就行，不用懂原理。

还没有机场的，可以先看这篇实测笔记选一家：[机场使用笔记](https://github.com/nigewen/vpn_airport-note)

## 先搞懂两个词

- **订阅链接**：在机场官网买完套餐后，官网会给你一串 `https://` 开头的链接。它相当于你的账号钥匙，粘贴到代理工具里，工具就知道你有哪些节点可用。**订阅链接不要发给任何人**，别人拿到就能用你的流量。
- **节点**：不同地区的服务器，比如「香港 01」「日本 02」。打开代理后选一个节点，你的网络就从那个地区出去。

## 第一步：下载代理工具（按你的设备任选一个）

下面的链接点击直接下载，是 2026-12-17 时各工具的最新版。以后出了新版，旧链接照样能下、能用；想下最新版，可已安装本文版本后自动更新。

### Windows 电脑

- **Clash Verge Rev**（推荐，中文界面）：[点击下载安装包](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.6.0/Clash.Verge_2.6.0_x64-setup.exe)（v2.6.0）
- **v2rayN**（备选，免安装，解压即用）：[点击下载](https://github.com/2dust/v2rayN/releases/download/7.25.6/v2rayN-windows-64.zip)（7.25.6）

下载后双击安装（v2rayN 是解压后运行 `v2rayN.exe`）。Windows 若弹出「已保护你的电脑」，点「更多信息 → 仍要运行」。

### Mac 电脑

- **Clash Verge Rev**：M 芯片 [点击下载](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.6.0/Clash.Verge_2.6.0_aarch64.dmg) / Intel 芯片 [点击下载](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.6.0/Clash.Verge_2.6.0_x64.dmg)（v2.6.0）

不知道自己是哪种芯片：点左上角苹果图标 →「关于本机」，「芯片」一栏写 Apple M 开头就是 M 芯片。下载后打开 dmg，把应用拖进「应用程序」文件夹。若提示「无法打开，因为无法验证开发者」，去「系统设置 → 隐私与安全性」里点「仍要打开」。

### 安卓手机

- **FlClash**（推荐）：[点击下载 APK](https://github.com/concord-net/FlClash/releases/download/v0.9.6/FlClash-0.9.6-android-arm64.apk)（v0.9.6）
- **Clash Mi**（Clash 内核，界面简单）：[点击下载 APK](https://github.com/KaringX/clashmi/releases/download/v1.0.34.2003/clashmi_1.0.34.2003_android_arm64-v8a.apk)（v1.0.34.2003）
- **Karing**（备选）：[点击下载 APK](https://github.com/KaringX/karing/releases/download/v1.2.28.3100/karing_1.2.28.3100_android_arm64-v8a.apk)

下载后点开安装。手机若提示「禁止安装未知应用」，按提示允许浏览器安装即可，这是工具官方发布的原包。

### iPhone / iPad

- **Clash Mi**（免费，Clash 内核）：[App Store 下载](https://apps.apple.com/us/app/clash-mi/id6744321968)
- **Karing**（免费）：[App Store 下载](https://apps.apple.com/us/app/karing/id6472431552)

注意：**国区 Apple ID 在 App Store 里搜不到任何代理工具**，需要用美区（或其他非国区）Apple ID 登录 App Store 才能下载。Shadowrocket（小火箭）也可以用，付费 2.99 美元，同样需要美区 ID。

## 第二步：把订阅链接粘贴进工具

先登录机场官网，复制你的订阅链接（一般在「仪表盘 / 我的订阅 / 一键订阅」里，复制 Clash 或通用订阅链接）。

### Clash Verge Rev（Windows / Mac）

1. 打开 Clash Verge，左边点「订阅」。
2. 把订阅链接粘贴到顶部的输入框，点「导入」。
3. 导入成功后会出现一张订阅卡片，**点一下选中它**（卡片高亮或打勾才算生效）。

### FlClash（安卓）

1. 打开 FlClash，底部点「配置」。
2. 点右下角 **+** 号，选通过 URL 添加配置。
3. 粘贴订阅链接，点确认，等它下载完成。
4. 回到配置列表，点一下刚导入的配置选中它。

### Karing（iPhone / 安卓）

1. 打开 Karing，点添加配置（**+** 号）。
2. 选「从 URL 添加」/ 订阅链接。
3. 粘贴订阅链接，保存。

### Clash Mi（安卓 / iPhone）

1. 打开 Clash Mi，点「配置」，再点右上角 **+** 号。
2. 选「从 URL 添加」，粘贴订阅链接，保存。
3. 回到配置列表，点一下刚导入的配置选中它。

### v2rayN（Windows 备选）

1. 运行 `v2rayN.exe`，顶部菜单「订阅分组」→「订阅分组设置」→「添加」。
2. 备注随便填，把订阅链接粘贴到 URL 一栏，确定。
3. 回主界面，「订阅分组」→「更新全部订阅」，等节点列表刷出来。

## 第三步：打开代理

### Clash Verge Rev（Windows / Mac）

1. 左边点「代理」，选一个节点（点节点名选中；不知道选哪个，先点测速，选数字小的）。
2. 左边点「首页」，打开「**系统代理**」开关。
3. 打开浏览器访问 google.com，能打开就是成功了。

模式保持默认的「规则」就行，不用改；「TUN 模式」先别开。不用时回首页关掉系统代理开关。

### FlClash（安卓）

1. 底部点「代理」，选一个节点。
2. 回到「仪表盘」，点中间的启动按钮。
3. 手机弹出 VPN 连接请求，点「允许」。
4. 状态栏出现 VPN 图标就是连上了，打开浏览器试试。不用时再点一次启动按钮关闭。

### Karing（iPhone / 安卓）

1. 选中导入的配置，打开连接开关。
2. 首次会请求添加 VPN 配置，点允许（可能要输锁屏密码）。
3. 选一个节点，打开浏览器验证。

### Clash Mi（安卓 / iPhone）

1. 回到首页，打开连接开关。
2. 首次会请求添加 VPN 配置，点允许（iPhone 可能要输锁屏密码）。
3. 点「代理」选一个节点，打开浏览器验证。

### v2rayN（Windows 备选）

1. 主界面点一行选中一个节点。
2. 底部「系统代理」下拉选「自动配置系统代理」。
3. 打开浏览器验证。不用时选「清除系统代理」。

## 常见问题

- **打开代理还是上不了网**：先换一个节点再试；还不行就点订阅卡片上的刷新/更新按钮，重新拉一次订阅；再不行去机场官网看套餐是不是过期或流量用完了。
- **某个节点连不上**：正常，节点会上下线，换一个就行。大面积连不上时，更新一下订阅。
- **代理开着，国内 App 变慢**：规则模式下国内流量本来是直连的，如果还是慢，先关掉代理再用国内 App，或者换个节点。
- **下载链接打不开**：GitHub 在国内有时直连不稳，换个网络或过一会儿再试；也可以让已经能用的朋友把安装包直接发给你。
- **订阅链接泄露了怎么办**：去机场官网重置订阅链接，旧的立刻失效，再把新链接重新导入工具。
