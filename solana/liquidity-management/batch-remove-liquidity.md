---
description: 批量移除钱包内 PumpSwap LP 仓位；每个所选仓位服务费 0.001 SOL。
---

# Solana批量移除流动性教程

**[打开工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)** <!-- tool-cta -->

GTokenTool 的**批量移除流动性**工具会扫描当前钱包中的 **PumpSwap** LP 仓位并支持多选一键撤出。已锁仓部分不会被批量移除，需到期后到管理锁处理。

平台服务费为 **每个所选仓位 0.001 SOL**（页面摘要：`服务费 0.001 SOL × N`）。网络费另付。

## 准备事项

1. 持有 PumpSwap LP 的钱包（[Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），**Solana Mainnet**。
2. 按仓位数量预留 `0.001 SOL × 数量` + 网络费。
3. 若只需撤单一非 PumpSwap 池，请用[移除流动性](remove-liquidity.md)。

## 操作步骤

### 1. 打开批量移除页面并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="批量移除流动性空态"><figcaption><p>批量移除流动性（仓位 0 / 服务费 0.001 SOL × 0）</p></figcaption></figure>

### 2. 查看仓位概览与清单

连接后页面列出 LP 余额大于 0 的 PumpSwap 仓位，并区分可移除 / 部分锁仓 / 全部锁仓。锁仓中的 LP 不会进入批量移除。

### 3. 勾选要移除的仓位

每个仓位可独立勾选。批量页会撤出所选仓位的**全部** LP，不能只撤一部分；要部分撤请用单池移除页。

### 4. 确认摘要并签名

核对「已选中」「服务费 0.001 SOL × N」后点击操作并在钱包确认。每个池子通常是独立交易，钱包可能要求连续签名。

## 结果与注意事项

* 撤出的 SOL 与代币回到当前钱包。
* 锁仓 LP 需到期后在[管理锁](https://sol.gtokentool.com/zh-CN/locks/managementLock)领取/处理。

## 常见问题

### Q: 可以只选部分仓位吗？

**A:** 可以，按勾选框多选。

### Q: 为什么有多笔交易？

**A:** 每个池子单独上链；页面会逐笔发送。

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
