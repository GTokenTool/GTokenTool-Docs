---
description: 在 SOL 与 WSOL 之间 1:1 互转；页面标注限时免费，解包仅支持全额。
---

# WSOL兑换教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)** <!-- tool-cta -->

GTokenTool 的 **WSOL 兑换**工具用于原生 SOL 与 Wrapped SOL（WSOL）互转，比例 **1 SOL = 1 WSOL**，不经过 AMM、无滑点。适合需要 WSOL 参与 DeFi、做市或批量交易的场景。

页面费用标注为**限时免费**（服务费无）。首次将 SOL 包装为 WSOL 时，会自动创建 WSOL 代币账户，约锁定 **0.00204 SOL** 租金；解包并关闭账户时退回。因机制限制，**WSOL → SOL 只能全额兑换**。

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 包装时准备足够 SOL（含将要包装的数量、租金与网络费）；解包时钱包内需有 WSOL。
3. 网络选择 **Solana Mainnet**。演示截图可能显示「Connect」而未真正连接，实际请连接并选主网。

## 操作步骤

### 1. 打开 WSOL 兑换并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

默认方向为 **SOL → WSOL**。

<figure><img src="../../.gitbook/assets/08-wsol-top.png" alt="WSOL 包装表单"><figcaption><p>包装方向：SOL 在上、WSOL 在下</p></figcaption></figure>

### 2. 输入数量并确认包装

输入金额，或使用 **25% / 50% / 75% / MAX**。核对汇率为 1:1 后，点击连接/确认并在钱包签名。

<figure><img src="../../.gitbook/assets/08-wsol-bottom.png" alt="确认包装"><figcaption><p>1 SOL = 1 WSOL；确认后签名</p></figcaption></figure>

### 3. 切换为解包（WSOL → SOL）

点击中间的「兑换」箭头，切换到 WSOL → SOL。百分比按钮会隐藏；页面始终提示：WSOL 兑换 SOL 只能全额兑换。

<figure><img src="../../.gitbook/assets/08-wsol-unwrap-direction.png" alt="WSOL 解包方向"><figcaption><p>切换为 WSOL → SOL（仅全额）</p></figcaption></figure>

{% hint style="warning" %}
解包只能全额。若只想转出部分 WSOL，请先在其他工具处理，或只包装你需要的数量。
{% endhint %}

### 4. 确认解包

确认后签名。解包成功且关闭 WSOL 账户时，此前锁定的租金会退回。

## 结果与注意事项

* 钱包中 SOL/WSOL 余额按预期变化，可在 [Solscan](https://solscan.io) 核对。
* 费用以页面「限时免费」为准；网络费仍由链上收取。
* 首次包装的约 0.00204 SOL 租金在关闭 WSOL 账户（全额解包）时退回。

## 常见问题

### Q: 会有滑点吗？

**A:** 不会。这是 1:1 包装/解包，不经过 AMM。

### Q: 为什么解包不能只换一部分？

**A:** 由 WSOL 账户机制决定，页面要求全额兑换。

### Q: 包装时为什么 SOL 少了一点？

**A:** 除包装数量外，首次创建 WSOL 账户需要约 0.00204 SOL 租金，另加网络费。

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
