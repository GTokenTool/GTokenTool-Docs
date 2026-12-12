---
description: 持币生息（复利）代币：持币余额按每日利率复利增长，BSC 部署费 0.05 BNB
---

# 持币生息（复利）代币

**[打开工具](https://www.gtokentool.com/tokenfactory?chainId=56)** <!-- tool-cta -->

持币生息（复利）代币在设定的时间内，让持币余额按每日利率持续复利增长：余额随时间自动变多，到期后停止增长并保持最终值，不会回落到本金。

## 视频教程

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

适合有明确长期持有激励的项目。复利参数可以部署时就设，也可以先不开、之后在代币控制台补设；开始复利之后参数锁定。

## 准备事项

1. 一个 EVM 钱包：MetaMask 或任意支持目标网络的浏览器钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 费用：BSC 上持币生息代币的平台部署费为 **0.05 BNB**；其他网络以创建页显示的为准。链上 Gas 另付。
3. 代币信息：名称、符号、精度（默认 18）和发行总量。精度和总量上链后不能改。
4. 营销钱包：接收营销手续费的地址，可以点「使用当前钱包」快速填入。
5. 复利参数：每日利率、生效起始时间和有效天数；不开启时部署后不产生利息。

## 操作步骤

### 1. 选择网络并连接钱包

打开发币页 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在顶部网络菜单里选择网络，点右上角「连接钱包」，选 **Injected**（浏览器扩展钱包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择网络</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择持币生息并填写基础信息

在「选择代币类型」里点 **持币生息（复利）代币**，填写代币名称、符号、精度、发行总量和营销钱包地址。

<figure><img src="../.gitbook/assets/interest-form1-2026-12.png" alt=""><figcaption><p>选择持币生息并填写基础信息</p></figcaption></figure>

### 3. 设置复利与手续费

在「功能选项」里打开「复利设置」：填写每日复利利率、生效起始时间和有效天数；到期后余额停止增长并保持最终值。

再按需设置买入/卖出税和营销回流等参数。复利类代币的交易逻辑更复杂，Gas 也会比标准代币高。

<figure><img src="../.gitbook/assets/interest-form2-2026-12.png" alt=""><figcaption><p>设置复利参数和手续费</p></figcaption></figure>

### 4. 核对费用并部署

确认「本次平台部署服务费」为 **0.05 BNB**，钱包网络手续费另计。点「创建代币」，在钱包里核对网络、平台费和 Gas，确认交易后等待上链。

<figure><img src="../.gitbook/assets/interest-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 5. 部署完成后

页面给出合约地址和「代币管理」入口。代币要能买卖，还需要到建池工具添加流动性。

## 结果与注意事项

* 开始复利之前可以修改参数；一旦开始复利就锁定，不能再改。
* 关闭复利只是停止产生利息，之后仍可重新开启。
* 到期后余额停止增长并保持最终值，不会回落到本金。
* 部署时不开复利，之后可以在代币控制台补设。
* 复利类合约 Gas 偏高，不适合在 Gas 昂贵的链上频繁交易。

## 常见问题

### Q: 复利开始后还能改利率吗？

**A:** 不能。开始复利前可以改，开始后参数锁定。

### Q: 关闭复利会怎样？

**A:** 只是停止产生利息，余额保持当前值，之后还能重新开启。

### Q: 到期后会怎样？

**A:** 到期后停止增长，余额保持最终值，不会回落到本金。

### Q: 发完就能交易吗？

**A:** 不能。需要先到建池工具添加流动性，代币才能买卖。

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

