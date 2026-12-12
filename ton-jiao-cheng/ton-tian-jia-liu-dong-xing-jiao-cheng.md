---
description: 给已有的 STON.fi 资金池添加流动性，按池子比例自动匹配另一侧。
---

# TON添加流动性教程

**[打开工具](https://ton.gtokentool.com/fluidity/add)** <!-- tool-cta -->

添加流动性工具用于往**已经存在**的 STON.fi 资金池里加池：选择交易对，输入任意一侧数量，页面会按当前池子比例自动匹配另一侧，确认后拿到 LP。适合在池子创建后继续加仓。

平台服务费为 **2 TON/钱包操作**，链上 Gas 另付；支持连接钱包，也支持导入私钥或助记词在本地签名。

## 准备事项

1. Tonkeeper 钱包（[Tonkeeper钱包安装教程](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)），或准备导入的私钥/助记词。
2. 目标池子已经存在，并且你知道要加池的交易对（例如 TON / USD₮）。
3. 钱包里有 TON 和对应的 Jetton，按池子比例准备两侧资产。
4. 平台服务费 2 TON/钱包操作，链上 Gas 另付。

## 操作步骤

### 1. 打开添加流动性页

打开页面：[https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="添加流动性"><figcaption><p>添加流动性页面</p></figcaption></figure>

### 2. 选择交易对

在「选择交易对」里确认基础代币和报价代币，并选择对应的 STON.fi 池子。

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="选择交易对"><figcaption><p>红框：确认 TON / USD₮ 等交易对</p></figcaption></figure>

### 3. 设置投入数量

在「设置投入数量」里填写其中一侧的数量：

* **自动计算**：填一侧，另一侧按当前池子比例自动匹配；
* **手动输入**：两侧都手动填，比例偏离池子较多时页面会提示。

加池后按你的 LP 份额获得 LP 代币。

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="设置投入数量"><figcaption><p>红框：在 TON 或 USD₮ 一侧填数量</p></figcaption></figure>

### 4. 核对交易预览

右侧「交易预览」会显示本次投入的两侧数量、预计获得的 LP、加池后的 LP 占比、滑点、服务费和网络 Gas。

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="交易预览"><figcaption><p>交易预览：投入数量、预计 LP、滑点和服务费</p></figcaption></figure>

### 5. 添加流动性

点击「添加流动性」，在钱包里确认交易。等待上链完成后，LP 会进入你的钱包，池子两侧储备同步增加。

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="添加流动性按钮"><figcaption><p>红框：连接钱包后点「添加流动性」</p></figcaption></figure>

## 结果与注意事项

* 钱包确认后，页面显示交易成功和 LP 数量，即表示添加完成；可以在 STON.fi 或 TON 区块浏览器核对。
* 两侧资产按池子当前比例匹配；只填一侧时，另一侧由页面自动计算。
* 平台服务费 2 TON/钱包操作，链上 Gas 另付；具体以页面和钱包确认页为准。
* 加池后 LP 的价值会随池中资产比例变化，包含无常损失因素；手续费收益体现在 LP 价值里。

## 常见问题

### Q: 两边数量必须价值相等吗？

**A:** 页面会按池子当前比例自动匹配另一侧，保持两侧价值大致相等；手动填写偏离比例较多时，页面会提示。

### Q: 添加流动性收多少服务费？

**A:** 平台服务费 2 TON/钱包操作，链上 Gas 另付，以钱包确认页显示的金额为准。

### Q: 加池后怎么撤出？

**A:** 使用 [TON移除流动性教程](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng)，选择 LP 仓位和撤出比例即可赎回两侧资产。

### Q: 收益从哪里来？

**A:** 来自池子的交易手续费，体现在 LP 代币价值增长里；页面不单独显示每日收益。

### Q: 可以给多个钱包加池吗？

**A:** 可以。页面支持钱包操作和私钥操作，导入多个钱包时每个钱包分别签名、分别计算服务费。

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
