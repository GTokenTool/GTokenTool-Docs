---
description: 同一「新地址买入」工具；关闭「买入后转回主钱包」，代币留在新地址以增加持币地址数。
---

# Pump新地址买入(↑Holders)教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)** <!-- tool-cta -->

本页说明将「买入后转回主钱包」**关闭**时的用法：买入的代币留在新地址中，可提升交易活跃度与独立地址买入数量，同时增加持币地址数。开启归集（默认 ON）的写法见 Pump新地址买入(↑Makers)教程。可打开 [新地址买入](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)。页面底部费用显示 **0.001 SOL**；指南写服务费 **0.001 SOL / 新钱包**。

## 准备事项

1. 电脑或手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 资金钱包私钥（仅在官方页面填写）。
3. 要买入的代币合约地址。
4. 资金钱包需留够注资缓冲、买入金额、小费、服务费、网络费；关闭归集时系统还会在新地址预留少量 SOL。
5. **费用**：费用 **0.001 SOL**；指南「服务费 0.001 SOL / 新钱包」。贿赂小费档位 **0.0001 / 0.0003 / 0.0008** SOL。

## 操作步骤

### 1. 打开新地址买入

打开：[https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

页面标题为「新地址买入」。把「买入后转回主钱包」关掉即可进入本页所述状态。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="新地址买入整页（归集关闭）"><figcaption><p>此处「买入后转回主钱包」已关闭，代币将留在新地址</p></figcaption></figure>

### 2. 选择买入代币与 DEX

在「01 买入代币」填写代币地址；DEX 选择默认为 **Pump**。这些控件不随归集开关变化。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="买入代币与 DEX"><figcaption><p>填写买入代币；DEX 选择显示为 Pump</p></figcaption></figure>

### 3. 填写资金钱包

在「02 钱包」填写「私钥」，可用「刷新余额」核对。

{% hint style="warning" %}
请只在官方页面填写私钥。关闭归集后新地址会持有代币与预留 SOL，更要保管好第一次「开始」可能下载的表格。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="资金钱包空输入"><figcaption><p>资金钱包私钥输入区；空状态地址与余额为 --</p></figcaption></figure>

### 4. 关闭归集并设置参数

在「03 买入参数」设置买入地址数、买入金额，并将「买入后转回主钱包」设为**关闭**。关闭时说明（原文）：买入的代币将留在新地址中，可提升交易活跃度与独立地址买入数量，同时增加持币地址数，系统会预留少量 SOL，用于后续交易或归集操作。选择贿赂小费档位。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="归集关闭时的买入参数"><figcaption><p>「买入后转回主钱包」关闭，并核对买入金额与贿赂小费</p></figcaption></figure>

### 5. 用「开始」生成并确认交易

现网**没有**「生成钱包」按钮。等价控件是未点击的「开始」。旁注（原文）：第一次点击生成新钱包并下载表格，第二次点击确认后才会开始交易。费用 **0.001 SOL**。

页内 FAQ 另写：新钱包的私钥会保存吗？／不会。新钱包在页面里即时生成，日志只显示地址和哈希，不会导出私钥文件。按钮旁说明则写第一次点击会下载表格。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="未点击的开始按钮与下载表格说明"><figcaption><p>未点击的「开始」及「第一次点击生成新钱包并下载表格」说明；本教程未点击该按钮</p></figcaption></figure>

## 结果与注意事项

* 与 Makers 教程的区别在「买入后转回主钱包」开关。
* 关闭归集会增加持币地址数，新地址需保留后续交易或归集用的少量 SOL。
* 页内 FAQ 写不会导出私钥文件，按钮说明写第一次点击会下载表格；请自行保管本地下载。

## 常见问题

### Q: 和 Makers 教程有何不同？

**A:** 仅归集开关：Makers 默认开启（代币回主钱包）；本页关闭（代币留在新地址）。费用、DEX、开始按钮逻辑相同。详见 Makers 教程。

### Q: 有没有「生成钱包」？

**A:** 没有。请使用「开始」：第一次生成并下载表格，第二次确认后交易。

### Q: 私钥到底会不会导出？

**A:** FAQ 写不会导出私钥文件；按钮说明写第一次点击会下载表格。请自行保管本地下载文件。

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
