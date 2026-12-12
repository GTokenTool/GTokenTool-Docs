---
description: 在 Raydium 旧版（V2 / AMM）官方界面创建与移除流动性的辅助说明；推荐优先用 GTokenTool CreatePool。
---

# Raydium V2创建流动性 移除流动性教程

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/management)** <!-- tool-cta -->

本篇说明在 **Raydium 官方旧版流动性界面**（常称 V2 / 标准 AMM，依赖 OpenBook 市场）上加池与撤池的大致流程。若你主要使用 GTokenTool，更推荐直接走平台建池页，费用与步骤以现网为准。

## 准备事项

1. Phantom 等 Solana 钱包，网络主网。
2. 目标代币一般需已**放弃冻结权限**（否则官方创池可能报 `freeze authority enabled`）。可在 [代币管理](https://sol.gtokentool.com/zh-CN/Token/management) 操作。
3. 若走官方旧版 V2 路径，通常需要先有 **OpenBook Market ID**。在 GTokenTool 上请优先用 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) 选 **AMM V4**（流程会自动创建市场，不必再单独维护「创建/查询市场 ID」文档页）。
4. 预留官方创池费、市场租金与网络费（数额随 Raydium/OpenBook 配置变化，以各页面显示为准）。

## 操作步骤

### 方案推荐：GTokenTool 一站式建池

打开 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)，选择 **AMM V4**（或 CPMM 等），按[流动性管理](../liquidity-management/)下对应教程操作。平台服务费为 **0.08 SOL / 池**。

### 官方 V2 界面加池（辅助）

1. 准备好 Market ID 后打开 Raydium 流动性相关页面（官方域名与入口可能调整，请以 [raydium.io](https://raydium.io) 当前导航为准；旧文档常见 `v2.raydium.io/pools`）。若未及时保存 Market ID，也可在 Solana 浏览器搜索创建哈希，在交易详情里寻找：

<figure><img src="../../.gitbook/assets/image (328).png" alt=""><figcaption></figcaption></figure>

2. 连接钱包 → 创建池子 → 填入 OpenBook 市场 ID。

<figure><img src="../../.gitbook/assets/image (340).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (330).png" alt=""><figcaption></figcaption></figure>

3. 设置两侧数量与启动时间 → 确认初始化。通常需在钱包中批准**多笔**交易；漏签会导致失败。

<figure><img src="../../.gitbook/assets/image (331).png" alt=""><figcaption></figcaption></figure>

4. 保存 AMM / 池子 ID。开盘时间未到时，界面可能暂时看不到仓位。

### 官方界面移除流动性

1. 在 Raydium「流动性 / Portfolio」中找到自己的仓位。

<figure><img src="../../.gitbook/assets/image (1).avif" alt=""><figcaption></figcaption></figure>

2. 选择移除，输入 LP 数量或比例（MAX 为全部）→ 钱包确认。

<figure><img src="../../.gitbook/assets/image (332).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (2).avif" alt=""><figcaption></figcaption></figure>

也可用 GTokenTool [移除流动性](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)（服务费 **0.005 SOL**）。

## 结果与注意事项

* 官方 UI 偶发卡顿属常见情况；长时间无响应可刷新、换节点或改用 GTokenTool。
* 「锁池」在 Solana 上常见做法是[燃烧 LP](../liquidity-management/burn-liquidity.md)或[创建锁](../lock/create-lock.md)，而非中心化锁仓平台那套。

## 常见问题

### Q: 提示 base token freeze authority enabled？

**A:** 先放弃冻结权限再创池。

### Q: 提示 base lot size is zero？

**A:** 报价侧余额不足或数量过低，请提高报价代币数量。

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
