---
description: 在本地批量生成 Solana 钱包地址与私钥，可导出 Excel，不收取服务费。
---

# Solana批量创建钱包地址

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)** <!-- tool-cta -->

GTokenTool 的**批量生成钱包**工具在浏览器本地生成多个 Solana 地址与私钥：填写数量后点击「生成钱包」，再可「导出 Excel」。适合临时地址矩阵、空投分发等场景。

平台服务费为**无**。生成过程均在本地完成，平台无法获取助记词或私钥。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## 准备事项

1. 一台电脑或手机浏览器即可（本工具**无需连接钱包**）。
2. 生成后请立即导出并妥善备份；建议仅作临时钱包，不要存放核心资产。
3. 网络选择 **Solana Mainnet**。演示截图可能显示「Connect」而未真正连接，本工具本身不要求连接。

## 操作步骤

### 1. 打开批量生成钱包页面

打开页面：[https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

右上角确认语言为中文、网络为 **Solana Mainnet**。页面会提示：钱包生成过程均在本地电脑完成。

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="批量生成钱包表单"><figcaption><p>批量生成 SOL 钱包地址（输入数量 / 生成钱包 / 导出 Excel）</p></figcaption></figure>

### 2. 输入数量并生成

在「输入数量」中填写要生成的钱包个数，点击「生成钱包」。页面会列出地址与私钥（base58）。

{% hint style="warning" %}
生成结果含私钥。请勿截图外传，也不要在不可信设备上操作。生成完成后请尽快导出备份。
{% endhint %}

### 3. 导出 Excel 并备份

点击「导出 Excel」，将地址与私钥保存到本地。确认文件可正常打开后再关闭页面。

{% hint style="info" %}
私钥与生成均在前端本地完成，平台不会存储你的私钥。生成的钱包建议仅作临时使用，用完可丢弃；若要长期使用，必须自行妥善备份。
{% endhint %}

## 结果与注意事项

* 页面列出地址与私钥，且 Excel 可打开核对，即表示生成完成。
* 服务费为无；链上后续操作仍需自备 SOL 支付网络费。
* 切勿把未备份的私钥用于存放大额资产。

## 常见问题

### Q: 生成的钱包带私钥吗？如何导出？

**A:** 带。每个钱包都会生成对应私钥，可在生成后点击「导出 Excel」保存。

### Q: 私钥会上传到平台吗？

**A:** 不会。生成与私钥处理均在本地浏览器完成，平台不会上传或保存私钥。

### Q: 可以用来存核心资产吗？

**A:** 不建议。请当作临时钱包；若长期使用，务必离线备份私钥/助记词，并确认备份完整。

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
