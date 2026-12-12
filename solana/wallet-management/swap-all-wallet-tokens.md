---
description: 一键将钱包内选中的代币卖出为 SOL；服务费按成交收到的 SOL 收取 1%。
---

# Solana一键清仓教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)** <!-- tool-cta -->

GTokenTool 的**一键清仓**工具用于扫描钱包持仓，勾选后把代币卖出为 SOL。支持**钱包**（当前连接）与**私钥**两种来源，并可用「自动勾选 ≥ $」按美元价值批量勾选。

平台服务费：按每笔成交收到的 SOL 收取 **1%**，随交易划转；**兑换失败不收费**。原生 SOL 留在原钱包；支持 SPL 与 Token-2022。清仓**不会**自动关闭空代币账户（每个约 0.00204 SOL 租金，需另行[租金回收](rent-withdrawal.md)）。

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），或待清仓钱包的私钥。
2. 钱包留有足够 SOL 支付网络费与服务费。
3. 确认要卖出的代币有流动性；无流动性可能导致兑换失败。
4. 网络选择 **Solana Mainnet**。演示截图可能显示「Connect」而未真正连接，实际请连接并选主网。

## 操作步骤

### 1. 打开一键清仓并选择来源

打开页面：[https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

默认「钱包」模式：连接当前钱包后点「刷新列表」。

<figure><img src="../../.gitbook/assets/06-swap-source.png" alt="一键清仓钱包模式"><figcaption><p>来源钱包：钱包 / 私钥两种模式</p></figcaption></figure>

若使用「私钥」模式，按提示导入私钥（勿在不可信环境操作）。

<figure><img src="../../.gitbook/assets/06-swap-all-tokens-private-key-mode.png" alt="一键清仓私钥模式"><figcaption><p>私钥模式：导入私钥后再刷新列表</p></figcaption></figure>

### 2. 勾选要卖出的代币

列表显示代币简称、地址、价值与余额。可手动勾选，或设置「自动勾选 ≥ $」后点「勾选」（演示值常见为 1，可按需改）。页面会汇总已选代币数、已选价值、钱包总价值等。

<figure><img src="../../.gitbook/assets/06-swap-list.png" alt="代币列表与自动勾选"><figcaption><p>代币列表、自动勾选阈值与汇总</p></figcaption></figure>

{% hint style="warning" %}
清仓即卖出，存在滑点与成交失败可能。请确认列表无误后再提交；大额建议先小额试一笔。
{% endhint %}

### 3. 确认并签名

核对费用行（**费用: 1%**）后发起交易，在钱包中确认。失败的兑换不收平台服务费，但可能已产生网络费。

<figure><img src="../../.gitbook/assets/06-swap-submit.png" alt="确认与费用行"><figcaption><p>汇总与费用行：Connect 后签名提交</p></figcaption></figure>

## 结果与注意事项

* 页面显示成功且 SOL 余额增加，可在 [Solscan](https://solscan.io) 核对。
* 服务费为成交收到 SOL 的 1%。
* 空账户不会自动关闭；需要时请使用租金回收。

## 常见问题

### Q: 会强制卖出全部代币吗？

**A:** 不会。需勾选后才会卖出；可用价值阈值批量勾选。

### Q: 为什么要留一些 SOL？

**A:** 支付网络费与 1% 服务费。余额过低可能导致无法提交。

### Q: 列表是空的怎么办？

**A:** 点「刷新列表」。仍为空可能是无持仓、节点延迟，或代币暂不可交易。

### Q: 交易失败会扣服务费吗？

**A:** 兑换失败不收平台服务费；链上 Gas 仍可能产生。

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
