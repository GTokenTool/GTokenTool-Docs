---
description: Sui 链市值管理机器人：批量钱包自动买卖、刷量、拉盘。
icon: robot
---

# Sui链市值管理机器人教程

GTokenTool 的 Sui 市值机器人用批量钱包按设定间隔自动买入、卖出或刷交易量，支持拉盘、砸盘与刷量三种模式。先导入钱包、选好代币对与参数，再启动机器人即可。

平台服务费为 **0.02 SUI**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 一台电脑或一部手机。
2. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](https://docs.gtokentool.com/sui/suiet-qian-bao-an-zhuang-jiao-cheng)、[Suiwallet钱包安装](https://docs.gtokentool.com/sui/sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng)。
3. 要进行批量交易的钱包私钥。
4. 批量交易所需的代币。
5. 钱包内准备充足的 SUI 与底池代币，数量不足会导致交易失败。

## 操作步骤

### 1. 连接钱包

市值机器人：[https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

进入市值机器人页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-volume-bot.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 输入要进行批量交易的币种

通过输入代币合约来搜索并选择目标代币。

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_10-30-38.png" alt=""><figcaption><p>输入目标代币</p></figcaption></figure>

之后选择对应的基础代币：

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_10-31-49.png" alt=""><figcaption><p>选择基础代币</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_10-31-59.png" alt=""><figcaption><p>交易的代币对</p></figcaption></figure>

### 3. 设置相关配置参数

**交易模式：**&#x62C9;盘→买入代币；砸盘→卖出代币；刷交易量→随机买入和卖出。

**目标价格：**&#x62C9;盘模式下，目标价格要高于当前代币价格；砸盘模式下，目标价格要低于当前代币价格。

**金额：**&#x62C9;盘模式下为花费的 SUI 数量；砸盘模式下为出售的代币数量。

* 全部：一次性卖出所有代币，无视价格与滑点。
* 随机：在设置的金额范围内随机买入/卖出。
* 固定：按固定数量买入，或按固定代币数量卖出。

**买入概率 / 卖出概率（%）：**&#x5237;交易量模式下执行买入、卖出的概率。

**买入金额：**&#x4E70;入代币的金额范围。

**卖出金额百分比（%）：**&#x5356;出代币的百分比。

**卖出代币最小阈值：**&#x76EE;标代币剩余数量低于该值后只买入、不再卖出。

**执行间隔：**&#x6BCF;次买入或卖出之间的间隔秒数。

**滑点：**&#x6BCF;笔交易可接受的最大磨损；刚上线的代币建议适当提高。

**DEX 选择：**&#x9009;择对应的池子类型，否则可能交易失败；选好后可点击「查池子」确认。

**Gas：**&#x5F71;响交易速度，给得越多原则上越快。

* 默认：额外支出 10000000 gas，约 0.01 SUI。
* 快速：额外支出 20000000 gas，约 0.02 SUI。
* 其他：可自行输入自定义 Gas。

**多线程：**&#x5F00;启后钱包之间会竞争，有小概率导致交易失败。

**最高买入限额：**&#x4E70;入总量达到限额时程序自动停止。

**刷单轮数：**&#x8BBE;置交易轮数，达到后自动停止；所有钱包执行一遍为一轮。

拉盘模式参数展示：

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_11-14-25.png" alt=""><figcaption><p>拉盘模式参数展示</p></figcaption></figure>

砸盘模式参数展示：

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_11-47-48.png" alt=""><figcaption><p>砸盘模式参数展示</p></figcaption></figure>

刷交易量模式参数展示：

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_11-49-02.png" alt=""><figcaption><p>刷交易量模式参数展示</p></figcaption></figure>

### 4. 导入交易钱包

{% hint style="warning" %}
**特别说明：**

* 私钥仅在本地计算并签名交易，但 Web3 仍存在很多不确定因素；
* GTokenTool 诚挚建议您在使用涉及私钥的功能后，及时更换钱包；
* 切勿因嫌麻烦而忽视安全问题，以免造成不必要的损失。
{% endhint %}

导入批量钱包后，可点击「刷新钱包」更新余额、「全部删除」清空列表。勾选钱包后可「全部卖出」；单个钱包支持「删除」「买入」「卖出」；点击目标代币旁的刷新图标可刷新代币余额。

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_11-18-47.png" alt=""><figcaption><p>导入钱包</p></figcaption></figure>

### 5. 开始批量交易

勾选钱包后点击「开始」即可运行。可实时查看交易日志；交易结束后点击日志里的「查看哈希」，复制哈希前往 [区块链浏览器](https://suiscan.xyz/mainnet/home) 查看交易记录，也可以点击目标代币旁边的刷新图标查看交易是否成功。

以拉盘模式为例：

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_11-45-49.png" alt=""><figcaption><p>交易日志</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-12-01_11-46-27.png" alt=""><figcaption><p>刷新目标代币余额</p></figcaption></figure>

## 结果与注意事项

* 日志显示成功，且能在 Suiscan 查到对应交易，即表示该笔交易已上链。
* 滑点、目标价格、Gas 与多线程都会影响成功率；刚上线的代币建议先小额测试。
* 私钥仅在前端签名，平台不保存；使用后建议及时更换钱包。
* 服务费为 **0.02 SUI**，网络 Gas 另付，以页面显示为准。

## 常见问题

### Q: 为什么交易一直失败？

**A:** 常见原因是滑点过低、Gas 不足、选错 DEX 池子，或钱包余额不足；先「查池子」确认池子可用，再适当提高滑点与 Gas。

### Q: 多线程要不要开启？

**A:** 开启后钱包之间会竞争，可能提高速度，也可能导致少量交易失败。建议先关闭，稳定后再尝试。

### Q: 私钥安全吗？

**A:** 私钥只在本地参与签名，平台不上传；但仍建议使用专用小额钱包，操作完成后及时更换。

## 连接 GTokenTool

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
