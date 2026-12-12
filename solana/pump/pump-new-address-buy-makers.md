---
description: 用资金钱包批量创建新地址并顺序买入代币；默认开启「买入后转回主钱包」。
---

# Pump新地址买入(↑Makers)教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)** <!-- tool-cta -->

「新地址买入」会批量创建新的 Solana 地址，由同一个资金钱包为每个地址补款并买入代币。买入逐个钱包顺序执行。默认开启「买入后转回主钱包」时，买入的代币会自动转回主钱包，仅提升交易活跃度与独立地址买入数量，不增加持币地址数。页面底部费用显示 **0.001 SOL**；同页指南另写服务费 **0.001 SOL / 新钱包**。

## 准备事项

1. 电脑或手机，并已安装 Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation "relative-link")）。
2. 资金钱包私钥（仅在官方页面「02 钱包」中填写；不要发给他人或贴进聊天）。
3. 要买入的代币合约地址。
4. 资金钱包需留够：各新地址注资缓冲、买入金额、小费、服务费与网络费；开启归集时还需 ATA 租金。
5. **费用**：表单底部写「费用 0.001 SOL」；指南写「服务费 0.001 SOL / 新钱包」。贿赂小费档位 **默认0.0001** / **高速0.0003** / **极速0.0008** SOL，也可自定义。

## 操作步骤

### 1. 打开新地址买入页面

打开：[https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

页面标题为「新地址买入」。顶栏确认 **Solana Mainnet**；未连接时可见 **Connect**。默认「买入后转回主钱包」为开启状态。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="新地址买入未连接整页（归集开启）"><figcaption><p>未连接时的整页：买入代币、资金钱包、买入参数与执行参数；「买入后转回主钱包」默认开启</p></figcaption></figure>

### 2. 选择买入代币与 DEX

在「01 买入代币」中，按占位「请选择或输入代币地址」填写代币。DEX 选择默认为 **Pump**（本教程未改动该下拉）。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="买入代币与 DEX 空表单"><figcaption><p>在买入代币中选择或输入地址；DEX 选择显示为 Pump</p></figcaption></figure>

### 3. 填写资金钱包私钥

在「02 钱包」中，于「私钥」输入框按提示「请输入私钥」填写资金钱包私钥。可点「刷新余额」核对钱包地址、SOL 余额与 TOKEN 余额（空状态显示为 --）。

{% hint style="warning" %}
请只在官方页面填写私钥，不要把私钥发给他人或贴进聊天。填写后建议先刷新余额再继续。
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="资金钱包私钥空输入"><figcaption><p>在「私钥」中填写资金钱包；未填写时地址与余额为 --</p></figcaption></figure>

### 4. 设置买入参数与小费

在「03 买入参数」中设置：

* 买入地址数：可用预设 **4 / 40 / 100 / 500 / 1000**，或自定义钱包数。
* 「买入金额 · 随机」：关闭时填写统一「买入金额」（站点默认示例 0.00001 SOL）。
* 「买入后转回主钱包」：本教程保持**开启**。开启时说明：买入的代币会自动转回主钱包，仅提升交易活跃度与独立地址买入数量，不增加持币地址数。若需把代币留在新地址以增加持币地址数，请见 Pump新地址买入(↑Holders)教程（同一工具，开关关闭）。
* 贿赂小费：选择 **默认0.0001** / **高速0.0003** / **极速0.0008**，或自定义。

### 5. 核对费用并开始

「04 执行参数」中，未点击的按钮为「开始」。按钮下方说明（原文）：第一次点击生成新钱包并下载表格，第二次点击确认后才会开始交易。费用行显示 **0.001 SOL**。本页没有单独的「生成钱包」按钮；等价操作就是未点击的「开始」。

同页指南另写：服务费 0.001 SOL / 新钱包；余额预检为「数量 ×（0.009 或 0.006 注资缓冲 + 买入金额 + 小费 + 服务费 + 0.000005），开启归集时再加 ATA 租金」。

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="买入参数、开始按钮与费用"><figcaption><p>设置买入地址数、金额、归集开关与贿赂小费；核对「开始」旁说明与费用 0.001 SOL</p></figcaption></figure>

## 结果与注意事项

* 买入按新钱包**顺序**执行，不是同一区块捆绑。
* 默认开启归集时，代币回到资金钱包，持币地址数不因本工具增加。
* 「开始」第一次会生成新钱包并下载表格；第二次确认后才交易。请妥善保存下载内容；本教程不展示已生成密钥或已提交结果。
* 页内 FAQ 写「不会导出私钥文件」，按钮旁说明写第一次点击会下载表格。请自行保管本地下载文件。

## 常见问题

### Q: 「买入后转回主钱包」开和关有什么区别？

**A:** 开启（本页默认）：代币自动转回主钱包，主要增加活跃度与独立地址买入次数。关闭：代币留在新地址，可增加持币地址数，系统会预留少量 SOL。关闭状态的步骤见 Holders 教程。

### Q: 服务费是多少？

**A:** 表单底部写费用 0.001 SOL；指南写服务费 0.001 SOL / 新钱包。请保证资金钱包余额能通过页面的余额预检。

### Q: 为什么没有「生成钱包」按钮？

**A:** 现网没有单独的「生成钱包」控件。按钮「开始」旁说明：第一次点击生成新钱包并下载表格，第二次点击确认后才会开始交易。

### Q: 新钱包私钥会不会导出？

**A:** 页内 FAQ 写：不会；新钱包在页面里即时生成，日志只显示地址和哈希，不会导出私钥文件。按钮旁说明则写第一次点击会下载表格。请自行保管任何本地下载文件。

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
