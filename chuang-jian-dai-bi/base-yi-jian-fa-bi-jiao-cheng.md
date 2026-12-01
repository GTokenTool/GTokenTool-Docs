---
description: 全网最详细的Base一键发币教程
---

# Base一键发币教程

## 1、介绍 <a href="#id-1-jie-shao" id="id-1-jie-shao"></a>

Base链是由加密货币交易所Coinbase开发的以太坊二层（Layer 2）网络，基于Optimism的OP Stack技术构建。它旨在提供低成本、高效率的以太坊扩展解决方案，同时保持与以太坊主网的安全性和兼容性。

## 2、Base一键发币步骤 <a href="#id-2-cao-zuo-bu-zhou" id="id-2-cao-zuo-bu-zhou"></a>

提示：请先安装小狐狸钱包插件，教程：[https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### **(1) 打开发币页并选择 Base**

打开 Base 发币页：[https://www.gtokentool.com/tokenfactory?chainId=8453](https://www.gtokentool.com/tokenfactory?chainId=8453)。也可先打开 [https://www.gtokentool.com/tokenfactory](https://www.gtokentool.com/tokenfactory)，再在右上角网络选择里点选「Base」。可从左侧导航的「发币」进入，页面标题为「一键发币（创建代币）」。

右上角语言显示为「中文」，网络显示为「Base」。点击右上角「连接钱包」，按提示连接小狐狸等钱包。

未连接钱包时，底部「部署」区域的按钮是「请先连接钱包」，状态为「待操作」，此时不能部署。连接后，「所有者地址」会自动填入当前钱包地址。

<figure><img src="../.gitbook/assets/select-base.png" alt="在右上角网络列表中选择 Base"><figcaption><p>在右上角选择网络「Base」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/page-overview-filled.png" alt="现行 Base 发币页，已填写 G TOKEN 示例，尚未连接钱包"><figcaption><p>发币页：语言为「中文」，网络为「Base」，尚未连接钱包</p></figcaption></figure>

### **(2) 选择标准代币并填写信息**

在「选择代币类型」中点击「标准代币」。类型是一排选项，不是下拉框。现行可选类型为：标准代币、黑洞分红、营销回流代币、持币分红、加池（LP 分红代币）、持币生息（复利）代币、NFT 分红 + LP 分红。本教程只讲在 Base 上创建标准代币。

在「基础信息」中填写（本例为 “G TOKEN”）：

* **代币名称：** G TOKEN
* **代币符号：** GT
* **精度：** 18（可填 0 到 18）
* **发行总量：** 1000000
* **所有者地址：** 连接钱包后自动填入当前地址，也可按需修改

「合约地址」在部署前就会显示一个默认地址。如需更好记的地址，可展开「想要靓号地址？」进行扫描。扫描在本地完成，不消耗 Gas。

类型旁会显示「部署费用：0.02 ETH」（标准代币）。部署卡片中的说明为：

> 本次平台部署服务费 **0.02 ETH**。钱包网络手续费另计，最终费用以签名时为准。

页面汇总为「Base · 0.02–0.03 ETH / 次（按代币类型）」。查看明细：标准代币 0.02 ETH；黑洞分红 0.02 ETH，另加 0.25% 交易额；营销回流代币 0.02 ETH；持币分红 0.02 ETH；加池（LP 分红代币） 0.02 ETH；持币生息（复利）代币 0.03 ETH；NFT 分红 + LP 分红 0.02 ETH。请以页面实时显示为准。

页面副标题里可能仍会出现「查看 BNB Chain 发币指南」，本教程只讲 Base。

<figure><img src="../.gitbook/assets/form-stack-filled.png" alt="已填写 G TOKEN / GT 示例的代币信息、部署费用与请先连接钱包"><figcaption><p>填写代币信息</p></figcaption></figure>

### **(3) 完成**

未连接钱包时，不要寻找「创建」或「确认创建」按钮。连接钱包并核对上述信息后，在「部署」区域按页面提示完成部署，并在钱包中确认交易、支付网络手续费（Gas）。平台部署服务费按上面的说明收取，网络手续费另计。

（注：因为每个用户网络速度不同，支付gas费用时可能会延迟1、2秒，属正常现象。）

## ❓常见问题 FAQ

### Q: 什么是 Coinbase Base Chain，什么是 ERC20 代币？

**A:** Base是以太坊第 2 层 (L2) 链，它提供了一种安全、低成本、开发人员友好的链上构建方式。Base 是与 Optimism 合作在 OP Stack 上构建的 L2。Base 具有为去中心化应用提供支持所需的安全性和可扩展性。它利用以太坊的底层安全性以及 Coinbase 的最佳实践。ERC20 代表“以太坊征求意见 20”，它是用于在以太坊区块链上创建和实施代币的最常见代币标准。ERC20 代币是可互换的，这意味着每个代币都与另一个代币相同，并且可以轻松地以一对一的方式进行交换。

### Q: 如何使用 Base 上的代币生成器创建 ERC20 代币？

**A:** 您无需在 Base 链上编写自己的智能合约，只需使用 ERC20 代币生成器即可。它要求您拥有一个 web3 钱包（例如Coinbase Wallet）和足够的资金来支付代币创建费用。我们的代币生成器使创建 ERC20 代币的过程变得轻松而轻松。

GTokenTool 是一个代币生成器，只需连接到 Coinbase Base 链并定义各种参数（名称、符号、发行总量和其他可自定义功能）即可实现无缝代币创建。然后，代币生成器会为您生成智能合约代码。代币会自动部署到 Base 网络上，交易处理完成后，您的数字资产就会成功发行。

### 🤝 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **📚 官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **💻 开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> ⚠️ 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
