---
description: 在 STON.fi 为 TON 代币创建流动性池并设置初始价格。
---

# TON创建流动性教程

**[打开工具](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

创建流动性工具用于在 STON.fi 上为 TON 和某个 Jetton 创建交易对：选择代币、填入两侧数量，第一笔存入的比例决定初始价格，确认后在钱包里签名即可建池并获得 LP。适合代币发行后第一次开盘。

平台服务费为 **2 TON/钱包操作**，链上 Gas 另付；支持连接钱包，也支持导入私钥或助记词在本地签名。

## 准备事项

1. Tonkeeper 钱包（[Tonkeeper钱包安装教程](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)），或准备导入的私钥/助记词。
2. 钱包里有足够的 TON 和要配对的 Jetton，两侧价值按你计划的开盘价准备。
3. 目标 Jetton 的主合约地址。
4. 平台服务费 2 TON/钱包操作，链上 Gas 另付；导入多个钱包时按钱包数量计费。

## 操作步骤

### 1. 打开创建流动性页

打开页面：[https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="创建流动性"><figcaption><p>创建流动性页面</p></figcaption></figure>

### 2. 准备钱包

* **已连接钱包**：直接使用右上角连接的钱包，不需要再填私钥；
* **私钥/助记词**：在钱包区导入，密钥只用于本地签名，不上传。

导入后页面会显示钱包地址和 TON 余额。

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="准备钱包"><figcaption><p>连接钱包或在下方导入私钥/助记词</p></figcaption></figure>

### 3. 选择 DEX

在「DEX 选择」里确认 **STON.fi**。目前只支持 STON.fi，其他 DEX 还在接入中。

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="选择 DEX"><figcaption><p>红框：选择 STON.fi</p></figcaption></figure>

### 4. 设置 Token A 和 Token B

* **Token A**：默认是 TON 原生币，填入要放入池子的 TON 数量；
* **Token B**：搜索或粘贴 Jetton 主合约地址，填入要放入池子的代币数量；
* 页面会根据两侧数量计算**预计初始价格**和**预计获得 LP**。

第一笔存入的比例就是池子的初始价格。例如放入 100 TON 和 10,000 个代币，初始价格就是 1 TON = 100 个代币。

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="设置 Token A/B"><figcaption><p>红框：选择 Token B，再填两侧数量</p></figcaption></figure>

### 5. 核对滑点与费用

* **滑点（%）**：默认 1%，预计获得的 LP 会按这个比例下调，作为最少拿到的 LP；
* **服务费**：每个钱包操作 2 TON，另付链上 Gas；
* 确认钱包里 TON 和 Jetton 余额充足。

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="滑点与费用"><figcaption><p>红框：滑点；下方是服务费说明</p></figcaption></figure>

### 6. 创建流动性

点击「创建流动性」，在钱包里确认交易。等待上链完成后，池子会出现在 STON.fi，LP 会进入你的钱包。

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="创建流动性按钮"><figcaption><p>红框：创建流动性；连接钱包并填完信息后按钮可用</p></figcaption></figure>

## 结果与注意事项

* 钱包确认后，页面显示池子信息和 LP 数量，即表示创建成功；可以在 STON.fi 或 TON 区块浏览器核对。
* 初始价格由第一笔存入比例决定；建池后可以通过添加/移除流动性和交易改变池子比例，但不能直接改价格。
* 平台服务费 2 TON/钱包操作，链上 Gas 另付；导入多个钱包时按钱包数量计费。
* 建池前确认代币合约地址和数量，创建后池子里的资产按份额锁定，撤出需要通过移除流动性操作。

## 常见问题

### Q: 初始价格怎么定？

**A:** 由第一笔存入的两侧数量比例决定。放入 100 TON 和 10,000 个代币，初始价格就是 1 TON = 100 个代币。

### Q: 创建池子要多少钱？

**A:** 平台服务费 2 TON/钱包操作，链上 Gas 另付，以钱包确认页显示的金额为准。

### Q: 和直接在 STON.fi 建池有什么区别？

**A:** 这里把选择代币、填数量、计算初始价格和 LP 放在一个页面，并支持导入钱包批量操作；平台收 2 TON/钱包操作服务费。直接在 STON.fi 操作不收取这笔服务费，但步骤更多。

### Q: 创建后还能改初始价格吗？

**A:** 不能直接改。价格由池子当前两侧资产比例决定，后续只能通过添加/移除流动性和交易改变比例。

### Q: 支持其他 DEX 吗？

**A:** 目前只支持 STON.fi，其他 DEX 还在接入中。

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
