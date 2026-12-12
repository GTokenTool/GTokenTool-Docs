---
description: Ton 一键发币流程拆解
---

# Ton链一键发币教程

**[打开工具](https://ton.gtokentool.com/create)** <!-- tool-cta -->

**Ton 一键发币工具**是专为项目方及开发者打造的高效资产发行利器，旨在助力用户在 Ton 链上极速创建个性化代币。该工具凭借**零代码门槛、极速链上确认及高度安全合规**等特点，支持自定义代币参数并一键部署合约。

在 GTokenTool TON 站填写代币名称、简称、精度、初始铸造数量、简介和 Logo，连接钱包签署部署交易，即可在 TON 上发行 Jetton 代币，不需要编写代码。

## 视频教程

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## 准备事项

1. Tonkeeper 钱包（[Tonkeeper钱包安装教程](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）。
2. 平台服务费为 **5 TON**；链上 Gas 另付，以钱包确认页显示的金额为准。钱包里需要准备 5 TON 服务费，再留一点 Gas。
3. 代币 Logo：图片不超过 1M，建议 256×256、透明背景的 PNG；也可以直接使用图片链接。
4. 代币信息：全称、简称、精度（默认 9）、初始铸造数量、简介（选填）。
5. 默认使用 TON 主网；测试网在网址后加 `?testnet`。

## 操作步骤

### 1. 连接钱包

打开发币页面 [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create)，点击右上角「连接钱包」。

在弹出的窗口选择 **Wallets**，再选择 **Tonkeeper**，回到钱包里确认连接。

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>点击右上角「连接钱包」</p></figcaption></figure>

### 2. 填写代币信息

**Logo：** 点击「上传图片」选择本地图片（最大 1M），也可以把图片链接直接粘贴到输入框。建议使用 256×256、透明背景的 PNG。

**代币全称：** 代币的名称，例如 `GToken 教程示例`，允许带空格，通常 1–3 个单词。

**代币简称：** 钱包余额里显示的符号，例如 `GTD`，通常 3–5 个大写字母。

**代币精度：** 小数位数，默认 9 位，这也是 TON 的默认精度。

**创建的代币数量：** 部署时一次性铸造并发送到创建钱包的初始代币数量，支持小数。

**简介：** 选填，一句话介绍项目。

<figure><img src="../.gitbook/assets/ton-create-form-2026-12.png" alt=""><figcaption><p>填写代币信息</p></figcaption></figure>

### 3. 核对费用并部署

页面底部「费用明细」会列出平台服务费 **5 TON**，链上 Gas 以钱包确认页显示的金额为准。

确认信息无误后点击「部署」，在 Tonkeeper 中确认交易并支付费用，等待上链完成。（钱包弹窗标题可能显示为 Keeper，是同一个钱包；还没连接钱包时，按钮会显示为「连接钱包」，连接成功后才会变成「部署」。）

<figure><img src="../.gitbook/assets/ton3.png" alt=""><figcaption><p>在钱包里确认交易</p></figcaption></figure>

### 4. 部署完成后

部署成功后会自动跳转到代币详情页，可以在那里查看合约地址、持有人和代币信息。

* 需要增发、修改名称/简称/简介，或放弃管理员权限，可以在「管理代币」里操作。
* 新代币不会自动出现在 Tonkeeper 的资产列表里，可以在钱包的「代币设置」中手动打开显示。

## 结果与注意事项

* 页面跳转到代币详情页，并且能在 TON 区块浏览器查到合约地址，即表示部署完成。
* 平台服务费 5 TON，链上 Gas 另付；具体金额以钱包确认页为准。
* 创建钱包是代币管理员，可以修改名称、简称、简介和 Logo，也可以增发；确认不再修改后，可以放弃管理员权限（平台服务费 2 TON，另付 Gas，操作不可逆）。

## 常见问题

### Q: 错误提示 503 是什么意思？

**A:** 网络连接不稳定，刷新页面后重试。

### Q: 为什么我在 Tonkeeper 钱包里没有看到代币？

**A:** 先确认钱包地址是否正确 —— TON 地址有多个版本，要切换到实际发币用的那个地址；再看钱包的「代币设置」里有没有把该代币打开显示。

### Q: 发币钱包需要准备多少 TON？

**A:** 平台服务费 5 TON，链上 Gas 另付。钱包里需要准备 5 TON 服务费，再留一点 Gas。

### Q: 代币名称、简称有字数限制吗？

**A:** 按页面提示填写即可：全称通常 1–3 个单词，简称通常 3–5 个大写字母。

### Q: 部署后还能改代币信息吗？

**A:** 可以。创建钱包是代币管理员，可以在「管理代币」里修改名称、简称、简介和 Logo，也可以增发；确认不再修改后，可以放弃管理员权限（平台服务费 2 TON，另付 Gas，操作不可逆）。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
