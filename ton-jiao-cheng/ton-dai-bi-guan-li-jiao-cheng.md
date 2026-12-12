---
description: 查看代币信息、转账，以及增发、销毁、更新元数据和放弃所有权。
---

# TON代币管理教程（查看、转账、增发、销毁、放弃所有权）

**[打开工具](https://ton.gtokentool.com/management)** <!-- tool-cta -->

管理代币页面会列出钱包持有或管理的 Jetton，点进代币详情可以看余额、总供应量、管理员和元数据。代币详情页还提供转账、增发、销毁、更新元数据和放弃所有权等操作；增发和放弃所有权各收 2 TON 平台服务费，Gas 另付。

## 准备事项

1. Tonkeeper 钱包（[Tonkeeper钱包安装教程](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)）。
2. 持有或管理目标代币的钱包；只查看代币信息时可以不连接钱包。
3. 目标代币的名称、简称或 Jetton 主合约地址。
4. 增发和放弃所有权各收 2 TON 服务费；转账、销毁、更新元数据只需链上 Gas，具体以钱包确认页为准。

## 操作步骤

### 1. 打开管理代币并连接钱包

打开页面：[https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

点击右上角「连接钱包」，选择 Tonkeeper 并确认。连接后，页面会列出钱包持有或管理的 Jetton。

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="管理代币列表"><figcaption><p>管理代币：列表、搜索和打开代币</p></figcaption></figure>

### 2. 找到代币

* **从列表进入：** 连接钱包后，在「代币列表」里按名称、简称或余额找到代币，点击进入详情。
* **按地址打开：** 在搜索框粘贴 Jetton 主合约地址，点「打开」，不连接钱包也可以查看代币信息。

### 3. 查看代币信息

代币详情页会显示代币名称、简称、总供应量、持币地址数、精度、管理员地址和元数据状态。管理员还会看到「增发」「编辑代币」「放弃所有权」等入口；右侧「我的钱包」可以直接转账。

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="代币详情页"><figcaption><p>红框：增发、编辑代币、放弃所有权</p></figcaption></figure>

### 4. 转账

在右侧「我的钱包」卡片填写：

* **收款人钱包地址**：TON 地址有多个版本，务必核对完整地址；
* **转账金额**：按代币精度填写，页面会显示可用余额。

点击「转账」，在 Tonkeeper 中确认交易。转账只收链上 Gas，平台不额外收费。

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="代币转账"><figcaption><p>红框：收款地址和转账金额，确认后点「转账」</p></figcaption></figure>

### 5. 管理员操作

代币详情页会根据当前钱包权限显示操作入口。不是管理员时，增发、编辑代币和放弃所有权不会出现。

#### 增发

点击顶部「增发」，输入要增加的数量，页面会提示平台服务费 2 TON，Gas 另付。点「提交」并在钱包确认后，总供应量增加。

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="增发代币"><figcaption><p>增发：输入数量，平台服务费 2 TON</p></figcaption></figure>

#### 更新元数据

点击「编辑代币」，可以替换 Logo、修改代币全称、简称和简介。确认无误后点「保存」，在钱包里确认交易。

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="编辑代币"><figcaption><p>编辑代币：替换 Logo、修改名称/简称/简介</p></figcaption></figure>

#### 放弃所有权

点击管理员地址旁的「放弃所有权」，弹窗会列出放弃后不能做的操作：修改 Logo、继续增发、修改名称和简介。确认后点「放弃」，平台服务费 2 TON，Gas 另付，操作不可逆。

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="放弃所有权"><figcaption><p>放弃所有权：确认后不可撤销</p></figcaption></figure>

#### 销毁

销毁会减少代币供应量，只需要链上 Gas；确认数量和代币合约后再签名。

## 结果与注意事项

* 转账或操作成功后，代币详情页的余额、总供应量和管理员状态会更新，也可以在 TON 区块浏览器核对交易。
* 增发和放弃所有权各收 2 TON 平台服务费；其他操作只收链上 Gas，具体以钱包确认页为准。
* 放弃所有权后，管理员会显示「所有权已放弃」，之后不能再增发、修改信息或重新拿回权限。
* 转账、销毁和放弃所有权都不可撤销，签名前核对地址、数量和代币合约。

## 常见问题

### Q: 管理页看不到我创建的代币？

**A:** 先确认连接的是创建或持有该代币的钱包；也可以直接粘贴 Jetton 主合约地址，点「打开」进入详情。

### Q: 增发和放弃所有权要多少钱？

**A:** 各收 2 TON 平台服务费，链上 Gas 另付，以钱包确认页显示的金额为准。

### Q: 放弃所有权后还能改代币信息吗？

**A:** 不能。放弃所有权不可逆，之后无法再增发或修改名称、简称、简介和 Logo。

### Q: 转账收平台服务费吗？

**A:** 不收，平台只收链上 Gas。确认收款地址和数量后，在钱包里确认即可。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
