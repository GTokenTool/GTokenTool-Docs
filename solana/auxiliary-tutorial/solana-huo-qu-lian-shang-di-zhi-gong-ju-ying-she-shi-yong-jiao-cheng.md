---
description: 理解 Solana 常见链上地址类型，并用浏览器/工具核对 mint、ATA、池子与交易签名。
hidden: true
---

# solana获取链上地址工具映射使用教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant)** <!-- tool-cta -->

在 Solana 上操作发币、加池、锁仓时，会遇到多种「地址」：钱包地址、代币 mint、关联代币账户（ATA）、流动性池、Market ID、交易签名等。弄清映射关系，能减少转错账户、找错池子的问题。

## 视频教程

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## 准备事项

1. 浏览器打开 [Solscan](https://solscan.io) 或 [Solana Explorer](https://explorer.solana.com)。
2. 准备好要核对的字符串（从 GTokenTool 成功弹窗或钱包活动复制）。
3. 网络选择 **Mainnet**。

## 操作步骤

### 1. 分清常见地址类型

| 类型                 | 是什么              | 典型用途                                 |
| ------------------ | ---------------- | ------------------------------------ |
| 钱包地址               | 用户账户             | 收款、连接 DApp                           |
| Mint               | 代币「合约」标识         | 发币结果、加池选币                            |
| ATA                | 某钱包下某 mint 的代币账户 | 持仓、租金回收                              |
| 池子 / AMM ID        | 流动性池账户           | 交易、撤池、燃烧                             |
| OpenBook Market ID | 订单簿市场（若仍出现）      | 旧版官方 AMM；GTokenTool AMM V4 建池时通常自动创建 |
| 交易签名 (signature)   | 一笔交易的 ID         | 在浏览器查详情                              |

### 2. 在区块浏览器中粘贴查询

把地址或签名贴到 Solscan 搜索框：

* Mint 页可看供应量、权限、持有人。
* 交易页可看指令列表、内部账户（常能找到新创建的市场或池账户）。
* 账户页可看 token 余额与 owner。

### 3. 与 GTokenTool 页面对照

* 发币成功 → 保存 **mint**。
* CreatePool 成功 → 保存 **池子地址 / LP**（若交易详情里出现 Market 账户也可一并保存）。
* 锁仓 → 在管理锁与交易详情中核对锁账户。
* 租金回收、迁移等工具操作的是 **ATA / 代币账户**，不是 mint 本身。

### 4. 本地钱包助手（可选）

若使用 [本地钱包助手](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant)，仅在可信设备保存加密私钥，便于多工具调用；仍须自行备份。

## 结果与注意事项

* Solana 地址为 Base58，长度多为 32–44 字符量级；**改动一位仍可能「像」有效地址但无法找回**，转账前务必完整核对。详见[地址使用注意事项](../solana-basic-knowledge/precautions-for-using-solana-addresses.md)。
* 不要向「池子地址」随意转代币充值；加池必须走官方/工具的加池指令。

## 常见问题

### Q: 为什么视频里的入口和现在不一样？

**A:** 产品改版后部分工具已合并（例如建池统一到 CreatePool）。以现网 URL 与本页表格为准，视频作概念参考。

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
