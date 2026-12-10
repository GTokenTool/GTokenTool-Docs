---
description: 在 PancakeSwap 添加或撤除 V2 流动性，包含连接钱包、选交易对、授权与撤池步骤。
---

# PancakeSwap 添加 / 移除流动性教程

PancakeSwap 是 BSC 上最常用的 DEX。这篇按 V2 的标准流程，把代币和 BNB、USDT 等底池币组成交易对并添加流动性；撤池也在同一个流动性页面完成。

## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），并切换到 BSC。
2. 钱包里准备少量 BNB 支付 Gas，以及要加池的两种代币。
3. 代币合约地址。避免选到同名假币。
4. 想好初始价格：V2 池子按两边存入数量的比例定价。
5. 带转账税、分红或单地址限制的代币只能加 V2，不要加 V3。

## 操作步骤

### 1. 连接钱包

访问 PancakeSwap：[https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc)，点右上角连接钱包。

<figure><img src="../.gitbook/assets/1 (1).jpg" alt=""><figcaption><p>打开 PancakeSwap</p></figcaption></figure>

选择 MetaMask 并在钱包里确认。

<figure><img src="../.gitbook/assets/2 (1).jpg" alt=""><figcaption><p>选择钱包</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).jpg" alt=""><figcaption><p>连接成功</p></figcaption></figure>

### 2. 打开流动性页面并选择 V2

在菜单里找到「赚取」→「农场 / 流动性」，或直接打开 [流动性持仓页](https://pancakeswap.finance/liquidity/positions)。

<figure><img src="../.gitbook/assets/4 (1).jpg" alt=""><figcaption><p>进入流动性</p></figcaption></figure>

<figure><img src="../.gitbook/assets/5.jpg" alt=""><figcaption><p>流动性持仓页</p></figcaption></figure>

点「添加流动性」。

<figure><img src="../.gitbook/assets/6.jpg" alt=""><figcaption><p>添加流动性</p></figcaption></figure>

### 3. 选择交易对

选择两个代币：一般左边选 BNB 或 USDT，右边选你自己的代币。

<figure><img src="../.gitbook/assets/7.jpg" alt=""><figcaption><p>选择交易对</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (1).jpg" alt=""><figcaption><p>搜索自己的代币</p></figcaption></figure>

选择好交易对后，务必选择「添加 V2 流动性」。V3 只适合标准币，带机制的代币必须加 V2。

<figure><img src="../.gitbook/assets/9.jpg" alt=""><figcaption><p>选择 V2</p></figcaption></figure>

### 4. 输入数量、授权并添加

按你的规划填写两边代币数量。两个数量的比例就是初始价格：例如 1000 USDT + 1000 个代币，说明上线价格为 1U。

<figure><img src="../.gitbook/assets/13.jpg" alt=""><figcaption><p>输入两边数量</p></figcaption></figure>

依次授权 USDT 和你的代币。

<figure><img src="../.gitbook/assets/12.jpg" alt=""><figcaption><p>授权代币</p></figcaption></figure>

授权成功后点「添加」，在钱包里确认。完成后回到流动性页面就能看到池子信息。

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>添加完成</p></figcaption></figure>

### 5. 撤除流动性（撤池子）

在流动性页面找到自己的仓位，点「管理此币对」。

<figure><img src="../.gitbook/assets/15.jpg" alt=""><figcaption><p>管理仓位</p></figcaption></figure>

点「移除」。

<figure><img src="../.gitbook/assets/16.jpg" alt=""><figcaption><p>移除流动性</p></figcaption></figure>

选择撤出比例：50% 撤一半，`最大` 撤 100%。

<figure><img src="../.gitbook/assets/17.jpg" alt=""><figcaption><p>选择撤出比例</p></figcaption></figure>

点击授权，在钱包里批准。

<figure><img src="../.gitbook/assets/18.jpg" alt=""><figcaption><p>授权</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

再点「移除」，逐步确认交易，就能把流动性撤出。回到流动性页面后，仓位会消失。

<figure><img src="../.gitbook/assets/20.jpg" alt=""><figcaption><p>确认移除</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>等待上链</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>完成</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>仓位已撤出</p></figcaption></figure>

## 结果与注意事项

* 加池成功后你会拿到 LP 代币，按份额赚取该交易对的手续费。
* 撤池只能撤自己的份额，撤不走别人加的流动性。
* 不要直接把代币转到池子地址，想加池只能用「添加流动性」。
* 池子越大交易越顺畅。薄饼单笔交易通常不能超过池子储备的 25%，池子太小时容易出现「流动性不足」。
* 带转账税、分红或回调的代币只能加 V2；加 V3 可能无法正常工作。

## 常见问题

### Q: 第一次加池要加多少币？

**A:** 没有硬性要求，按代币经济学和价格规划决定。一般建议池子不低于 300U 或 1 个 BNB，交易会更顺畅。

### Q: 提示流动性不足是什么意思？

**A:** 池子太小，单笔交易数量超过了池子能承受的比例。减小金额，或继续加池把池子做大。

### Q: 撤池能把别人的流动性也撤走吗？

**A:** 不能。只能撤出自己持有的 LP 份额；池子里其他人的部分不受影响。

### Q: 能直接往池子地址转币吗？

**A:** 不能。直接转账会被套利机器人利用，正确做法是在薄饼里「添加流动性」。

### Q: V2 和 V3 怎么选？

**A:** 带转账税、分红或其它机制的代币只能加 V2；V3 目前只适合标准币。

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
