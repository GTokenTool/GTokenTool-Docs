---
description: Sui 链中转转账：多级新钱包中转，隐藏链上资金路径。
---

# Sui链中转转账教程

**[打开工具](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)** <!-- tool-cta -->

GTokenTool 批量分发的「中转转账」模式通过**多级新钱包中转**，把 SUI 从来源钱包逐级转到最终接收地址，避免最终地址与来源地址直接关联。中转仅支持 SUI，中转次数可设为 1–500 跳。

服务费按中转地址与跳数计算（页面示例：每 100 个中转地址约 10 SUI），每跳还需预留网络 Gas；到账金额会低于输入金额，以页面预估为准。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 来源钱包（已连接），或来源钱包私钥。
3. 足够的 SUI：金额 + 服务费 + 每跳 Gas。
4. 最终接收地址。

## 操作步骤

### 1. 打开中转转账页面

中转转账：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

右上角确认网络为「主网」，也可以从右侧「本模块」切换过来。页面按「生成 → 复核 → 中转」三步进行。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 选择来源与代币

* **来源**：选择「钱包」（连接钱包）或「私钥」；
* **代币**：中转仅支持 SUI。

### 3. 填写金额与中转次数

* **金额**：进入第一个中转钱包的数量；
* **中转次数**：可选 10 / 50 / 100 / 200 / 500，或自定义（1–500）。次数越多，耗时与 Gas 越高。

### 4. 填写最终接收地址并查看预估

输入最终接收地址（接收剩余 SUI 的最终地址），页面会显示预估：

<figure><img src="../.gitbook/assets/batch-relay-settings.png" alt="中转设置与预估"><figcaption><p>中转设置：来源、金额、次数、接收地址与预估</p></figcaption></figure>

* **服务费**：按中转地址与跳数计；
* **Gas 扣除**：按链上实际 Gas；
* **最高到账金额**：每次中转扣除实际 Gas 后的到账金额。

### 5. 生成中转地址并逐级中转

点击「生成中转地址」，浏览器会本地生成多级中转钱包。开始转账前请导出并妥善保存中转钱包私钥；随后按页面提示逐级签名完成中转。

## 结果与注意事项

* 每跳中转都会扣除实际 Gas，最终到账金额低于输入金额；次数越多、Gas 越高。
* 中转钱包在本地生成，请务必在开始前导出并保存私钥，否则无法找回。
* 服务费按中转地址与跳数计算（页面示例：每 100 个中转地址约 10 SUI），以页面预估为准。
* 仅支持 SUI；来源钱包余额不足时可能中途失败。

## 常见问题

### Q: 中转怎么收费？

**A:** 按中转地址与跳数计费（每 100 个中转地址约 10 SUI），每跳另需预留网络 Gas；最终到账会低于输入金额。

### Q: 中转钱包的私钥需要保存吗？

**A:** 需要。中转钱包在浏览器本地生成，开始前请导出并妥善保存。

### Q: 中转次数可以改吗？

**A:** 可以，支持 1–500 跳；次数越多耗时与 Gas 越高。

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
