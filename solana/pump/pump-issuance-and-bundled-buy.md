---
description: 在 Pump.fun 创建代币，并把创建钱包首买与导入钱包的买入放进同一个 Jito Bundle。
---

# PUMP发币和捆绑买入教程

**[打开工具](https://sol.gtokentool.com/zh-CN/pump/bundle)** <!-- tool-cta -->

打开「Pump 开盘并买入」后，你可以填写代币信息并上传 Logo，在创建 pump.fun 代币的同一笔 Jito Bundle 里完成创建钱包的首笔买入，以及（可选）多个导入钱包的买入。整捆交易原子执行：全部成功或全部失败。未连接钱包时，页面底部操作按钮显示为 **Connect**；连接后才会出现「立即创建」和贿赂小费档位。

## 视频教程

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。顶栏网络请确认为 **Solana Mainnet**。
2. 创建钱包内准备足够的 SOL，用于：创建钱包「购买数量」首买、平台服务费、Jito 小费（连接后设置）、网络费，以及可选的「提前生成代币合约」(0.08 SOL)。
3. 代币名称、简称、简介与 Logo（建议 256×256，png / jpg / jpeg / gif）。
4. 若启用「导入小号优先买入代币」，另备导入钱包及其各自买入金额；请勿在聊天或文档中粘贴私钥。
5. **费用（以页面当前显示为准）**：发行区写明每个地址 **0.02 SOL**，并由创建的钱包支付服务费。同页指南还写：VIP 为 0.001；开启「开盘并迁移买入」后改为 0.1 SOL 一口价。指南中的「单次地址上限」写 Pump 最多 16 个导入地址、LetsBonk 12 个，而表单发行区写「最多支持 12 个地址」——两者不一致时，请以你操作当下页面实际显示为准。

## 操作步骤

### 1. 打开 Pump 开盘并买入页面

打开：[https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

页面标题为「Pump 开盘并买入」。点击右上角 **Connect** 连接钱包，并确认网络为 **Solana Mainnet**。语言切换显示为「中文」。

<figure><img src="../../.gitbook/assets/pump-bundle-01-full-unconnected.png" alt="Pump 开盘并买入未连接整页"><figcaption><p>未连接时的整页：可见代币信息、代币图标、功能选项、其他钱包买入参数、代币合约与发行区；发行按钮为 Connect</p></figcaption></figure>

### 2. 填写代币信息并选择募集币种

在「代币信息」中填写：

* **代币全称**
* **代币简称**
* **购买数量 (SOL)**：这是创建钱包在开盘交易中的首买金额。页面说明：pump 发币所有代币都会加入流动性，你可以优先买入少部分代币，请确保发币钱包有相应余额。
* **简介**
* **募集币种**：SOL 或 USDC

<figure><img src="../../.gitbook/assets/pump-bundle-02-token-fields.png" alt="代币信息字段"><figcaption><p>填写代币全称、简称、购买数量，并选择募集币种 SOL 或 USDC</p></figcaption></figure>

### 3. 上传代币图标

在「代币图标」中拖入或点击上传 Logo。建议尺寸 256×256 像素；支持 png、jpg、jpeg、gif。若无法上传，可尝试切换网络。

<figure><img src="../../.gitbook/assets/pump-bundle-03-logo-upload.png" alt="代币图标上传区空状态"><figcaption><p>代币图标上传区：拖入或点击上传，推荐 256×256</p></figcaption></figure>

### 4. 按需打开功能选项

「功能选项」中可开关（默认关闭）：

* **添加联系方式 （选填）**
* **混乱模式**
* **持有者奖励**
* **开盘并迁移买入**

首次使用建议先保持后三项关闭，弄清费用与首买要求后再开启。打开「添加联系方式」后，可填写官网、电报、推特等空字段。

<figure><img src="../../.gitbook/assets/pump-bundle-04-options.png" alt="功能选项开关均关闭"><figcaption><p>功能选项：添加联系方式、混乱模式、持有者奖励、开盘并迁移买入</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/pump-bundle-07-contacts-empty.png" alt="添加联系方式展开后的空字段"><figcaption><p>打开「添加联系方式」后，可填写官网、电报、推特（选填）</p></figcaption></figure>

### 5. （可选）导入小号优先买入代币

在「其他钱包买入参数设置」中打开「导入小号优先买入代币」，按页面提示添加导入钱包并填写各自买入金额。服务费由创建钱包支付。

{% hint style="warning" %}
导入私钥仅用于在浏览器本地签名。请不要把私钥发给任何人，也不要在教程截图或聊天里暴露私钥。每个导入钱包的买入金额不要占满余额，需预留网络费。
{% endhint %}

<figure><img src="../../.gitbook/assets/pump-bundle-05-import-wallets-off.png" alt="导入小号优先买入代币开关关闭"><figcaption><p>「导入小号优先买入代币」关闭时的参数区；需要时再打开并按页面提示导入</p></figcaption></figure>

### 6. 核对费用与代币合约选项，连接后创建

「代币合约」可选「提前生成代币合约 (0.08 SOL)」。发行区写明：最多支持 12 个地址，所有服务费由创建的钱包支付；费用每个地址 0.02 SOL。

未连接时，发行按钮为 **Connect**。连接钱包后，按页面「怎么做」选择贿赂小费档位（指南示例：0.0001 / 0.0003 / 0.0008 或自定义），核对全部配置后点击「立即创建」，并在钱包中确认签名。结果弹窗会显示合约地址等信息（本教程不展示已签名结果截图）。

同页指南中的地址上限与表单「最多支持 12 个地址」可能不一致，请以你提交前页面实际文案为准。

<figure><img src="../../.gitbook/assets/pump-bundle-06-tip-and-fee.png" alt="发行区费用与页内指南"><figcaption><p>发行区费用说明，以及同页「如何在 pump.fun 上捆绑买入」指南中的地址上限与服务费说明</p></figcaption></figure>

## 结果与注意事项

* 创建与买入作为一个 Jito Bundle 提交：整包成功或整包失败。指南写明未上链时创建、买入、服务费和小费都不产生。
* 保存结果中的代币合约地址，可在 Solscan 或 Pump.fun 上核对。
* 放弃或写死的元数据（名称、简称等）创建后很难再改，提交前请再核对。
* 「混乱模式」「持有者奖励」「开盘并迁移买入」会改变费用与首买要求，开启前请读页面说明。

## 常见问题

### Q: 其他钱包是同时买入吗？

**A:** 是。创建代币、创建钱包首买、服务费和小费都在同一个 bundle 中提交；导入钱包的买单分组紧随其后。页面说明 bundle 会同时提交到多个 Jito block engine。

### Q: 一次开盘最多带多少个地址？

**A:** 表单发行区写「最多支持 12 个地址」。同页指南写 Pump 最多 16 个导入地址、LetsBonk 12 个。请以操作当下页面显示为准，不要超过你所看到的上限。

### Q: 服务费怎么算、由谁支付？

**A:** 发行区显示每个地址 0.02 SOL，由创建的钱包支付。同页 FAQ 还写 VIP 0.001；开启「开盘并迁移买入」后改为 0.1 SOL 一口价；提前生成合约另收 0.08 SOL。

### Q: 创建时的「购买数量」是什么？

**A:** 这是创建钱包的首买金额。创建钱包余额要覆盖首买、服务费、Jito 小费和网络费。

### Q: 整包失败会扣费吗？

**A:** 按页面指南，bundle 原子执行：没有上链时，创建、买入、服务费和小费都不产生。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
