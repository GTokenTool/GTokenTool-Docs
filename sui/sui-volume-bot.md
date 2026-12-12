---
description: Sui 链市值管理机器人：批量钱包自动买卖、刷量、拉盘。
---

# Sui链市值管理机器人教程

**[打开工具](https://sui.gtokentool.com/zh-CN/market)** <!-- tool-cta -->

GTokenTool 的 Sui 市值机器人用批量钱包按设定间隔自动买入、卖出或刷交易量，支持拉盘、砸盘与刷量三种模式。先导入钱包、选好基础代币与目标代币、设置好参数，再启动即可。

平台服务费为每笔链上交易 **0.02 SUI**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 一台电脑或一部手机。
2. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
3. 要进行批量交易的钱包私钥。
4. 批量交易所需的代币。
5. 钱包内准备充足的 SUI 与底池代币，数量不足会导致交易失败。

## 操作步骤

### 1. 打开市值机器人并连接钱包

市值机器人：[https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

进入页面后，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Sui Wallet（Slush）。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 选择代币对

<figure><img src="../.gitbook/assets/sui-market-pair.png" alt="代币对"><figcaption><p>代币对：基础代币与目标代币</p></figcaption></figure>

**基础代币（价值币）：**&#x70B9;击基础代币区域，在弹窗中选择 SUI、USDC 或 USDT：

<figure><img src="../.gitbook/assets/sui-market-base-select.png" alt="选择基础代币"><figcaption><p>基础代币：SUI / USDC / USDT</p></figcaption></figure>

**目标代币：**&#x70B9;击目标代币区域，在弹窗中输入完整的 Sui 代币类型（格式 `0x…::module::SYMBOL`，例如 `0x0eab…369c::echo::ECHO`），搜索后选择。需要先连接钱包才能搜索链上代币。

<figure><img src="../.gitbook/assets/sui-market-target-select.png" alt="选择目标代币"><figcaption><p>目标代币：输入完整代币类型后搜索</p></figcaption></figure>

### 3. 选择模式并设置参数

* **买入（拉盘）：**&#x76EE;标价格要高于当前价格；金额为花费的 SUI 数量。
* **卖出（砸盘）：**&#x76EE;标价格要低于当前价格；金额为要出售的代币数量。
* **刷交易量：**&#x968F;机买入和卖出，可设置买入/卖出概率、金额与最小阈值。

<figure><img src="../.gitbook/assets/sui-market-sell.png" alt="卖出模式参数"><figcaption><p>卖出（砸盘）模式参数</p></figcaption></figure>

<figure><img src="../.gitbook/assets/sui-market-volume.png" alt="刷交易量模式参数"><figcaption><p>刷交易量模式参数</p></figcaption></figure>

执行参数说明：

* **执行间隔：**&#x6BCF;次买入或卖出之间的间隔秒数。
* **滑点：**&#x6BCF;笔交易可接受的最大磨损；新上线代币建议适当提高。
* **DEX 选择：**&#x9009;择对应的池子类型，否则可能交易失败。
* **GAS：**&#x9ED8;认约 0.01 SUI，快速约 0.02 SUI，也可自定义。
* **高级设置：**&#x591A;线程（钱包间竞争，可能少量失败）、最高买入限额、刷单轮数等，按需展开。

### 4. 导入机器人钱包

点击右侧「机器人钱包」标签（或「管理钱包」），点击「导入钱包」：

* 导入已有钱包私钥，或批量生成一批新钱包；
* 导入后可「刷新钱包」更新余额、「全部删除」清空；
* 只有勾选的钱包会参与交易。

<figure><img src="../.gitbook/assets/sui-market-wallet-panel.png" alt="机器人钱包"><figcaption><p>机器人钱包：导入钱包并勾选参与交易</p></figcaption></figure>

### 5. 开始运行

回到「市值机器人」标签，勾选钱包后点击「开始」，运行日志会实时输出；需要停止时点「停止」。每次运行会保存一条运行记录。

<figure><img src="../.gitbook/assets/sui-market-log.png" alt="运行日志"><figcaption><p>运行日志：开始 / 停止、日志与当前价格</p></figcaption></figure>

## 结果与注意事项

* 日志显示成功，且能在 Suiscan 查到对应交易，即表示该笔交易已上链。
* 滑点、目标价格、Gas 与多线程都会影响成功率；新上线代币建议先小额测试。
* 私钥仅在前端签名，平台不保存；使用后建议及时更换钱包。
* 服务费为 **0.02 SUI / 笔**，网络 Gas 另付，以页面显示为准。
* 切换到其他浏览器标签、最小化窗口、电脑休眠或锁屏可能延迟执行；关闭页面会停止后续交易。

## 常见问题

### Q: 为什么目标代币搜不到？

**A:** 需要输入完整的 Sui 代币类型（`0x…::module::SYMBOL`），不是只有地址；同时要先连接钱包才能搜索。

### Q: 为什么交易一直失败？

**A:** 常见原因是滑点过低、Gas 不足、选错 DEX 池子，或钱包余额不足；适当提高滑点与 Gas 后重试。

### Q: 私钥安全吗？

**A:** 私钥只在本地参与签名，平台不上传；仍建议使用专用小额钱包，操作完成后及时更换。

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
