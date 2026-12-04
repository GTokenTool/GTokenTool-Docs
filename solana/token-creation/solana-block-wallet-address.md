---
icon: lock-hashtag
---

# Solana冻结账户教程

## 📌核心摘要

* **功能定位**：Solana 代币**定向风控与合规工具**。它允许项目方利用“冻结权限”，强制锁定特定用户的代币账户，使其无法进行转账或交易，从而实现链上“拉黑”效果。
* **核心价值（精准打击）**：
  * **资产保全**：当发生黑客攻击或盗币事件时，可迅速冻结被盗资产，阻断黑客的洗钱路径，防止资产被转移。
  * **合规制裁**：用于制裁恶意用户、机器人或受制裁实体，阻止其继续持有或交易项目代币，维护社区生态健康。
  * **市场维护**：防止特定大户（巨鲸）砸盘或进行恶意操纵，保护代币价格稳定。
* **操作前置条件**：
  * **关键权限**：创建代币时必须**保留“冻结权限”**。若权限已放弃，则无法执行此操作。
  * **目标锁定**：需获取目标用户的**代币账户地址**（而非钱包主地址），这是执行冻结的直接对象。
  * **资金准备**：操作钱包内需有足够的 SOL 用于支付链上交易 Gas 费。

## 权限管理操作步骤

### 1. 进入“冻结账户”

进入代币列表页面：[https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

连接好钱包，选择 Main 网络节点。

<figure><img src="../../.gitbook/assets/image (510).png" alt=""><figcaption><p>连接钱包并选择网络</p></figcaption></figure>

### 2. 单个地址冻结

冻结或解冻一个持币钱包或代币账户。被冻结的账户无法转账或接收该代币。

<figure><img src="../../.gitbook/assets/image (511).png" alt=""><figcaption><p>单个冻结</p></figcaption></figure>

### 3. 进行”冻结“或”解冻“操作

输入代币地址

<figure><img src="../../.gitbook/assets/image (513).png" alt=""><figcaption><p>输入代币地址</p></figcaption></figure>

选择地址类型，输入冻结地址，选择执行动作“拉黑”或“解冻”

<figure><img src="../../.gitbook/assets/image (514).png" alt=""><figcaption></figcaption></figure>



### 4. 批量地址冻结

筛选持币地址后，统一对选中的账户执行冻结或解冻。

<figure><img src="../../.gitbook/assets/image (512).png" alt=""><figcaption><p>批量冻结</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (515).png" alt=""><figcaption><p>输入代币地址</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (516).png" alt=""><figcaption><p>选择地址类型以及执行动作</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (518).png" alt=""><figcaption><p>持仓价值代币余额选填</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (520).png" alt=""><figcaption></figcaption></figure>

点击查询持币钱包地址

<figure><img src="../../.gitbook/assets/image (521).png" alt=""><figcaption></figcaption></figure>

## ❓常见问题 FAQ

### Q: 什么是拉黑（冻结）功能？

**A:** 冻结账户是指暂时限制某个钱包地址对代币的转账和交易权限。

### Q: 谁有权限冻结账户？

**A:** 只有持有代币 Freeze 权限的账户才能执行冻结操作。

### Q: 被冻结的账户还能接收代币吗？

**A:** 可以，冻结只限制转出和交易，不影响接收。

### Q: 冻结账户后如何解冻？

**A:** 持有 Freeze 权限的账户可以随时在这个功能页面发起解冻操作。

### Q: 冻结账户会影响代币的正常流通吗？

**A:** 只影响被冻结的账户，不会影响整体代币流通。

### 🤝 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **📚 官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **💻 开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> ⚠️ 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
