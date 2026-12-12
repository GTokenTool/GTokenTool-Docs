---
description: Sui 链多对多转账：发送钱包与接收地址自由组合。
---

# Sui链多对多转账教程

**[打开工具](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)** <!-- tool-cta -->

GTokenTool 批量分发的「多对多转账」模式支持**多个发送钱包与多个接收地址自由组合**，可统一金额、按接收地址自定义金额，或让每个发送钱包转出全部可用余额。适合一个项目方同时管理多批钱包与地址的批量分发。

平台服务费以页面显示为准，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 发送钱包的私钥（每行一个，仅支持 Ed25519 Sui 私钥）。
3. 接收地址清单（每行一个，自动去重）。
4. 各发送钱包预留少量 SUI 支付 Gas。

## 操作步骤

### 1. 打开多对多页面

多对多转账：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

右上角确认网络为「主网」，也可以从右侧「本模块」切换过来。页面按「准备 → 确定 → 批量发送」三步进行。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 选择代币与金额模式

* **代币**：选择要发送的 SUI 或具体代币；
* **金额模式**：
  * **固定金额**：每个接收地址发送相同数量；
  * **自定义金额**：为每个接收地址单独设置金额；
  * **使用全部余额**：发送钱包可用余额全部转出。

### 3. 填写发送钱包与接收地址

* **发送钱包（私钥）**：每行粘贴一个私钥，或上传文件；仅支持 Ed25519 Sui 私钥；
* **接收地址**：每行一个地址，或上传文件；地址会自动去重。

<figure><img src="../.gitbook/assets/batch-mm-top.png" alt="多对多设置"><figcaption><p>金额模式、发送钱包与接收地址</p></figcaption></figure>

<figure><img src="../.gitbook/assets/batch-mm-bottom.png" alt="数量与发送"><figcaption><p>每个接收地址数量、余额查询与收发映射</p></figcaption></figure>

### 4. 设置每个接收地址数量

在「每个接收地址数量」中填写发送钱包向每个接收地址发送的数量（固定金额模式）。

### 5. 查询余额并发送

点击「查询余额」核对发送钱包余额与收发明细，确认后进入「确定 → 批量发送」，在钱包中逐笔确认。

## 结果与注意事项

* 发送完成后可在 Suiscan 逐笔核对；页面会显示收发映射与结果。
* 私钥仅在本浏览器中用于本地签名，不会上传；开始前请导出并备份。
* 发送钱包余额不足付 Gas 时，该钱包的交易可能失败，可补齐后重试。
* 服务费与打包方式以页面显示为准，网络 Gas 另付。

## 常见问题

### Q: 发送钱包和接收地址数量必须相同吗？

**A:** 不需要。两者可以自由组合，按金额模式与「每个接收地址数量」决定发送关系。

### Q: 私钥支持哪些格式？

**A:** 仅支持 Ed25519 Sui 私钥（每行一个），可在钱包中导出后粘贴或上传文件。

### Q: 地址会重复吗？

**A:** 接收地址会自动去重，填写时无需手动处理。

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
