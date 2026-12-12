---
description: 使用代币的冻结权限，冻结或解冻单个或批量持币账户。
---

# Solana冻结账户教程

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)** <!-- tool-cta -->

冻结账户工具让持有冻结权限（Freeze Authority）的项目方，锁定指定用户的代币账户。账户被冻结后无法转入该代币，也无法转出，相当于链上“拉黑”。之后也可以随时解冻。支持 SPL 与 Token-2022 代币。

常见用途：发生黑客攻击或盗币时冻结被盗资产，防止继续转移；限制恶意用户、机器人对项目代币的操作。工具支持单个地址操作，也可以先筛选持币账户再批量执行。

## 准备事项

1. 创建代币时保留了冻结权限，并且当前连接的钱包就是冻结权限地址。如果冻结权限已放弃，则无法使用此功能。
2. 要冻结（或解冻）的目标地址：可以是持币钱包地址，也可以是代币账户地址。
3. 钱包内准备足够的 SOL 支付费用和链上网络费。页面右侧“操作摘要”会显示本次费用（截图中单个冻结为 0.05 SOL，批量冻结为 0.0001 SOL / 地址，以页面实际显示为准）。

## 操作步骤

### 1. 进入“冻结账户”页面并连接钱包

打开冻结账户页面：[https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

连接钱包，并在网络节点中选择 **Main**（主网）。

<figure><img src="../../.gitbook/assets/image (510).png" alt=""><figcaption><p>连接钱包并选择网络</p></figcaption></figure>

### 2. 选择操作方式：单个冻结 / 解冻

页面上方有两种方式：“冻结 / 解冻”用于处理单个地址；“批量冻结 / 解冻”用于筛选持币地址后批量处理（见第 4 步）。

单个操作时，点击“冻结 / 解冻”。它用于冻结或解冻一个持币钱包或代币账户。被冻结的账户无法转入该代币，也无法转出。

<figure><img src="../../.gitbook/assets/image (511).png" alt=""><figcaption><p>单个冻结</p></figcaption></figure>

### 3. 填写地址，执行“冻结”或“解冻”

先在“代币地址”中输入代币地址。加载后，右侧“操作摘要”会显示冻结权限地址，以及当前钱包是否拥有权限（显示“当前钱包拥有权限”时才能继续）。

<figure><img src="../../.gitbook/assets/image (513).png" alt=""><figcaption><p>输入代币地址</p></figcaption></figure>

然后在“操作地址”中依次完成：

1. **地址类型**：选择“持币钱包地址”或“代币账户地址”。
2. **地址**：输入要操作的地址。
3. **执行动作**：选择“冻结”或“解冻”。

填好后，右侧操作摘要会显示代币简称、目标地址持币量和冻结状态。核对无误后点击右侧按钮，并在钱包中确认交易。

<figure><img src="../../.gitbook/assets/image (514).png" alt=""><figcaption><p>选择地址类型、输入地址并选择执行动作</p></figcaption></figure>

### 4. 批量冻结 / 解冻

需要一次处理多个地址时，点击“批量冻结 / 解冻”。它会先筛选持币地址，再统一对选中的账户执行冻结或解冻。

<figure><img src="../../.gitbook/assets/image (512).png" alt=""><figcaption><p>批量冻结</p></figcaption></figure>

**① 输入代币地址**：与单个操作相同，先填入代币地址。

<figure><img src="../../.gitbook/assets/image (515).png" alt=""><figcaption><p>输入代币地址</p></figcaption></figure>

**② 选择地址类型和执行动作**：地址类型可选“持币钱包地址”或“持币账户地址”；执行动作选择“冻结”或“解冻”。

<figure><img src="../../.gitbook/assets/image (516).png" alt=""><figcaption><p>选择地址类型以及执行动作</p></figcaption></figure>

**③ 设置筛选条件（选填）**：可填写“持仓价值”（≥ 多少 SOL）和“代币余额”（≥ 多少）。持仓价值会按当前价格折算成持币数量；两项都填时，满足任一条件的地址都会保留。

<figure><img src="../../.gitbook/assets/image (517).png" alt=""><figcaption><p>持仓价值、代币余额选填</p></figcaption></figure>

**④ 填写白名单（选填）**：每行一个钱包地址。白名单里的地址不会被冻结。

<figure><img src="../../.gitbook/assets/image (519).png" alt=""><figcaption><p>白名单（排除项）</p></figcaption></figure>

**⑤ 生成冻结清单**：点击“查询持币钱包地址”，符合条件的地址会列入“黑名单”，并显示地址数量。请逐一核对清单，然后提交批量操作，并在钱包中确认交易。

<figure><img src="../../.gitbook/assets/image (521).png" alt=""><figcaption><p>查询持币钱包地址，生成冻结清单</p></figcaption></figure>

## 结果与注意事项

* 操作完成后，可以在单个操作中重新输入该地址，查看右侧“冻结状态”确认结果。
* 冻结只影响被冻结的账户，不影响代币整体流通。
* 批量冻结前请仔细核对黑名单和白名单，避免误冻结正常用户。误冻结的账户可以用“解冻”恢复。

## 常见问题

### Q: 什么是拉黑（冻结）功能？

**A:** 冻结账户是指暂时限制某个账户对该代币的转入和转出。账户被冻结后无法转入该代币，也无法转出或交易，直到被解冻。

### Q: 谁有权限冻结账户？

**A:** 只有持有该代币 Freeze（冻结）权限的钱包才能执行冻结操作。

### Q: 被冻结的账户还能接收代币吗？

**A:** 不能。账户被冻结后无法转入该代币，也无法转出。

### Q: 冻结账户后如何解冻？

**A:** 持有 Freeze 权限的钱包可以随时在本功能页面发起解冻：执行动作选择“解冻”即可。

### Q: 冻结账户会影响代币的正常流通吗？

**A:** 只影响被冻结的账户，不影响代币整体流通。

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
