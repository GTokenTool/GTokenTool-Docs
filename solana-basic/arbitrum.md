---
description: 在 Arbitrum 的 Uniswap V3 添加流动性，设置费率、价格区间并确认仓位。
---

# Arbitrum 添加流动性教程

Arbitrum 是以太坊的 Layer 2，Gas 比主网低。Uniswap 在 Arbitrum 上部署的是 V3，这篇用 Uniswap V3 添加一个集中流动性仓位。

## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），并切换到 Arbitrum One。
2. 钱包里准备 ETH 支付 Arbitrum 上的 Gas，以及要加池的两种代币。
3. 确认交易对、费率档位和价格区间。
4. 带分红、转账税等机制的代币不要在 Uniswap V3 加池，改用 SushiSwap V2。

## 操作步骤

### 1. 连接钱包并打开 V3 资金池

打开 [Uniswap 兑换页](https://app.uniswap.org/swap?chain=arbitrum)，把钱包网络切到 Arbitrum，连接钱包，再打开 V3 资金池页面。

<figure><img src="../.gitbook/assets/1 (6).png" alt=""><figcaption><p>连接 Arbitrum 网络</p></figcaption></figure>

### 2. 新建仓位

点「New Position」，选择要提供流动性的两个代币。

<figure><img src="../.gitbook/assets/2 (3).png" alt=""><figcaption><p>新建仓位</p></figcaption></figure>

### 3. 填入价格区间

设置 Min Price 和 Max Price。区间越窄资金效率越高，但价格更容易走出区间。

<figure><img src="../.gitbook/assets/3 (3).png" alt=""><figcaption><p>设置价格区间</p></figcaption></figure>

### 4. 选择手续费费率

0.05% 适合稳定币对，0.3% 适合常规资产，1% 适合小众资产。

<figure><img src="../.gitbook/assets/4 (3).png" alt=""><figcaption><p>选择费率</p></figcaption></figure>

### 5. 输入两边数量

按页面提示填入两种代币的数量，确认比例和预估的仓位信息。

<figure><img src="../.gitbook/assets/5 (2).png" alt=""><figcaption><p>输入数量</p></figcaption></figure>

### 6. 授权并提交

首次使用某个代币需要先授权，然后在钱包里确认添加。成功后仓位 NFT 会显示在资金池页面。

<figure><img src="../.gitbook/assets/6 (2).png" alt=""><figcaption><p>确认添加</p></figcaption></figure>

撤除流动性在同一个资金池页面的仓位管理里操作。

## 结果与注意事项

* Arbitrum 上 Uniswap 只有 V3，没有 V2；需要 V2 机制时用 SushiSwap V2。
* V3 仓位是 NFT，价格走出区间后会停止赚手续费，可能只剩单边资产。
* 带分红、转账税等机制的代币不要加 V3，可能无法正常工作。
* 加池、授权、撤池都要付 Arbitrum 上的 Gas；提交前核对网络和合约地址。

## 常见问题

### Q: Arbitrum 上为什么没有 Uniswap V2？

**A:** Uniswap 在 Arbitrum 只部署了 V3。需要 V2 的加池方式时，用 SushiSwap V2 等支持 V2 的 DEX。

### Q: 价格区间怎么设？

**A:** 按你对价格的判断设置。区间越窄资金效率越高，但价格走出区间后停止赚费；区间越宽越省心，但资金效率低。

### Q: 撤池后 NFT 还在吗？

**A:** V3 仓位 NFT 可能仍保留，但会显示为非活跃，不再产生手续费。

### Q: 带分红代币能加吗？

**A:** 不建议。Uniswap V3 只适合标准币；带机制的代币应使用 V2 池子。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
