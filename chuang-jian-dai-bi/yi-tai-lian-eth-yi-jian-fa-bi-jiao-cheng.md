---
description: 以太链 ETH 一键发币完整步骤
---

# 以太坊 ETH（ERC20）一键发币教程

以太坊（Ethereum，简称 ETH）是一个开源的、基于区块链技术的去中心化平台，由 Vitalik Buterin 等人于2015年推出。它不仅支持加密货币（ETH币）的交易，还允许开发者构建和运行 智能合约（Smart Contracts） 和 去中心化应用（DApps），是区块链2.0时代的代表项目之一。

ERC-20 是以太坊上最通用的代币标准，2015 年由 Fabian Vogelsteller 提出，规定了代币转账、授权等基础接口。在以太坊上一键发币，生成的就是标准 ERC-20 合约，主流钱包、DEX 和区块浏览器都能直接识别。

## 以太链ETH一键发币教程流程

提示：请先安装小狐狸钱包插件，教程：[https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### **(1) 打开发币页并选择 Ethereum**打开 Ethereum 发币页：[https://www.gtokentool.com/tokenfactory?chainId=1](https://www.gtokentool.com/tokenfactory?chainId=1)。也可先打开 [https://www.gtokentool.com/tokenfactory](https://www.gtokentool.com/tokenfactory)，再在右上角网络选择里点选「Ethereum」。可从左侧导航的「发币」进入，页面标题为「一键发币（创建代币）」。

右上角语言显示为「中文」，网络显示为「Ethereum」（中文界面里的网络名称是 Ethereum，不是「以太坊」或「ETH」）。点击右上角「连接钱包」，按提示连接钱包。弹窗中可见 WalletConnect、Coinbase Wallet、Safe，以及标为「未安装」的 Injected；也提供只读浏览。已安装小狐狸等浏览器插件时，可通过 Injected 连接。不要把未安装插件时的弹窗理解成一定会出现小狐狸选项。

未连接钱包时，底部「部署」区域的按钮是「请先连接钱包」，状态为「待操作」，此时不能部署。连接后，「所有者地址」会自动填入当前钱包地址。

<figure><img src="../.gitbook/assets/select-ethereum.png" alt="在右上角网络列表中选择 Ethereum，当前项旁标有「当前」"><figcaption><p>在右上角选择网络「Ethereum」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/page-overview-filled (1).png" alt="现行 Ethereum 发币页，已填写 G TOKEN 示例，尚未连接钱包"><figcaption><p>发币页：语言为「中文」，网络为「Ethereum」，已填写 G TOKEN 示例，尚未连接钱包</p></figcaption></figure>

<figure><img src="../.gitbook/assets/wallet-connect-modal.png" alt="连接钱包弹窗：WalletConnect、Coinbase Wallet、Safe，Injected 标为未安装，以及只读浏览"><figcaption><p>点击「连接钱包」后出现的连接弹窗</p></figcaption></figure>

### **(2) 选择标准代币并填写信息**在「选择代币类型」中点击「标准代币」。类型是一排选项，不是下拉框。现行可选类型为：标准代币、黑洞分红、营销回流代币、持币分红、加池（LP 分红代币）、持币生息（复利）代币、NFT 分红 + LP 分红。本教程只讲在 Ethereum 上创建标准代币。

在「基础信息」中填写（本例为 “G TOKEN”）：

* \*\*代币名称：\*\*G TOKEN
* \*\*代币符号：\*\*GT
* \*\*精度：\*\*18（可填 0 到 18）
* \*\*发行总量：\*\*1000000
* \*\*所有者地址：\*\*连接钱包后自动填入当前地址，也可按需修改

「合约地址」在部署前就会显示一个默认地址。如需更好记的地址，可展开「想要靓号地址？」进行扫描。扫描在本地完成，不消耗 Gas。

类型旁会显示「部署费用： 0.02 ETH」（标准代币）。部署卡片中的说明为：

> 本次平台部署服务费 **0.02 ETH**。钱包网络手续费另计，最终费用以签名时为准。

页面汇总为「Ethereum · 0.02 ETH / 次（按代币类型）」。查看明细：标准代币 0.02 ETH；黑洞分红 0.02 ETH，另加 0.25% 交易额；营销回流代币 0.02 ETH；持币分红 0.02 ETH；加池（LP 分红代币） 0.02 ETH；持币生息（复利）代币 0.02 ETH；NFT 分红 + LP 分红 0.02 ETH。请以页面实时显示为准。

页面副标题里可能仍会出现「查看 BNB Chain 发币指南」，本教程只讲 Ethereum。

<figure><img src="../.gitbook/assets/form-filled-stack.png" alt="已填写 G TOKEN / GT 示例的代币信息、部署费用与请先连接钱包"><figcaption><p>填写代币信息</p></figcaption></figure>

<figure><img src="../.gitbook/assets/fee-details.png" alt="服务费明细：Ethereum · 0.02 ETH / 次，各类型均为 0.02 ETH"><figcaption><p>费用明细：Ethereum · 0.02 ETH / 次（按代币类型）</p></figcaption></figure>

### **(3) 完成**未连接钱包时，不要寻找「创建」或「确认创建」按钮。连接钱包并核对上述信息后，在「部署」区域按页面提示完成部署，并在钱包中确认交易、支付网络手续费（Gas）。平台部署服务费按上面的说明收取，网络手续费另计。

（注：因为每个用户网络速度不同，支付gas费用时可能会延迟1、2秒，属正常现象。）

## 常见问题 FAQ

### Q: 代币小数位填多少合适？

**A:** 通用默认 **18 位**，全网 DEX、钱包、交易所全部兼容；不建议修改为 6/9 位，容易导致交易、添加流动性出错。

### Q: 代币总量怎么设置？

**A:** 无固定限制，常用：1 万亿 / 100 万亿 / 10 亿；总量一旦部署**不可随意修改**，填写前确认好。

### Q: 可以预留团队币、销毁部分初始代币吗？

**A:** 可以。部署后可手动转账销毁、锁定团队份额；也可部署时直接写入销毁地址，减少流通量。

### Q: 创建完代币怎么导入钱包？

**A:** 复制代币合约地址，在 TP、小狐狸、Bitget 钱包内**自定义添加代币**，在 Ethereum 网络下粘贴地址即可自动识别余额。

### 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
