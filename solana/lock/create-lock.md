---
description: 在 Solana 上锁定 SPL / Token-2022 或 LP 至指定时间；创建费 0.02 SOL，到期领取 0.0001 SOL。
---

# 创建锁教程

**[打开工具](https://sol.gtokentool.com/zh-CN/locks/managementLock)** <!-- tool-cta -->

GTokenTool 的**创建锁**工具把指定数量的 SPL 或 Token-2022 代币（含 LP）转入专属锁仓账户，直到你设定的解锁时间。锁仓期间无法提前领取；这是**时间锁**，不提供价格保护。

平台服务费：**创建 0.02 SOL / 笔**（页面：`费用: 0.02 SOL`），另付网络费与锁仓账户租金。到期在**管理锁**领取时再收 **0.0001 SOL** + 网络费。

{% hint style="info" %}
文档树目前只有「创建锁教程」一页。本篇同时写清**创建锁**与**管理锁**两步；管理锁入口：https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），网络 **Solana Mainnet**。
2. 钱包内有要锁定的代币或 LP，并预留 **0.02 SOL** + 租金 + 网络费。
3. 想好锁名称（会写入链上元数据）与**未来的**解锁日期时间（按浏览器本地时间显示）。
4. 确认可以接受：到期前**不能**取消、缩短或提前领取；解锁为**一次性整笔**开放，不是按天释放。

## 操作步骤

### A. 创建锁

### 1. 打开创建锁页面并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

右上角确认中文与 **Solana Mainnet**，点击「Connect」。

<figure><img src="../../.gitbook/assets/lock-01-create-form.png" alt="创建锁空态表单"><figcaption><p>创建锁（未连接 / 费用: 0.02 SOL）</p></figcaption></figure>

### 2. 选择代币或 LP

在「代币或 LP」中从列表选择，或直接粘贴铸币地址。确认可用余额后再填数量。

### 3. 填写锁名称、锁定数量与解锁日期

* **锁名称**：便于之后在管理锁与链上记录中识别。
* **锁定数量**：按代币个数填写；可用 **25% / 50% / 75% / 100%** 快捷键，勿超过余额。
* **解锁日期**：选择未来的日期与时间；到期前无法领取。

{% hint style="warning" %}
仔细核对本地时区下的解锁时间。锁仓无法缩短或取消；操作前请再确认数量与资产类型（代币 vs LP）。
{% endhint %}

### 4. 签名部署

确认费用行 **费用: 0.02 SOL** 后提交，在钱包中支付服务费、网络费与租金。代币/LP 转入锁仓账户。保存交易签名。

### B. 管理锁（到期领取）

### 5. 打开管理锁并连接**同一**创建钱包

打开页面：[https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/lock-02-manage-form.png" alt="管理锁空态列表"><figcaption><p>管理锁（请连接钱包 / 费用: 免费）</p></figcaption></figure>

换一个钱包看不到同一批记录。查看与筛选**免费**；状态一般为锁定中 / 可领取 / 已领取。

### 6. 查找目标锁仓

可按代币或 LP 地址搜索，并按代币锁、LP 锁与状态筛选。核对锁定数量与解锁日期；只有显示「可领取」时才能领取——到期不会自动把资产转回钱包。

### 7. 到期后领取

点击领取并在钱包确认。领取转账收取 **0.0001 SOL** + 网络费。资产回到该锁对应的收款钱包；保存新交易签名并刷新列表确认状态变为已领取。

## 结果与注意事项

* 可锁：钱包中的任意 SPL / Token-2022，**包括 LP**（锁 LP 可证明到期前无法撤池）。
* 解锁规则：悬崖式一次性解锁，不是线性归属。
* 交易失败不收取创建服务费（以页面与链上结果为准）。
* 若目标是永久放弃撤池而非定时解锁，请改用[燃烧流动性](../liquidity-management/burn-liquidity.md)。

## 常见问题

### Q: 到期前可以取回吗？

**A:** 不可以。也不能取消或缩短锁仓。

### Q: 解锁是分批释放的吗？

**A:** 不是。到点后整笔一次开放领取。

### Q: 可以锁定 LP 吗？

**A:** 可以。LP 按普通 SPL 流程锁定。

### Q: 费用多少？

**A:** 创建 **0.02 SOL** + 租金与网络费；领取 **0.0001 SOL** + 网络费。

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
