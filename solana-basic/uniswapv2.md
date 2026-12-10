---
description: 在 Uniswap V2 创建或添加流动性，设置两边数量、授权并确认。
---

# Uniswap V2 添加 / 移除流动性教程

Uniswap V2 用自动做市商（AMM）模式：把两种代币按比例存入池子，拿到 LP 代币并赚取交易手续费。带分红、转账税等机制的代币，一般要加 V2 池子。

## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），并切换到以太坊。
2. 钱包里准备 ETH 支付 Gas，以及要加池的两种代币。
3. 代币合约地址与底池币（ETH 或 USDT 等标准币）。
4. 想好两边数量和初始价格。

## 操作步骤

### 1. 打开 Uniswap 加池页面并连接钱包

打开：[https://app.uniswap.org/pool](https://app.uniswap.org/pool)

点「资金池」，再连接钱包。

<figure><img src="../.gitbook/assets/QQ20250110-143408.png" alt=""><figcaption><p>打开资金池页面</p></figcaption></figure>

<figure><img src="../.gitbook/assets/2 (37).png" alt=""><figcaption><p>连接钱包</p></figcaption></figure>

### 2. 选择 V2 资金池

<figure><img src="../.gitbook/assets/3 (33).png" alt=""><figcaption><p>选择 V2</p></figcaption></figure>

### 3. 创建资金池或添加 V2 流动性

打开 V2 页面后，可以看到已添加的流动性；没有的话会显示「未找到流动性」。

<figure><img src="../.gitbook/assets/4 (28).png" alt=""><figcaption><p>创建配对或添加 V2 流动性</p></figcaption></figure>

* **创建配对**：新建一个交易对，第一次加池选这个。
* **导入资金池**：导入已有的池子。
* **添加 V2 流动性**：已有池子时继续增加流动性。

### 4. 选择代币并设定价格比例

通过合约地址查找代币，并与 ETH（或其它底池币）配对。

<figure><img src="../.gitbook/assets/5 (26).png" alt=""><figcaption><p>按合约地址选择代币</p></figcaption></figure>

输入两边数量。比例决定初始价格。

<figure><img src="../.gitbook/assets/6 (25).png" alt=""><figcaption><p>输入两边数量</p></figcaption></figure>

### 5. 授权并确认

点「批准」，在钱包里确认授权；再点「供应」，在钱包里确认加池。两步都完成后，LP 代币会进入你的钱包。

## 结果与注意事项

* 加池成功后你会拿到 LP 代币，按份额赚取该交易对的手续费。
* 第一次为某个代币加池需要授权；后续添加同一代币一般不用重复授权。
* 撤池按当前比例取回两种代币，数量可能和存入时不同，可能出现无常损失。
* 池子不存在时，第一次加池会创建交易对；提交前核对比例和初始价格。
* 每一步都要付 Gas，提交前在钱包里核对金额和合约地址。

## 常见问题

### Q: 什么是流动资金池？

**A:** 锁定在智能合约里的两种代币，交易者用它们买卖，流动性提供者按份额赚手续费。

### Q: Uniswap V2 和 V3 有什么区别？

**A:** V2 用全价格区间，任何标准币都能加；V3 用集中流动性，只适合标准币，带机制的代币应加 V2。

### Q: 加池后资产怎么变化？

**A:** 两种代币会进入池子，你拿到 LP 代币。价值随价格波动，赎回时按比例取回两边资产，可能有无常损失。

### Q: 池子流动性怎么计算？

**A:** V2 用 `x × y = k`。两边储备的乘积保持常数，交易会改变两边比例和价格。

### Q: 加池后能随时退出吗？

**A:** 可以。撤池没有平台费，只付 Gas；按当前比例赎回两种代币。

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
