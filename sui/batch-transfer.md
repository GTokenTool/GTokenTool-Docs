---
description: Sui 链批量转账：一个钱包向多个地址分发 SUI 或代币。
icon: list
---

# Sui链批量转账教程

GTokenTool 的批量转账工具可从一个钱包向多个地址批量发送 SUI 或代币。支持粘贴地址或上传 Excel / CSV / TXT 名单，可统一金额或按区间随机，提交前会显示接收地址预览与总费用。

平台服务费为 **2 SUI / 笔**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内准备充足的 SUI：除转账金额外，还要覆盖服务费与网络 Gas。
4. 准备收款地址清单（每行一个地址，可带金额）。

## 操作步骤

### 1. 连接钱包

批量转账：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

进入批量转账页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-batch-transfer.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 选择代币

选择要发送的代币，下方会显示代币余额；**不填默认发送 SUI**。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_16-39-07.png" alt=""><figcaption><p>选择代币</p></figcaption></figure>

### 3. 输入接收地址和数量

按行填写「地址,金额」，或上传 Excel / CSV / TXT 名单；地址与金额需逐行对应。也可先只填地址，再用右侧「统一金额」或「区间随机」批量补金额。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_14-16-23.png" alt=""><figcaption><p>输入接收地址和数量</p></figcaption></figure>

### 4. 核对预览并发送交易

确认「接收地址预览」与费用区（空投总额、服务费）无误后，点击发送按钮，在钱包中确认交易。

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_14-18-36.png" alt=""><figcaption><p>钱包确认交易</p></figcaption></figure>

交易成功后会弹出提示：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_14-18-47.png" alt=""><figcaption><p>交易成功</p></figcaption></figure>

## 结果与注意事项

* 页面提示成功，且能在 Suiscan 查到对应交易，即表示该批已发送。
* 服务费为 **2 SUI / 笔**，网络 Gas 另付；发送前请确认钱包余额足够。
* 地址与金额必须逐行对应，数量不一致会导致校验失败。
* 支持上传 Excel / CSV / TXT 名单，也可直接粘贴；提交前请在预览区核对地址。
* 地址较多时会按批处理，需在钱包中逐批确认。

## 常见问题

### Q: 可以给每个地址发不同金额吗？

**A:** 可以。按「地址,金额」逐行填写，或用「区间随机」批量生成不同金额。

### Q: 支持哪些名单格式？

**A:** 支持直接粘贴、Excel、CSV、TXT；表格需包含地址与金额两列，页面提供模板下载。

### Q: 发送失败怎么办？

**A:** 常见原因是 SUI 余额不足或地址格式错误。补齐余额、修正地址后重新提交即可。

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
