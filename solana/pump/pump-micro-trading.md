---
description: 用导入钱包对 pump.fun 代币持续下小额买单，自行控制金额区间、顺序与间隔。
---

# Pump微量刷单教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)** <!-- tool-cta -->

「微量刷单」会用导入钱包对所选代币反复下小额买单。你可以设置单次买入金额区间、执行间隔、钱包顺序，以及是否限制刷单轮数。是否出现在 Pump 首页由平台规则决定，工具不能保证曝光结果。运行期间请保持页面打开。

## 视频教程

{% embed url="https://youtu.be/0AH0olcxezI" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)），网络为 **Solana Mainnet**。
2. 仍可在所选交易平台上交易的代币地址（页面默认平台为 **Pump**；下拉还可看到 Raydium、PumpSwap、BonkFun 等选项）。
3. 用于刷单的导入钱包，每个钱包自备买入金额、网络费，并按笔支付服务费。
4. **费用（以页面当前显示为准）**：费用 **0.001 SOL / 笔**，随该笔买入一起扣除，由执行钱包支付。

## 操作步骤

### 1. 打开微量刷单页面

打开：[https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

页面标题为「微量刷单」。点击 **Connect** 连接钱包。

<figure><img src="../../.gitbook/assets/pump-micro-01-full.png" alt="微量刷单未连接整页"><figcaption><p>未连接时的整页：刷单代币、钱包列表、刷单设置与空的执行日志</p></figcaption></figure>

### 2. 选择刷单代币与交易平台

在「01 刷单代币」中按「请选择或输入代币地址」填写代币，并确认交易平台（截图时为 **Pump**）。下拉选项包括 Raydium、Pump、PumpSwap、BonkFun、BoopFun、Moonit、Meteora、Orca 等。若代币已离开联合曲线，页面可能无法继续，需改选实际所在平台。

<figure><img src="../../.gitbook/assets/pump-micro-02-token.png" alt="刷单代币空输入与平台"><figcaption><p>填写刷单代币地址，并确认交易平台（示例为 Pump）</p></figcaption></figure>

### 3. 导入刷单钱包

在「02 钱包列表」点击「导入钱包」。空状态提示：还没有导入钱包，点「导入钱包」添加。表格列包括：#、地址、SOL 余额、刷单次数、操作。合计显示地址数量、SOL 余额、GTOKENTOOL 余额。

{% hint style="warning" %}
请勿在聊天中粘贴私钥。导入后可用刷新核对余额；余额低于单笔金额加预留费用时，该钱包可能被跳过。
{% endhint %}

<figure><img src="../../.gitbook/assets/pump-micro-03-wallets-empty.png" alt="微量刷单钱包列表空状态"><figcaption><p>导入用于刷单的钱包；未导入时列表为空</p></figcaption></figure>

### 4. 设置刷单参数

在「03 刷单设置」中配置（保持任务未开始）：

* **单次买入金额**：可设区间（页面默认示例约 0.01～0.02）；两者相同即为固定金额。可开关「随机」。
* **执行间隔（秒）**
* **钱包执行顺序**：「顺序」或「随机」
* **加矿工费(Gas)**：「默认」或「快速」等
* **刷单轮数**：关闭则持续运行至手动停止；打开则可设轮数后自动停

未连接时按钮为 **Connect**；连接并勾选钱包后，按页面按钮开始。费用显示为 **0.001 SOL / 笔**。需要改参数时先停止，再重新开始。

<figure><img src="../../.gitbook/assets/pump-micro-04-settings.png" alt="刷单设置与费用"><figcaption><p>设置单次买入金额、执行间隔、钱包顺序、Gas 与刷单轮数；费用为 0.001 SOL / 笔</p></figcaption></figure>

### 5. 查看执行日志

「执行日志」在未运行时为 0。空表提示：每次执行都会带着钱包、时间和交易哈希出现在这里。本教程只展示空日志，不截取真实哈希。

<figure><img src="../../.gitbook/assets/pump-micro-05-log-empty.png" alt="空的执行日志"><figcaption><p>未开始时的执行日志为空；开始后会按笔显示时间、钱包与哈希</p></figcaption></figure>

## 结果与注意事项

* 每笔都是真实链上成交；关闭或刷新页面会中断循环。
* 页面提示约 0.01 SOL 起的单子才更可能被 Pump 首页展示，且不保证上首页。
* 某一笔失败通常只影响该笔，循环会在间隔后继续；余额不足的钱包可能被跳过。
* 这些钱包由你自己注资，链上仍可能被分析归为一组。

## 常见问题

### Q: 微量刷单能保证出现在 Pump 首页吗？

**A:** 不能。首页排序由 Pump 控制。重复小额买入只增加公开成交活跃度，不是结果保证。

### Q: 一笔的真实成本是多少？

**A:** 每笔 0.001 SOL 服务费，加上网络费与优先费；买入所用的 SOL 会变成该钱包里的代币，真正消耗的是费用与滑点。

### Q: 钱包余额不够会怎样？

**A:** 页面指南写：低于单笔金额 + 预留费用时跳过该钱包并继续下一个，整轮不因此中断。

### Q: 私钥会上传吗？

**A:** 按页面说明，导入钱包在浏览器本地解码并签名，只有签名后的交易上链；请自行备份，不要把私钥发给他人。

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
