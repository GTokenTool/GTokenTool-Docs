---
description: 在 Raydium 标准/CPMM 等官方界面加撤池的辅助说明，并对照 GTokenTool CreatePool。
---

# Raydium V3添加流动性 移除流动性教程

**[打开工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)** <!-- tool-cta -->

「Raydium V3」在社区文档里常指\*\*无需自建 OpenBook、费用更低的标准池（CPMM 等）\*\*路径。具体按钮文案以 Raydium 官网当前 UI 为准；在 GTokenTool 上对应 CreatePool 的 **CPMM**（以及 CLMM 等）选项。

## 视频教程

{% embed url="https://youtu.be/AEkgk44asBI" %}

## 准备事项

1. Solana 钱包；代币按 Raydium 要求处理冻结/铸币权限（常见需放弃冻结）。
2. 预留建池费（官方 CPMM 常见约 **0.2 SOL** 量级）与网络费；GTokenTool 另收平台 **0.08 SOL / 池**。
3. 了解：部分第三方狙击/看板工具对 CPMM/CLMM 支持不完整。

## 操作步骤

### 推荐：GTokenTool

1. 打开 [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)。
2. 选择 **CPMM**（标准恒定乘积）或 **CLMM**。
3. 填写代币对与数量/价格 → 签名。详见 [Raydium CPMM 教程](../liquidity-management/raydium-cpmm-create-liquidity.md)、[CLMM 教程](../liquidity-management/raydium-clmm-create-liquidity.md)。

### 官方界面加池（辅助）

1. 打开 [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/)（或官网导航中的流动性入口），连接钱包。可点击右上角设置切换语言：

<figure><img src="../../.gitbook/assets/image (327).png" alt=""><figcaption></figcaption></figure>

2. 选择创建 → 标准 AMM / CPMM（集中流动性请选 CLMM，操作更复杂）。

<figure><img src="../../.gitbook/assets/image (317).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (318).png" alt=""><figcaption></figcaption></figure>

3. 填写代币数量、报价数量、开盘时间与初始价格 → 初始化并钱包确认。

<figure><img src="../../.gitbook/assets/image (319).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (320).png" alt=""><figcaption></figcaption></figure>

关于开盘时间，Raydium 通常提供 UTC 与本地时区对照：

<figure><img src="../../.gitbook/assets/image (321).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (322).png" alt=""><figcaption></figcaption></figure>

4. 保存成功提示中的池子信息。

<figure><img src="../../.gitbook/assets/image (323).png" alt=""><figcaption></figcaption></figure>

### 移除流动性

* 官方：在 Portfolio / 我的仓位中找到标准池，按比例移除。

<figure><img src="../../.gitbook/assets/image (324).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* 或使用 GTokenTool [移除流动性](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)。

若设置了未来开盘时间，开盘前可能看不到仓位。

## 常见问题

### Q: V3/CPMM 相对旧 V2 的优点？

**A:** 一般不必手建 Market ID，创池成本更低，更易支持 Token-2022。缺点是部分旧工具链可能未适配。

### Q: 没有关闭冻结权限？

**A:** 到 [代币管理](https://sol.gtokentool.com/zh-CN/Token/management) 放弃冻结后再试；仍失败可清缓存或换网络重试。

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
