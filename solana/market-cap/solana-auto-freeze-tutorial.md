---
description: 按自定义规则监控代币买单，并通过 Telegram 提醒或自动执行冻结。
---

# Solana自动冻结教程

**[打开工具](https://sol.gtokentool.com/zh-CN/market/autoFreeze)** <!-- tool-cta -->

自动冻结会监控你选择的 Solana 代币，并按规则处理符合条件的持仓账户；也可以先通过 Telegram 发送提醒，再由你确认。可以让一个钱包监控整个代币队列，也可以让钱包与代币按顺序对应。启动后请保持当前页面打开。

## 准备事项

1. 一台电脑或一部手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。
2. 要监控的代币地址。
3. 用于执行冻结的钱包，需要在「冻结执行钱包」中导入。请不要把私钥发给任何人，也不要在聊天或截图里暴露私钥。
4. 跟踪钱包内准备足够的 SOL 和代币，以及少量 USDC。页面「说明」写明：目前支持添加和跟踪 Raydium CLMM 的 USDC 流动性池。
5. 如需接收 Telegram 提醒，请先按 [设置自动冻结播报教程](set-up-auto-freeze-broadcasts-tutorial.md) 准备好群 ID。本页的「Telegram 通知」默认关闭，需要手动打开。
6. 页面显示费用 5%；Solana 网络费与优先费另行收取。

## 操作步骤

### 1. 进入自动冻结页面并连接钱包

打开自动冻结页面：[https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

点击右上角的 **Connect** 连接钱包，并确认网络为 **Solana Mainnet**。

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="自动冻结页面，右上角为 Connect 和 Solana Mainnet"><figcaption><p>进入自动冻结页面，连接钱包并确认网络为 Solana Mainnet</p></figcaption></figure>

### 2. 选择监控模式

在「监控设置」中选择模式。页面默认选中「一对多监控」，并说明：只需选择一个钱包，即可监控所有已选代币。「多对多监控」则是钱包与代币对应，第 1 个钱包对应第 1 个代币，依此类推。所有代币共用一个签名钱包时选择「一对多」；每个代币需要独立钱包时选择「多对多」。

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="监控设置：一对多监控、自动冻结、自动挂上监控、高级设置"><figcaption><p>默认「一对多监控」。自动冻结和自动挂上监控默认关闭</p></figcaption></figure>

### 3. 按需开启「自动冻结」和「自动挂上监控」

「自动冻结」默认关闭，说明为：默认通过 TG 机器人半自动冻结。

「自动挂上监控」默认关闭，说明为：需要配合自动化做市使用，开启即可自动同步代币信息并挂上监控，无需手动运行，使用前建议先清空代币列表。如果你没有在使用配套的自动化做市，请保持关闭。

自动冻结和 Telegram 提醒是两个独立开关，可以只开其中一项，也可以同时打开。

### 4. 按需展开「高级设置」（选填）

「高级设置」标记为选填，默认收起。打开后可以设置通知、触发条件和白名单。

**Telegram 通知：** 本页默认关闭。打开后会出现「群 ID」，占位提示为「输入你的电报群 ID」。获取群 ID 和邀请播报机器人的方法，见 [设置自动冻结播报教程](set-up-auto-freeze-broadcasts-tutorial.md)。

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="打开后的 Telegram 通知和群 ID"><figcaption><p>本页 Telegram 通知默认关闭，打开后填写「群 ID」</p></figcaption></figure>

**触发条件：** 默认全部触发。「按买单大小过滤」默认关闭。打开后会出现「SOL 买入数量 ≥」和「TOKEN 买入数量 ≥」，占位提示为「不设置这个条件就留空」。这里没有 USDC 字段。

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="按买单大小过滤：SOL 买入数量和 TOKEN 买入数量"><figcaption><p>打开「按买单大小过滤」后，按 SOL 买入数量或 TOKEN 买入数量设置条件</p></figcaption></figure>

**冻结白名单：** 已添加白名单地址不会被冻结。打开后按「每行一个钱包地址」填写。

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="冻结白名单，占位为每行一个钱包地址"><figcaption><p>冻结白名单：每行一个钱包地址</p></figcaption></figure>

**DEX 选择 / 流动性池路由：** 默认值为 PumpFun Swap，下拉选项目前为 Raydium CLMM 和 PumpFun Swap。与此同时，页面「说明」写的是：「目前支持添加和跟踪 Raydium CLMM 的 USDC 流动性池，请确保跟踪钱包有足够的 SOL 和代币，少量的 USDC。」以及「若要补充代币，请先关闭跟踪。如果关闭失败，请刷新网页。」下拉中有 PumpFun Swap，说明里目前只写了 Raydium CLMM。请以你实际要监控的池子为准，在页面上选择对应的 DEX，并留意「说明」中的提示。

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="DEX 选择下拉：Raydium CLMM 和 PumpFun Swap"><figcaption><p>DEX 选择目前为 Raydium CLMM 和 PumpFun Swap，默认 PumpFun Swap</p></figcaption></figure>

### 5. 在代币队列中新增代币

「代币队列」提供「新增代币」「删除选中」「运行选中」「停止选中」。表格列包括：代币地址、捕捉买单、状态。队列为空时会提示：队列中还没有代币，请先添加或批量导入；请输入代币地址，一行一个。

点击「新增代币」或「+ 新增代币」后，弹出的「添加代币监控」窗口与跟卖页面相同：请输入代币地址，一行一个，底部显示去重后的地址数量，可「清空」或「确定」。

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="添加代币监控窗口"><figcaption><p>在代币队列中新增代币，一行一个地址</p></figcaption></figure>

若要补充代币，请先关闭跟踪。如果关闭失败，请刷新网页。

### 6. 导入冻结执行钱包

在「冻结执行钱包」中点击「导入钱包」。还可以使用「刷新钱包」「全部删除」，以及「转账」「归集」。表格列包括：#、地址、SOL 余额、基础代币、操作。空状态会提示：还没有导入钱包，点「导入钱包」添加。页面说明：「请根据需求导入，可以导入重复的钱包。」

一对多模式下，所有已选代币共用一个签名钱包。多对多模式下，第 1 个钱包对应第 1 个代币，钱包勾选数不能超过已选代币数；取消代币后，超出上限的钱包会自动取消勾选。

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="冻结执行钱包空状态"><figcaption><p>导入冻结执行钱包。未导入时列表为空</p></figcaption></figure>

### 7. 点击「运行选中」，保持页面打开

先勾选要监控的代币和对应钱包，核对监控规则后，点击「运行选中」。需要停止时，点击「停止选中」。运行期间请保持当前页面打开。

执行日志在没有事件时会提示启动后可查看捕捉到的买单和结果。可以用「清空日志」清除记录。日志下方标有「费用: 5%」。

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="代币队列与执行日志，费用 5%"><figcaption><p>在代币队列中点击「运行选中」，并在执行日志中查看结果。底部显示费用 5%</p></figcaption></figure>

如果已经打开 Telegram 通知，群里也会收到提醒。下图仅用于对照消息格式，不是本次操作的结果。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram 自动冻结提醒示例"><figcaption><p>电报提醒格式示例（非本次操作结果）</p></figcaption></figure>

## 结果与注意事项

* 运行期间必须保持当前页面打开，否则监控可能中断。
* 自动冻结和 Telegram 提醒相互独立，可以按需要只开一项，或同时打开。
* 页面显示费用 5%；Solana 网络费与优先费另行收取。
* 「DEX 选择」目前包含 PumpFun Swap 和 Raydium CLMM，但「说明」目前只写了 Raydium CLMM 的 USDC 流动性池。请同时阅读这两处，按你要监控的池子选择，不要忽略「说明」中的资金准备提示。
* 若要补充代币，请先关闭跟踪；关闭失败时刷新网页。

## 常见问题

### Q: 自动冻结是怎么收费的？

**A:** 页面显示 5% 服务费。Solana 网络费与优先费另行收取。

### Q: 自动冻结支持哪些池子？

**A:** 「DEX 选择 / 流动性池路由」的下拉选项目前为 Raydium CLMM 和 PumpFun Swap，默认值为 PumpFun Swap。页面「说明」另写明：目前支持添加和跟踪 Raydium CLMM 的 USDC 流动性池。这两处请一并查看。

### Q: 怎么设置 Telegram 提醒？

**A:** 见 [设置自动冻结播报教程](set-up-auto-freeze-broadcasts-tutorial.md)。在本页打开「高级设置」，打开「Telegram 通知」，填写群 ID。自动冻结和 Telegram 提醒是两个独立开关。

### Q: 一对多和多对多有什么区别？

**A:** 一对多模式下，一个签名钱包监控全部所选代币；多对多模式下，第 1 个钱包对应第 1 个代币，钱包勾选数不能超过已选代币数。

### Q: 多对多模式可以勾选比代币更多的钱包吗？

**A:** 不可以。钱包勾选会跟随已选代币数变化；取消代币后，超出上限的钱包会自动取消勾选。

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
