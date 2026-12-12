---
description: 在统一创建流动性页选择 Raydium CPMM，无需 OpenBook，支持 Token-2022；平台服务费 0.08 SOL/池。
---

# Raydium CPMM 创建流动性（加池子）教程

**[打开工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)** <!-- tool-cta -->

GTokenTool 的**创建流动性池**工具把多平台建池收进同一页面：连接钱包后选择池类型「**CPMM**」，填写代币对与数量（或价格），签名即可上链。现网入口统一为 [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)，本篇只讲解 **CPMM** 流程。 平台服务费为 **0.08 SOL / 池**（建池时收取一次）。链上另计交易平台建池费/账户租金：约 **0.26–0.28 SOL** 链上建池成本量级（另加网络费），以页面为准。 Raydium **CPMM**（恒定乘积，新标准池）。页面说明：创建新 CPMM 时 Raydium 官方约收取 **0.2 SOL** 量级费用（含链上账户与 GAS 等，以页面为准）。

## 视频教程

{% embed url="https://youtu.be/LuwCsEjAEJg" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），并连接 **Solana Mainnet**。
2. 钱包预留平台服务费 **0.08 SOL / 池**，以及下文所述的链上建池费用；另留少量 SOL 付网络费。
3. 准备好要加池的**目标代币**（同质化 SPL 或 Token-2022；NFT 不可建池）与报价代币余额。
4. 除 0.08 SOL 平台费外，CPMM 链上建池费约 **0.26–0.28 SOL**（页面亦提示官方约 0.2 SOL 档），请按提交前显示预留。
5. 网络畅通（必要时使用 VPN/加速器）。

## 操作步骤

### 1. 打开创建流动性页面并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

右上角确认语言为中文、网络为 **Solana Mainnet**，点击「Connect」连接持有代币的钱包。

<figure><img src="../../.gitbook/assets/liq-07-createpool-cpmm.png" alt="CreatePool CPMM 空态"><figcaption><p>创建流动性池 · Raydium CPMM（费用：每次建池 0.08 SOL）</p></figcaption></figure>

### 2. 选择池类型「CPMM」

在页面顶部的池类型选项中点选 **CPMM**。不同选项对应不同 DEX / 池合约，仓位互不通用。

CPMM **不需要** OpenBook 市场 ID，费用通常低于旧版需手建市场的路径，并更适合 Token-2022。

### 3. 选择代币对并填写参数

* **基础代币数量**：目标代币数量
* **报价代币数量**：SOL 等计价侧数量
* **初始价格**：由数量比自动估算

### 4. 核对费用后点击创建并签名

页面费用行会显示平台服务费（**0.08 SOL / 池**）。确认初始价格与数量无误后，点击创建/确认按钮，在钱包中签名。

{% hint style="warning" %}
建池会立刻形成可交易池。首次请只用可承受损失的资金；Token-2022 若带有平台不支持的扩展，页面会在签名前拦截。
{% endhint %}

\### 5. 保存池子信息

创建成功后保存**池子地址**与交易签名，确认钱包已收到 LP 代币或仓位 NFT，再考虑追加流动性或锁仓/燃烧。

## 结果与注意事项

* 平台服务费 **0.08 SOL** / 池，另付链上建池费与网络费。
* 建池不是永久锁仓：之后可用[移除流动性](remove-liquidity.md)撤出；若要证明「撤不走」，请用[燃烧流动性](burn-liquidity.md)或[创建锁](../lock/create-lock.md)。
* 在 A 平台创建的仓位，不能在 B 平台入口里查到。

## 常见问题

### Q: 创建流动性池需要多少费用？

**A:** 平台按 **0.08 SOL / 池** 收取一次服务费。另加所选 DEX 的链上建池费/租金与网络费，详见本页「准备事项」与现网说明。

### Q: 支持 Token-2022 吗？

**A:** 支持同质化 SPL 与 Token-2022，但各交易平台只接受白名单扩展；不支持的扩展会在建池前被拒绝。NFT（精度 0、总量 1）不能建池。

### Q: 需要先创建 OpenBook 市场 ID 吗？

**A:** 选 **AMM V4** 时由建池流程自动创建，无需先填 Market ID。CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca 不使用 OpenBook 市场。

### Q: 建池会永久锁住代币吗？

**A:** 不会。你会得到 LP 或仓位 NFT，之后可以移除流动性。只有燃烧 LP 或使用锁仓工具才会限制取回。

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

