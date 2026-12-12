---
description: 按界面顺序逐步演示在 Solana 上创建 NFT：连接钱包、上传图片、填写信息、设置权限并确认。
hidden: true
---

# 如何在Solana上创建NFT

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/createToken)** <!-- tool-cta -->

本篇按创建页面的顺序，逐步说明如何用 GTokenTool 在 Solana 上创建一个 NFT：连接钱包、选择 NFT 模式、上传图片、填写信息、设置权限，最后确认创建。每一步都附有界面截图，适合第一次操作的用户对照使用。

这里介绍的与 [Solana NFT创建教程](mint-nft.md) 是同一个功能，那篇附有视频演示。

## 准备事项

1. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 平台服务费为 0.05 SOL。加上账户租金、网络费等杂项后，钱包实际要准备的会多于 0.05 SOL，具体以页面提交前显示为准。
3. 准备好翻墙软件（VPN/加速器），保证网络通畅。
4. NFT 图片（作为 Logo 上传）和相关信息。
5. 在手机上操作时，请使用 Phantom 钱包或欧易 Web3 钱包，不要使用 TP 钱包：TP 钱包无法上传 Logo。

## 操作步骤

### 1. 连接幻影钱包

打开发币页面：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)，点击“连接钱包”，并在网络节点中选择 **Main**（主网）。下图使用测试网演示，实际创建请选择 Main。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>点击连接钱包并选择网络</p></figcaption></figure>

点击“连接钱包”后会弹出钱包选择窗口，选择幻影钱包（Phantom）并在钱包中确认连接。钱包里需要有足够的 SOL，用于支付 0.05 SOL 服务费以及账户租金、网络费等杂项，具体金额以页面提交前显示为准。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>选择幻影钱包</p></figcaption></figure>

连接成功后，页面右上角会显示你的钱包地址。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>右上角显示钱包地址</p></figcaption></figure>

### 2. 选择 NFT 模式

点击“代币模式”下拉框，选择“NFT”。页面会切换为 NFT 的填写项。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>选择NFT模式</p></figcaption></figure>

### 3. 上传 NFT 图片

点击 Logo 区域，选择要作为 NFT 的图片。页面建议尺寸为 1000×1000 像素，支持 png、jpg、gif 格式。如果图片无法上传，请切换网络后再试。上传成功后，图片和文件名会显示在上传区域中。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>上传NFT图片</p></figcaption></figure>

### 4. 填写 NFT 信息

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>填写NFT信息</p></figcaption></figure>

**NFT全称**：NFT 的名称，最多 32 个字符。

**NFT简称**：NFT 的简称，最多 10 个字符。

**NFT描述**：对这个 NFT 的介绍。

### 5. 填写选填信息

以下内容都是选填，不需要的可以留空：

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>填写选填信息</p></figcaption></figure>

**官网**：项目官网链接。

**电报**：Telegram 链接。

**推特**：Twitter（X）链接。

**Discord**：Discord 链接。

**标签**：最多添加 5 个。输入标签内容后点击“添加”按钮即可添加，不合适的标签可以删除。

### 6. 设置高级选项（选填）

打开“高级选项”开关后，可以决定创建时是否放弃以下权限：

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>高级选项</p></figcaption></figure>

**放弃更新权限**：放弃后将无法再修改 NFT 的元数据（名称、简称、图片等）。

**放弃冻结权限**：放弃后将无法冻结持有者钱包中的代币。

### 7. 点击“确定”，完成创建

核对所有信息后，点击“确定”按钮，并在弹出的钱包窗口中确认支付。创建成功后，页面会弹出“创建代币成功”窗口，显示代币合约地址，可以点击复制。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>创建成功，显示合约地址</p></figcaption></figure>

## 结果与注意事项

* 弹窗显示“创建代币成功”和合约地址，即表示 NFT 已创建。可以在 Solana 区块链浏览器 [https://solscan.io](https://solscan.io) 中搜索该地址查看。
* 放弃权限后无法恢复，请在创建前想清楚。
* 钱包里暂时不显示图片或名称，通常是钱包信息更新有延迟，可以先在区块链浏览器中查看。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
