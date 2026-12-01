---
description: 全网最好用的Solana市值管理机器人，使用Solana市值管理机器人工具，轻松管理多个账户，高效执行批量交易，降低交易成本和时间，优化资金使用效率。
icon: robot
---

# Raydium市值管理机器人教程

## 📌核心摘要

* **功能定位**：Solana 链上自动化市值管理与交易执行工具。专为 Raydium 平台设计，通过多账户协同与批量交易功能，实现对代币市值的精细化控制和高效运维。
* **核心价值（效率与控制）**：
  * **多账户协同**：支持同时管理多个钱包账户，分散交易行为，模拟真实市场深度，规避单一账户的大额交易风险。
  * **批量交易执行**：可预设交易策略，实现自动化、高频次的批量买卖，大幅提升资金周转效率，降低人工操作的时间成本。
  * **成本优化**：通过智能算法优化交易路径和 Gas 费支出，在保证交易速度的同时，最大限度地降低交易成本。
* **操作前置条件**：
  * **账户准备**：需准备多个 Solana 钱包账户，并确保每个账户内均有足够的 SOL 用于支付 Gas 费。
  * **策略设定**：需提前规划好市值管理目标、交易频率、单笔交易金额等核心参数。
  * **工具接入**：需将钱包账户安全地接入市值管理机器人，并授权其执行交易指令。

## 视频演示

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## 准备事项

1. 一台电脑或者一部手机
2. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）
3. 要进行批量交易的钱包私钥
4. 批量交易所需代币
5. 一些 SOL 用于支付交易 GAS

## 注意事项 <a href="#zhu-yi-shi-xiang" id="zhu-yi-shi-xiang"></a>

1. 机器人为`单路由`模式：即，SOL的池子，只能用SOL交易。USDC的池子，只能用USDC交易。
2. 机器人支持所有池子类型。
3. 刚开盘项目价格不稳定，往往需要`提高滑点`才能交易成功。
4. 交易失败的大部分原因都是这几种：余额不够（查看参数是否填写错误）、交易过期（节点速度慢）、没有按照流程操作（比如没查池子就开始交易）、矿工费较低（可以增加矿工费）。
5. 你的私钥不会存储在平台上，所有操作都是基于前端执行的，请放心使用。如果你比较担心，可以使用新的钱包操作。

## Raydium市值管理机器人操作流程

### 1. 连接钱包

