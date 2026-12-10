---
description: 在 SushiSwap 添加或移除流动性，包含选交易对、费率、授权与撤池。
---

# SushiSwap 添加 / 移除流动性教程

SushiSwap 是基于自动做市商（AMM）的去中心化交易所，页面把添加和撤除流动性放在同一个资金池入口。这篇按 V2 风格仓位走完整流程。

## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)）。
2. 钱包里准备原生币支付 Gas，以及要加池的两种代币。
3. 确认网络和交易对。SushiSwap 在多条链都有部署，切错网络会找不到池子。
4. 代币合约地址与底池币，避免选到同名假币。

## 操作步骤

### 1. 打开资金池并连接钱包

访问 [https://www.sushi.com/pools](https://www.sushi.com/pools)，点 `Create Position`，并连接钱包。

<figure><img src="../.gitbook/assets/1 (45).png" alt=""><figcaption><p>打开 SushiSwap 资金池</p></figcaption></figure>

### 2. 选择网络与交易对

确认右上角网络正确，然后选择要添加流动性的两个代币。

<figure><img src="../.gitbook/assets/2 (39).png" alt=""><figcaption><p>选择网络与交易对</p></figcaption></figure>

### 3. 选择手续费和价格区间

按资产类型选择费率，并设置价格区间。

<figure><img src="../.gitbook/assets/3 (35).png" alt=""><figcaption><p>选择费率与区间</p></figcaption></figure>

### 4. 输入流动性数量并授权

填写两边数量，按页面提示完成授权。

<figure><img src="../.gitbook/assets/4 (30).png" alt=""><figcaption><p>输入数量并授权</p></figcaption></figure>

### 5. 预览并确认

点 `Preview` 查看明细。

<figure><img src="../.gitbook/assets/5 (28).png" alt=""><figcaption><p>预览</p></figcaption></figure>

确认后点 `Add Liquidity`，在钱包里确认交易。完成后 LP 代币会进入钱包。

<figure><img src="../.gitbook/assets/6 (27).png" alt=""><figcaption><p>添加流动性</p></figcaption></figure>

### 6. 撤除流动性

点 `Pools` → `My Positions`，找到仓位并打开。

<figure><img src="../.gitbook/assets/7 (20).png" alt=""><figcaption><p>我的仓位</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (15).png" alt=""><figcaption><p>仓位详情</p></figcaption></figure>

点 `Decrease Liquidity`。

<figure><img src="../.gitbook/assets/9 (13).png" alt=""><figcaption><p>减少流动性</p></figcaption></figure>

填写撤出数量，点 `Remove`，在钱包里确认。

<figure><img src="../.gitbook/assets/10 (9).png" alt=""><figcaption><p>确认撤出</p></figcaption></figure>

## 结果与注意事项

* 加池成功后拿到 LP 代币，按份额赚取该交易对的手续费。
* 撤池只能撤自己的份额，不能撤走别人的流动性。
* 首次加池或撤池通常需要授权，之后一般不用重复授权。
* 带转账税、分红或回调的代币，按 V2 方式加池，不要选 V3 区间仓位。
* 每一步都要付 Gas，提交前核对网络和合约地址。

## 常见问题

### Q: SushiSwap 支持哪些链？

**A:** SushiSwap 在多条 EVM 链都有部署。添加流动性前先确认右上角网络与代币所在链一致。

### Q: 撤池拿回来的数量和存入时一样吗？

**A:** 不一样。按当前比例取回两种代币，数量会随价格和手续费收益变化，可能出现无常损失。

### Q: 加池后能随时撤吗？

**A:** 可以，撤池没有平台费，只付 Gas。

### Q: 为什么找不到自己的仓位？

**A:** 先确认钱包地址、网络和资金池页面是否正确；换错网络或换错钱包都看不到仓位。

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
