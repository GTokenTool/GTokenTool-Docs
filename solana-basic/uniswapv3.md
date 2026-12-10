---
description: 在 Uniswap V3 集中流动性里添加或移除仓位，设置费率与价格区间。
---

# Uniswap V3 添加 / 移除流动性教程

Uniswap V3 使用「集中流动性」：你可以只在某个价格区间内提供流动性，资金效率比 V2 高，但价格走出区间后会停止赚手续费。带分红、转账税等机制的代币只能加 V2，不要加 V3。

## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），并切换到对应网络。
2. 钱包里准备原生币支付 Gas，以及要加池的两种代币。
3. 确认交易对、费率档位和价格区间。
4. 带机制的代币（分红、转账税等）不要在 V3 加池。

## 操作步骤

### 1. 打开资金池，新建仓位

点「资金池」→「+ New Position」，选择两个代币。

<figure><img src="../.gitbook/assets/1 (44).png" alt=""><figcaption><p>新建 V3 仓位</p></figcaption></figure>

### 2. 选择手续费费率

0.05% 适合稳定币对，0.3% 适合常规资产，1% 适合小众资产。费率越高，单笔手续费收入越高，但成交可能更少。

### 3. 设置价格区间

Min Price 是最低价，Max Price 是最高价，Current Price 是当前成交价。价格区间越窄，资金效率越高，但越容易走出区间停止赚费。

<figure><img src="../.gitbook/assets/2 (38).png" alt=""><figcaption><p>设置价格区间</p></figcaption></figure>

### 4. 输入数量并授权

第一次提供某币种流动性需要先授权。以 USDT 为例，点「Approve USDT」，授权成功后再点「Add」。

<figure><img src="../.gitbook/assets/3 (34).png" alt=""><figcaption><p>授权并输入数量</p></figcaption></figure>

### 5. 确认添加

再次点「Add」确认，等待交易上链。成功后可以在资金池页面看到仓位。

<figure><img src="../.gitbook/assets/4 (29).png" alt=""><figcaption><p>确认添加流动性</p></figcaption></figure>

### 6. 查看仓位凭证

点「In range」可以查看代表该仓位的 NFT。它会显示交易对、费率、ID 和价格区间。

<figure><img src="../.gitbook/assets/5 (27).png" alt=""><figcaption><p>V3 仓位 NFT</p></figcaption></figure>

### 7. 移除流动性

在资金池页面点「Remove Liquidity」，输入要撤出的数量；全部撤出点 `Max`，再点「Remove」。

<figure><img src="../.gitbook/assets/6 (26).png" alt=""><figcaption><p>移除流动性</p></figcaption></figure>

再次确认后等待上链。撤出后仓位 NFT 仍会保留，但在 Uniswap 上会显示为 Inactive（非活跃）。

<figure><img src="../.gitbook/assets/7 (19).png" alt=""><figcaption><p>确认移除</p></figcaption></figure>

## 结果与注意事项

* V3 仓位是一个 NFT，代表你在某个价格区间的流动性；撤出后 NFT 仍可能保留，但状态变为非活跃。
* V3 不支持 LP 分红、持币分红等复杂合约，只支持标准币；带机制的代币必须加 V2。
* 价格走出区间后仓位停止赚手续费，可能只剩单边资产，需要主动调整区间。
* V3 池子不容易像 V2 那样在第三方锁仓平台锁定，做长期流动性承诺前先确认。
* Arbitrum 上 Uniswap 只有 V3；需要 V2 机制时用 SushiSwap V2。

## 常见问题

### Q: V3 和 V2 怎么选？

**A:** 标准币、想提高资金效率，用 V3；带分红、转账税或其它机制的代币，用 V2。

### Q: 价格区间设窄一点是不是更好？

**A:** 区间越窄，资金效率越高，但价格越容易走出区间停止赚费。按自己的价格判断设置，不要只看最高收益。

### Q: 撤出后为什么还看到仓位 NFT？

**A:** V3 的仓位是 NFT。撤出流动性后 NFT 可能仍保留，但在 Uniswap 上会标记为非活跃，不再产生手续费。

### Q: V3 池子能锁仓吗？

**A:** 第三方锁仓平台对 V3 的支持有限。需要长期锁仓承诺时，先用 V2 建池，再使用锁仓工具。

### Q: 为什么带分红代币不能加 V3？

**A:** V3 只支持标准 ERC-20，分红、转账税等机制在 V3 池子中可能无法正常工作，甚至导致交易失败。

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
