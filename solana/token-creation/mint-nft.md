---
description: 在 Solana 上创建 NFT：选择 NFT 模式，上传图片、填写名称与描述，并设置权限。
---

# Solana NFT创建教程

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/createToken)** <!-- tool-cta -->

GTokenTool 的 NFT 创建功能用于在 Solana 上铸造 NFT（非同质化代币）：上传图片，填写名称、简称和描述，确认后即可生成一个链上唯一的数字藏品。工具符合 Metaplex 官方标准，不需要了解协议细节或编写代码。

适合数字艺术家发布作品、项目方制作 NFT 门票或会员卡，以及普通用户铸造自己的链上纪念品。如需按界面逐步截图的版本，可参考 [如何在Solana上创建NFT](solana-mint-nft.md)。

## 视频教程

{% embed url="https://youtu.be/6ZC8B5t1Qb8?si=qwP-sdUb3izH-Psy" %}

## 准备事项

1. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 平台服务费为 0.05 SOL。加上账户租金、网络费等杂项后，钱包实际要准备的会多于 0.05 SOL，可能需要约 0.07 SOL，具体以页面提交前显示为准。
3. 准备好翻墙软件（VPN/加速器），保证网络通畅。
4. NFT 图片（作为 Logo 上传）和相关信息。
5. 在手机上操作时，请使用 Phantom 钱包或欧易 Web3 钱包，不要使用 TP 钱包：TP 钱包无法上传 Logo。

## 操作步骤

### 1. 连接幻影钱包

打开发币页面：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

点击“连接钱包”，在钱包中确认连接，并在网络节点中选择 **Main**（主网）。下图使用测试网演示，实际创建请选择 Main。

<figure><img src="../../.gitbook/assets/image (386).png" alt=""><figcaption><p>连接钱包并选择主网</p></figcaption></figure>

### 2. 选择 NFT 模式，填写 NFT 信息

在“代币模式”中选择“NFT”，页面会切换为 NFT 的填写项。上传 NFT 图片后，填写以下信息：

<figure><img src="../../.gitbook/assets/image (392).png" alt=""><figcaption><p>选择NFT模式</p></figcaption></figure>

**NFT全称**：NFT 的名称，最多 32 个字符。

**NFT简称**：NFT 的简称，最多 10 个字符。

**NFT描述**：对这个 NFT 的介绍。

### 3. 添加联系方式（选填）

如需展示项目的社交链接，打开“`添加联系方式`”开关，填写需要的项目即可。

<figure><img src="../../.gitbook/assets/image (402).png" alt=""><figcaption><p>添加联系方式</p></figcaption></figure>

**官网**：项目官网链接。

**电报**：Telegram 链接。

**推特**：Twitter（X）链接。

**Discord**：Discord 链接。

### 4. 设置高级选项（选填）

打开高级选项后，可以决定创建时是否放弃以下权限：

<figure><img src="../../.gitbook/assets/image (416).png" alt=""><figcaption><p>权限设置</p></figcaption></figure>

* **放弃更新权限**：放弃后将无法再修改 NFT 的元数据（名称、简称、图片等）。
* **放弃冻结权限**：放弃后将无法冻结持有者钱包中的代币。
* **放弃增发权限**：放弃后将无法再铸造更多供应量。

### 5. 点击“Confirm”，创建 NFT

核对所有信息后，点击“`Confirm`”按钮。钱包会弹出交易确认，在钱包中点击“`Confirm`”支付费用，即可完成创建。

<figure><img src="../../.gitbook/assets/image (436).png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

### 6. 查看 NFT 信息

创建成功后，页面会显示 NFT 的代币合约地址，可以点击复制。

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>合约地址显示</p></figcaption></figure>

之后可以进入“`管理代币`”，在 NFT 列表中找到刚创建的 NFT 进行后续管理；也可以在页面上方的搜索框中输入合约地址直接查找。你还可以在 Solana 区块链浏览器 [https://solscan.io](https://solscan.io) 中搜索地址查看信息。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>区块链浏览器代币信息显示</p></figcaption></figure>

## 结果与注意事项

* 页面显示合约地址、并能在“管理代币”的 NFT 列表或 Solscan 中找到它，即表示创建完成。
* 放弃权限后无法恢复，请在创建前想清楚。

## 常见问题

### Q: Solana 上创建 NFT 需要合约开源吗？

**A:** 不需要。Solana 上的代币是通过官方已发布的合约创建出来的账户，所有 SPL 代币用的都是同一个合约。

### Q: 为什么创建之后钱包显示未知代币，或不显示图片？

**A:** Phantom 钱包的信息有时会延迟，需要一段时间才能显示 Logo 和名称。可以先在 Solana 浏览器中搜索合约地址查看。

### Q: 上传图片需要收费吗？

**A:** 不需要。平台使用 IPFS 存储，上传免费。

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
