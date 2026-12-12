---
description: Sui 链批量转账：一个钱包向多个地址分发 SUI 或代币。
---

# Sui链批量转账教程

**[打开工具](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)** <!-- tool-cta -->

GTokenTool 的批量分发工具包含四种模式：**一转多、多转一、多对多、中转转账**。本教程介绍最常用的「一转多」：从一个钱包向多个地址批量发送 SUI 或代币。支持粘贴地址或上传 Excel / CSV / TXT 名单，可统一金额或按区间随机。

平台服务费为 **2 SUI / 笔**（以页面显示为准），网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内准备充足的 SUI：除转账金额外，还要覆盖服务费与网络 Gas。
3. 准备收款地址清单（每行一个地址，可带金额）。

## 操作步骤

### 1. 打开批量转账页面

批量转账：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

右上角确认网络为「主网」，点击「连接钱包」。页面右侧「本模块」可以在四种模式间切换，当前为「一转多」。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 选择要发送的代币

在「空投对象」中点击代币，选择要发送的 SUI 或具体代币；右侧会显示代币类型、精度与钱包余额。

<figure><img src="../.gitbook/assets/batch1-token.png" alt="选择空投代币"><figcaption><p>空投对象：选择代币并查看余额</p></figcaption></figure>

### 3. 填写接收地址

在「接收地址」中按行填写地址和金额（`地址,金额`），也可以：

* **上传文件**：导入 Excel / CSV / TXT（表格含地址、金额两列）；
* **直接粘贴**：每行一个，或逗号/空格分隔；
* 只填地址时，可先用右侧「统一金额」一次性补齐。

<figure><img src="../.gitbook/assets/batch1-address.png" alt="填写接收地址"><figcaption><p>接收地址：上传文件或按行填写地址与金额</p></figcaption></figure>

### 4. 设置金额

在「金额」区选择「统一金额」或「区间随机」，输入金额后点击「应用到全部 N 个」：

* **统一金额**：所有地址使用同一数量；
* **区间随机**：在最小/最大之间为每个地址随机生成金额。

<figure><img src="../.gitbook/assets/batch1-amount.png" alt="设置金额"><figcaption><p>金额：统一金额或区间随机，并应用到全部</p></figcaption></figure>

### 5. 发送并在钱包确认

核对接收地址与金额（数量必须与左侧地址逐行对应），点击发送按钮，在钱包中确认交易。

<figure><img src="../.gitbook/assets/batch1-send.png" alt="费用与发送"><figcaption><p>费用区：核对总额、服务费后发送</p></figcaption></figure>

## 结果与注意事项

* 页面提示成功，且能在 Suiscan 查到对应交易，即表示该批已发送。
* 服务费为 **2 SUI / 笔**（以页面显示为准），网络 Gas 另付。
* 地址与金额必须逐行对应，数量不一致会导致校验失败。
* 支持上传 Excel / CSV / TXT 名单，也可直接粘贴；提交前请在页面核对地址。
* 地址较多时会按批处理，需在钱包中逐批确认。

## 常见问题

### Q: 可以给每个地址发不同金额吗？

**A:** 可以。按「地址,金额」逐行填写，或用「区间随机」批量生成不同金额。

### Q: 支持哪些名单格式？

**A:** 支持直接粘贴、Excel、CSV、TXT；表格需包含地址与金额两列，页面提供模板下载。

### Q: 其他三种模式在哪里？

**A:** 页面右侧「本模块」可切换到「多转一、多对多转账、中转转账」。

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
