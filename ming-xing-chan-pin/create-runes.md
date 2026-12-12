---
description: 用固定单价发行打新，支持转账即铸造，或只允许币安 AI 专属钱包参与。
---

# 创建打新（符文 / 铭文）

**[打开工具](https://www.gtokentool.com/createInscription?chainId=56)** <!-- tool-cta -->

打新（也常被叫作符文、铭文）是一种“转账即铸造”的发行方式：用户给合约地址转一笔原生币，合约按「单价 × 份数」立刻把代币发到用户地址，不用授权、不用等第二笔。

GTokenTool 的打新工具把这个过程做成了一张表单：填代币地址、单价、每份数量和收款地址即可部署。支持**普通打新**和**币安 AI 专属**两种参与方式，并可选设置总铸造数量与单地址上限。



支持两种参与方式：**普通打新**任何钱包都可以参与；**币安 AI 专属**只接受持有 Binance Agent ID 的钱包，网页只提供复制给币安 AI 的指令，目前仅支持 BNB Chain 主网和测试网。



## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），钱包里准备少量原生币支付部署费与 Gas。
2. 要用来发行的 ERC-20 代币，并且创建者钱包持有足够数量：
   * 打新会按用户铸造的份数把代币发给用户，创建者需要先授权代币给即将部署的合约。
   * 建议按「总铸造数量 × 每份数量」准备，未设置总量时至少准备足够覆盖实际售卖的数量。
3. 代币交易需要关闭。否则用户可以先把打新里的代币加池套利，再回来参与。
4. 代币所有权不能丢失，否则合约可能无法正常发放。

## 操作步骤

### 1. 连接钱包并选择网络

打开 [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56)，在右上角连接钱包。页面顶部的网络就是本次部署使用的链，切换网络后服务费与可用功能会跟着变化。

<figure><img src="../.gitbook/assets/mx-runes-form.png" alt=""><figcaption><p>填写打新参数</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-ai.png" alt=""><figcaption><p>选择币安 AI 专属</p></figcaption></figure>

### 2. 填写打新参数

<figure><img src="../.gitbook/assets/mx-runes-form.png" alt=""><figcaption><p>填写代币地址、单价、每份数量与收款地址</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-ai.png" alt=""><figcaption><p>普通打新或币安 AI 专属</p></figcaption></figure>

以 BNB Chain 为例，填写：

* **代币地址（BNB 计价）**：要发行的 ERC-20 代币合约地址。填入后页面会自动读取名称、简称和精度。
* **单价**：用户铸造一份需要支付多少 BNB。
* **每份数量**：一份对应多少个代币。按代币精度换算，例如代币精度为 18，填 `10000` 表示一份 1 万个。
* **收款地址**：用户铸造时支付的 BNB 会实时进入这个地址。

### 3. 高级设置（可选）

打开「高级：设置总铸造数量与单地址上限」后，可以限制：

* **总铸造数量（份）**：一共能铸造多少份。
* **单地址铸造上限（份）**：每个地址最多能铸造多少份，用来防止单个地址抢完。

<figure><img src="../.gitbook/assets/mx-runes-advanced.png" alt=""><figcaption><p>设置总量与单地址上限</p></figcaption></figure>

### 4. 核对费用并创建

页面底部会显示：

* **部署服务费**：按当前链计价，以页面显示为准。
* **平台手续费**：按打新销售额收取 2%。
* **打新要准备的代币数量**：按当前总量和每份数量计算。

确认无误后点击 `确认创建`，在钱包里支付部署费和 Gas。部署成功后打新会立即开放铸造。

<figure><img src="../.gitbook/assets/mx2-runes-submit.png" alt=""><figcaption><p>核对部署费后点提交，在钱包里确认</p></figcaption></figure>

## 结果与注意事项

* 每个打新都有自己的详情页，可以直接把链接发给用户参与。
* 在 [我的打新](https://www.gtokentool.com/createInscription/list?chainId=56) 可以查看已售进度，并随时 `关闭铸造` 或 `开启铸造`。关闭后不再接受新的铸造，已经发出去的代币不受影响。
* 全部项目会出现在 [打新列表](https://www.gtokentool.com/fwlist)，用户可以按代币地址搜索。

<figure><img src="../.gitbook/assets/mx-runes-mine.png" alt=""><figcaption><p>在「我的打新」管理铸造状态</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-list.png" alt=""><figcaption><p>打新列表</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-runes-detail.png" alt=""><figcaption><p>用户看到的打新详情页</p></figcaption></figure>

## 常见问题

### Q: 打新、符文、铭文是同一个东西吗？

**A:** 在本平台里指的是同一类产品：固定单价、转账即铸造。页面统一叫“打新”，老用户也常叫“符文”或“铭文”。

### Q: 用户支付的钱会经过平台吗？

**A:** 不会。用户铸造时支付的原生币会实时进入你填的收款地址，平台只按销售额收取 2% 手续费。

### Q: 创建后还能改单价、每份数量或总量吗？

**A:** 不能。这些参数写在合约里，创建后只能开关铸造。需要改参数只能重新创建一个打新。

### Q: 为什么一定要关闭代币交易？

**A:** 打新合约按固定单价发币。如果代币已经在池子里交易，用户可以先在池子买入再参与打新，或把打新拿到的代币立刻砸回池子套利，打新价格就失去意义。

### Q: 普通打新和币安 AI 专属有什么区别？

**A:** 普通打新任何钱包都能直接转账参与；币安 AI 专属在合约层只接受持有 Binance Agent ID 的钱包，网页只提供复制给币安 AI 的指令，不显示直接铸造按钮。

### Q: 创建失败一般是什么原因？

**A:** 常见原因是钱包原生币不够支付部署费、代币余额或授权不足、代币仍可交易，或填写的地址不是 ERC-20 合约。页面会在提交前直接列出原因。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
