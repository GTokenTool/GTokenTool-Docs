---
description: 监控指定代币的买单，并按预设规则自动卖出。
---

# Solana跟卖机器人教程

**[打开工具](https://sol.gtokentool.com/zh-CN/market/followUpSell)** <!-- tool-cta -->

跟卖机器人会监控你所选 Solana 代币的买单，并按照卖出规则执行卖出。可以让一个钱包监控全部已选代币，也可以让钱包与代币按顺序一一对应。启动后请保持当前页面打开。

## 准备事项

1. 一台电脑或一部手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 要监控的代币地址。当前页面的「卖出规则」中，流动性池路由为 RAYDIUM CLMM（当前支持），基础代币为 USDC。
3. 用于执行卖出的钱包。需要在「执行钱包」中导入。页面标明「本地会话 · 不托管私钥」。请不要把私钥发给任何人，也不要在聊天或截图里暴露私钥。
4. 执行钱包内准备足够的 SOL（用于支付网络费与优先费）、要卖出的代币，以及少量 USDC。
5. 如需把卖出结果发到 Telegram，请先按 [设置跟卖播报教程](set-up-follow-up-selling-broadcasts-tutorial.md) 准备好群 ID。
6. 页面显示卖出手续费 5%。

## 操作步骤

### 1. 进入跟卖机器人页面并连接钱包

打开跟卖机器人页面：[https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

点击右上角的 **Connect** 连接钱包，并确认网络为 **Solana Mainnet**。

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="跟卖机器人页面，右上角为 Connect 和 Solana Mainnet"><figcaption><p>进入跟卖机器人页面，连接钱包并确认网络为 Solana Mainnet</p></figcaption></figure>

### 2. 选择监控模式并添加代币

在「监控代币」中选择模式。页面默认选中「多对多监控」：钱包与代币对应，第 1 个钱包对应第 1 个代币，依此类推。「一对多监控」则是：只需选择一个钱包，即可监控所有已选代币。

还没有代币时，列表会提示「还没有代币。添加一个代币地址，创建第一个监控任务。」

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="监控代币：一对多监控与多对多监控，列表为空"><figcaption><p>选择「一对多监控」或「多对多监控」，然后添加代币</p></figcaption></figure>

点击「+ 添加代币」，在「添加代币监控」窗口中按「请输入代币地址，一行一个」填写。窗口底部会显示去重后的地址数量。可以点击「清空」后重填，或点击「确定」添加。

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="添加代币监控窗口"><figcaption><p>请输入代币地址，一行一个，确认后添加</p></figcaption></figure>

### 3. 设置卖出规则

「卖出规则」中，流动性池路由目前为 RAYDIUM CLMM，并标有「当前支持」；基础代币为 USDC。

「按买单大小过滤」和「清仓转跟卖」可按需打开。打开「按买单大小过滤」后，可以填写「USDC 金额至少」和「代币数量至少」，留空表示不限制。打开「清仓转跟卖」后，可以填写「USDC 阈值」：达到设定阈值时先整仓卖出一次，再继续跟随后续买单。不开启过滤时，可以监控每笔捕捉到的买单。

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="卖出规则：RAYDIUM CLMM、基础代币 USDC"><figcaption><p>卖出规则：流动性池路由 RAYDIUM CLMM，基础代币 USDC</p></figcaption></figure>

### 4. 设置 Telegram 通知（可选）

「通知与基础设施」是可选项，不填写也能正常监控。跟卖页面默认打开「Telegram 通知」。在「群 ID」中填写你的电报群 ID，占位提示为「输入你的电报群 ID」。获取群 ID 和邀请播报机器人的方法，见 [设置跟卖播报教程](set-up-follow-up-selling-broadcasts-tutorial.md)。

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram 通知和群 ID"><figcaption><p>跟卖页默认打开 Telegram 通知，在「群 ID」中填写群 ID</p></figcaption></figure>

### 5. 导入执行钱包

在「执行钱包」中点击「导入钱包」。还可以使用「刷新钱包」「全部删除」，以及「转账」「归集」。表格列包括：#、地址、SOL 余额、USDC 余额、操作。空状态会提示：还没有导入钱包，点「导入钱包」添加。页面说明：「请根据需求导入，可以导入重复的钱包。」

建议每次使用前点击「刷新钱包」，以查看最新余额。请不要在教程或聊天中粘贴私钥。

一对多模式下，一个钱包会监控全部已选代币。多对多模式下，第 1 个钱包对应第 1 个代币；页面常见问题要求钱包勾选数必须与已选代币数一致，使用说明中还写明勾选数不能超过已选代币数。

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="执行钱包空状态"><figcaption><p>导入执行钱包。未导入时列表为空</p></figcaption></figure>

### 6. 核对启动前检查，点击「启动未监控代币」

在「启动监控」中查看「启动前检查」。未就绪时，会分别提示：代币「至少选择一个」，钱包对应「请导入钱包」，卖出规则一侧显示「每笔捕捉到的买单」。检查通过后，点击「启动未监控代币」。需要停止时，点击「停止选中」。

未完成代币和钱包准备时，「启动未监控代币」不可用。

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="启动前检查、启动未监控代币、停止选中"><figcaption><p>核对启动前检查后，点击「启动未监控代币」</p></figcaption></figure>

### 7. 保持页面打开，查看执行日志

启动后请保持当前页面打开。执行日志在没有事件时会显示：「还没有事件。启动监控后，捕捉到的买单、卖出结果和交易链接会显示在这里。」可以用「清空日志」清除记录。日志下方标有「卖出手续费 · 5%」和「本地会话 · 不托管私钥」。

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="空的执行日志，底部显示卖出手续费 5%"><figcaption><p>执行日志。底部显示卖出手续费 5%，以及本地会话、不托管私钥</p></figcaption></figure>

如果已经设置 Telegram 播报，群里也会收到卖出相关消息。下图仅用于对照消息格式，不是本次操作的结果。

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram 卖出信息示例"><figcaption><p>电报播报格式示例（非本次操作结果）</p></figcaption></figure>

## 结果与注意事项

* 每次卖出都是真实的链上交易。启动前请核对监控模式、卖出规则、阈值和钱包对应关系。
* 运行期间必须保持当前页面打开，否则监控可能中断。
* 卖出手续费为 5%。
* 一对多和多对多的钱包对应方式不同，导入或勾选钱包前请先确认当前模式。

## 常见问题

### Q: 跟卖机器人是怎么收费的？

**A:** 页面显示 5% 服务费（卖出手续费 5%）。

### Q: 跟卖机器人会使用哪些钱包？

**A:** 一对多模式下，一个钱包会监控全部所选代币；多对多模式下，第 1 个钱包对应第 1 个代币，并且钱包勾选数必须与已选代币数一致。

### Q: 跟卖机器人会自动卖出吗？

**A:** 会。当前卖出规则被触发后，机器人会自动执行卖出。每次卖出都是真实的链上交易，因此启动前请核对触发条件、阈值和钱包对应关系。

### Q: 目前支持哪些池子？

**A:** 当前「卖出规则」中，流动性池路由为 RAYDIUM CLMM（当前支持），基础代币为 USDC。

### Q: 怎么设置 Telegram 播报？

**A:** 见 [设置跟卖播报教程](set-up-follow-up-selling-broadcasts-tutorial.md)。在本页打开「Telegram 通知」，填写群 ID 即可。

### Q: 平台会保管我的私钥吗？

**A:** 页面标明「本地会话 · 不托管私钥」。请只在官方页面的「导入钱包」中操作，不要把私钥发给任何人。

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
