---
description: Sui Wallet（现名 Slush）钱包安装与使用：插件与手机端。
icon: circle-down
---

# Sui Wallet钱包安装使用教程

Sui Wallet 是 Sui 官方钱包，现已更名为 **Slush**，支持浏览器插件与手机 App。它可以管理 SUI 与各类 Sui 代币、连接 DApp，并支持在主网、测试网与开发网之间切换。

本文以官方插件与手机端为例演示安装流程。如果需要使用其他插件钱包，请注意 Suiet 已于 2026 年 11 月停止服务，不再推荐。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 使用 Chrome 或基于 Chromium 的浏览器，或在安卓设备上使用 Google Play。
2. 能正常访问 Chrome 应用商店或 Google Play 的网络环境。
3. 准备好离线方式备份助记词；密码用于解锁钱包，助记词用于恢复钱包，两者都要妥善保存。

## 操作步骤

### 1. 安装官方钱包插件

打开 Chrome 应用商店，搜索 `Sui Wallet` 或 `Slush`，选择官方版本并点击「添加至 Chrome」：

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

安装完成后，在浏览器右上角的扩展栏打开钱包：

<figure><img src="../.gitbook/assets/sui-wallet-welcome.png" alt="Slush 钱包欢迎页"><figcaption><p>Slush（原 Sui Wallet）欢迎页</p></figcaption></figure>

### 2. 创建或导入账户

点击 `Get started` 后，可以选择用手机号/邮箱登录，或点击 `Skip` 跳过，进入账户创建方式选择：

* **Social login**：使用 Google、Apple、Facebook 或 Twitch 登录
* **Passphrase**：创建或导入 12 词恢复短语（推荐，钱包由自己掌控）
* **Private key**：用私钥导入已有账户
* **Ledger**：连接硬件钱包

<figure><img src="../.gitbook/assets/sui-wallet-create-account.png" alt="选择账户创建方式"><figcaption><p>选择账户创建方式：社交登录 / 12 词短语 / 私钥 / Ledger</p></figcaption></figure>

### 3. 备份助记词并设置密码

选择 `Passphrase → Create`，钱包会生成 12 个单词的恢复短语。请按顺序抄写到离线位置，不要截图、不要发到聊天工具；确认保存后勾选 `I saved my passphrase`，点击 `Next`。

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="保存 12 词恢复短语"><figcaption><p>保存 12 词恢复短语（示意图，词已遮挡）</p></figcaption></figure>

随后设置钱包密码：密码用于解锁钱包与确认交易，不能代替助记词恢复钱包。

### 4. 钱包主界面

创建完成后进入钱包主页，左侧为 `Home / Earn / Activity / Apps / Profile`，左下角显示当前地址，点击复制图标即可复制完整地址。

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Slush 钱包主页"><figcaption><p>钱包主界面（示意图为 Devnet 环境）</p></figcaption></figure>

### 5. 切换网络（开发者）

点击左下角 `Profile` → `Network`，可以在 `Mainnet / Testnet / Devnet` 之间切换：

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="切换网络"><figcaption><p>Profile → Network 切换主网 / 测试网 / 开发网</p></figcaption></figure>

* 真实发币与交易请使用 `Mainnet`。
* 测试网/开发网的测试 SUI 可通过 Sui 官方水龙头获取：[https://faucet.sui.io/](https://faucet.sui.io/)。

### 6. 使用手机端

官方钱包已全面更名为 **Slush**（原名 Sui Wallet）：

* 安卓用户在 Google Play 搜索「Slush」下载；iOS 用户在 App Store 搜索「Slush」下载。
* 旧版 Sui Wallet 将于 **2026 年 2 月 17 日** 停止支持，请使用新版 Slush。
* 手机端的账户创建流程与插件一致：选择「Passphrase」创建或导入 12 词账户（也可用社交登录/私钥导入），保存助记词并设置密码。
* 开发者在「Profile → Network」切换主网 / 测试网 / 开发网；测试 SUI 通过 Sui 官方水龙头获取：[https://faucet.sui.io/](https://faucet.sui.io/)。

<figure><img src="../.gitbook/assets/sui-wallet-mobile-welcome.png" alt="Slush 移动端欢迎页"><figcaption><p>Slush 移动端：欢迎页</p></figcaption></figure>

<figure><img src="../.gitbook/assets/sui-wallet-mobile-create.png" alt="Slush 移动端创建账户"><figcaption><p>Slush 移动端：选择账户创建方式</p></figcaption></figure>

## 结果与注意事项

* 密码与助记词都要安全保存：密码用于解锁，助记词用于恢复，丢失后无法找回。
* 插件安装完成后，回到 GTokenTool 页面点击「连接钱包」，选择 Sui Wallet（Slush）即可连接。
* 测试网的 SUI 没有真实价值，主网发币与交易需要真实 SUI。
* 官方钱包已更名 Slush，安装时搜索 `Sui Wallet` 或 `Slush` 均可。
* 建议在可信设备上操作，不要在无痕窗口或公共电脑上创建钱包。

## 常见问题

### Q: Sui Wallet 和 Slush 是什么关系？

**A:** 同一个官方钱包，Slush 是新品牌名；插件与手机端均为同一团队维护。

### Q: Suiet 钱包还能用吗？

**A:** 不能。Suiet 已于 2026 年 11 月 14 日停止服务，Chrome 扩展已下线；请改用 Sui Wallet（Slush）或其他支持 Sui 的钱包。

### Q: 水龙头领的 SUI 能用吗？

**A:** 只能在 Testnet / Devnet 使用，没有真实价值；主网发币需要真实 SUI。

## 连接 GTokenTool

* **Telegram 社群**：[加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