进入Raydium市值管理页面：[https://sol.gtokentool.com/zh-CN/market/marketManagement](https://sol.gtokentool.com/zh-CN/market/marketManagement)，右上角点击连接钱包并选择 Main 网络。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_10-50-19.png" alt=""><figcaption><p>连接钱包并选择Main网络</p></figcaption></figure>

### 2. 输入要进行批量交易的币种

通过输入代币合约来对代币进行搜索,并选择目标代币。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_10-52-19.png" alt=""><figcaption><p>输入目标代币地址</p></figcaption></figure>

之后选择对应的基础代币。

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-16_11-21-42.png" alt=""><figcaption><p>选择基础代币</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_10-53-03.png" alt=""><figcaption><p>代币配置展示</p></figcaption></figure>

### 3. 查看交易池ID

选择完代币之后滑动到屏幕最下方的日志，查看当前的交易池 ID，以及当前价格。点击`清空日志`则可以将日志信息清除，清除日志后若想再次确认交易池 ID，可点击`查池子`按钮。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_10-53-55.png" alt=""><figcaption><p>查看交易池ID</p></figcaption></figure>

### 4. 导入批量钱包

导入批量钱包，查询钱包余额，点击`刷新钱包`可刷新钱包的余额。点击`全部删除`可删除全部钱包。勾选钱包后，点击`全部卖出`可直接卖出所选钱包内的全部目标代币。点击`删除`操作按钮可单独删除钱包。点击`卖出`即可卖出对应钱包内的全部目标代币。点击目标代币旁边的刷新图标可刷新钱包内目标代币余额。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-09-52.png" alt=""><figcaption><p>导入批量钱包</p></figcaption></figure>

### 5. 设置相关配置参数

**交易模式：**&#x62C9;盘→买入代币；砸盘→卖出代币；刷交易量→随机买入和卖出。

**目标价格：**&#x62C9;盘模式下，<mark style="color:purple;">目标价格要高于当前代币价格</mark>。砸盘模式下，<mark style="color:purple;">目标价格要低于当前代币价格</mark>。

**金额：**&#x5728;拉盘模式下，这里的金额就是你所花费的SOL数量。在砸盘模式下，这里的金额就是你要出售的代币数量。

* 全部：一次性卖出所有代币，无视价格与滑点。
* 随机：根据设置的金额范围，随机买入/卖出代币。
* 固定：按照固定数额的SOL买入，或者按照固定数量的代币进行卖出。

**买入概率（%）：**&#x5237;交易量模式下，执行买入代币操作的概率。

**卖出概率（%）：**&#x5237;交易量模式下，执行卖出代币操作的概率。

**买入金额：**&#x4E70;入代币的金额范围。

**卖出金额百分比（%）：**&#x5356;出代币的百分比。

**卖出代币最小阈值：**&#x76EE;标代币还剩多少就不会卖出只会买入。

**执行间隔：**&#x6BCF;次买入或者卖出之间的执行间隔时间，以秒为单位。

**滑点：**&#x6BCF;笔交易所能接受的最大磨损成本。刚上线的代币，滑点要高一点。

**池子类型：**&#x9009;择对应的池子类型（Raydium V2 或 Raydium V3)。

**矿工费（gas）：**&#x4E00;定程度上决定了你的交易速度，矿工费给的越多，原则上交易速度相对越快。

* 默认：额外支出500000 gas，大概是0.000175 SOL左右。
* 快速：额外支出1000000 gas，大概是0.00035 SOL左右。
* 其他：可以自己输入自定义gas费。

**刷单轮数：**&#x8BBE;置交易次数。<mark style="color:purple;">若设置了这个，则到指定次数会自动停止交易，无需手动停止。</mark>所有钱包执行一遍为一轮。

**多线程：**&#x5F00;启多线程后，钱包之间存在竞争关系，新钱包交易失败是正常的，刷一轮后就好了。

{% hint style="warning" %}
如果我们的节点不符合你所需线程的要求，请购买私人节点。

如果点击停止线程未停下，则多点几次停止，选择全部砸盘会自动停止。
{% endhint %}

**拉盘模式参数展示：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-06-17.png" alt=""><figcaption><p>拉盘模式参数展示</p></figcaption></figure>

**砸盘模式参数展示：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-23-40.png" alt=""><figcaption><p>砸盘模式参数展示</p></figcaption></figure>

**刷交易量模式参数展示：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-25-28.png" alt=""><figcaption><p>刷交易量模式参数展示</p></figcaption></figure>

### 6. 开始批量交易

勾选钱包后，点击`开始`，即可开始交易。可实时查看交易日志。交易结束后，可以点击日志里的`查看哈希`，复制哈希前往[区块链浏览器](https://solscan.io/)查看交易记录，也可以点击目标代币旁边的刷新图标查看交易是否成功。

**以拉盘模式为例：**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-15-35.png" alt=""><figcaption><p>交易日志</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption><p>刷新钱包余额</p></figcaption></figure>

{% hint style="success" %}
<mark style="color:blue;">**Solana市值机器人增加jup市值管理功能，jup是聚合交易所，支持所有swap的市值管理，包括最新的pump amm swap。**</mark>

<mark style="color:red;">**jup市值机器人：**</mark>[<mark style="color:red;">**https://sol.gtokentool.com/zh-CN/market/jupMarket**</mark>](https://sol.gtokentool.com/zh-CN/market/jupMarket)
{% endhint %}

## ❓常见问题 FAQ

### Q: 为什么查不到我的池子？

**A:** 目前机器人不支持Token2022的代币，该类型的代币可能无法查到池子。

### Q: 导入多个地址进行防夹刷量，次数是单地址次数还是总次数？

**A:** 次数是所有地址的总次数。每个地址买+卖一笔，即为一次。所有钱包轮循进行刷量，直到总次数达到设定值。

### Q: 这个机器人能冲土狗吗？

**A:** 市值管理机器人是为了项目方控盘用的，不是用来开盘冲土狗的。尽管可以用它来进行交易，但是并不会像市面上的PEPE BOT一样可以快速买入卖出，暂时没有这个功能。

### Q: 最多可以导入多少钱包？

**A:** 为了确保操作的稳定性和流畅性，一次性导入的钱包数量最好低于100个。

### Q: 平台会拿到你的私钥吗？

**A:** 绝对不可能，你的私钥不会存储在平台上，所有操作都是基于前端执行的，请放心使用。如果你比较担心，可以使用新的钱包操作。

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
