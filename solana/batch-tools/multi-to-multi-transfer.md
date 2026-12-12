---
description: Solana 多对多转账：多个发送钱包按行对应，向多个收款地址转账。
---

# Solana多对多转账教程

**[打开工具](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)** <!-- tool-cta -->

GTokenTool 的多对多转账用于**多个发送钱包 → 多个收款地址**的批量定向转移：第 N 行发送私钥对应第 N 行收款地址。每对由该发送钱包自行签名并支付费用，适合多账户之间的资金调配。也可与 [批量转账](transfer-token.md)（一转多）配合使用，再按需做 [批量归集](batch-collection.md)。

平台服务费为 **0.001 SOL / 对**，由**该对的发送钱包**支付（另加网络费）。

## 视频教程

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），用于连接页面（若页面需要）。
2. 各**发送地址的私钥**，以及一一对应的**收款地址**（行序必须对齐：第 N 行私钥 → 第 N 行收款地址）。
3. 每个发送钱包留够 SOL，支付 **0.001 SOL** 服务费与网络费，并覆盖要转出的资产。
4. 网络选择 **Mainnet（Main）**。演示截图可能显示「Connect」而未连接，实际请选主网。
5. 导入私钥仅在前端签名，不会上传；仍建议使用专用小额钱包，并确认官方网址。

## 操作步骤

页面分为三步：**准备 → 确定 → 发送**。以下步骤 1 配有新平台截图；步骤 2、3 的界面未另截新图，说明依据当前页面文案整理，操作时以线上表单为准。

### 1. 打开页面并完成「准备」

打开页面：[https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

右上角选择 **Solana Mainnet**。在「准备」中填写：

* **代币地址**：要转的代币 Mint；**留空则转 SOL**
* **发送地址（私钥）**：每行一个私钥；可上传文件或清空重填
* **接收地址**：每行一个公钥地址，与左侧私钥按行一一对应

核对行数一致、地址无误后，点击「下一步」。页面底部会提示费用约 **0.001 SOL**（按对计）。

<figure><img src="../../.gitbook/assets/03-m2m-form-step1.png" alt="多对多转账准备步骤"><figcaption><p>多对多转账 · 步骤 1 准备</p></figcaption></figure>

### 2. 「确定」：设置数量与间隔

进入「确定」后，页面会汇总代币信息、地址对数与预估费用。在此设置：

**转账数量（必选其一）：**

* **固定金额**：每对转相同数量
* **全部余额**：转出该代币（或 SOL）的可用余额
* **保留固定数量**：留下指定数量，其余转出
* **随机区间**：在最小 / 最大之间随机
* **自定义金额**：为每一对单独指定数量

**时间间隔（可选）：**

* **无间隔**：尽量并发发送
* **固定间隔 / 随机间隔**：按间隔**顺序**发送，降低短时密集请求

刷新余额，确认各发送钱包资产充足后，再点发送相关按钮进入下一步。

{% hint style="warning" %}
链上转账不可逆。错误的收款地址会导致资产无法找回，发送前请逐行核对。
{% endhint %}

### 3. 「发送」并查看结果

在「发送」步骤执行交易。地址对越多耗时越长，执行中请勿刷新页面。完成后可查看每笔状态与交易哈希，复制到 [Solscan](https://solscan.io) 核对。

{% hint style="info" %}
私钥只在本地用于签名，平台不会收集或上传。官方不会向你索要私钥。建议使用小额专用钱包；复制私钥时注意环境安全。
{% endhint %}

## 结果与注意事项

* 状态成功且哈希可在浏览器查到，即表示该对已上链。
* 费用 **0.001 SOL / 对**，由对应发送钱包支付；任一发送钱包 SOL 不足都可能导致该对失败。
* 无间隔为并发；设置间隔则为顺序发送。具体控件文案以页面为准（步骤 2、3 本次未附新截图）。

## 常见问题

### Q: 发送私钥和收款地址如何对应？

**A:** 按行对齐：第 N 行私钥转给第 N 行收款地址。两侧行数应一致。

### Q: 可以每对金额不同吗？

**A:** 可以。选择「自定义金额」，或使用「随机区间」生成不同数量。

### Q: 私钥安全吗？

**A:** 私钥仅在前端签名，不会保存到服务器。仍建议专用小额钱包，并确认访问的是官方站点。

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
