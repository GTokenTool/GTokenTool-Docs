---
description: 在 Meteora 官方界面或 GTokenTool 创建 DLMM / DAMM 流动性并撤出的辅助教程。
---

# Meteora swap加池子/撤池子教程

**[打开工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)** <!-- tool-cta -->

Meteora 提供 Solana 上的流动性基础设施（含动态池、DLMM 等）。创建池后，代币有机会被 Jupiter 等聚合器路由（是否展示取决于 Jupiter 规则与池子质量）。

## 准备事项

1. Solana 钱包与足够的目标代币、报价代币（SOL/USDC 等）。
2. 若希望更容易被聚合器收录，需满足对方对流动性规模等要求（以 Jupiter 文档为准）。
3. 也可直接用 GTokenTool CreatePool 选择 **DLMM** 或 **DAMM V2**。

## 操作步骤

### 推荐：GTokenTool

打开 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)，选择 **DLMM** 或 **DAMM V2**，按对应教程填写。平台费 **0.08 SOL / 池**。

### 官方界面（辅助）

1. 打开 Meteora 应用：[https://app.meteora.ag](https://app.meteora.ag)（池类型入口以官网导航为准）。找到 Create Pool / 创建池：

<figure><img src="../../.gitbook/assets/image (405).png" alt=""><figcaption></figcaption></figure>

2. 选择 Create Pool / 创建池，按项目选择池类型（波动池 / 稳定池等；部分 meme 选项可能永久锁流动性，请读清说明）。

<figure><img src="../../.gitbook/assets/image (406).png" alt=""><figcaption></figcaption></figure>

3. 选择 Base（你的代币）与 Quote（SOL/USDC 等），输入初始数量以确定价格。

<figure><img src="../../.gitbook/assets/image (407).png" alt=""><figcaption></figcaption></figure>

4. 钱包确认后进入池子页，可用 Deposit / Withdraw / Swap 管理。

<figure><img src="../../.gitbook/assets/image (311).png" alt=""><figcaption></figcaption></figure>

### 撤池

在官方池子页选 **Withdraw**，或用 GTokenTool [移除流动性](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)（DAMM V2 等需选对池类型）。

## 常见问题

### Q: 一定要满 500 美元流动性吗？

**A:** 那是旧文档对「更易上 Jupiter」的经验门槛，不是链上硬性创池条件；以 Jupiter 最新上币/路由要求为准。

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
