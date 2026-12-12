---
description: 持币分红代币：交易税兑换成分红币按持仓发放，BSC 部署费 0.05 BNB
---

# 持币分红代币

**[打开工具](https://www.gtokentool.com/tokenfactory?chainId=56)** <!-- tool-cta -->

持币分红代币会把一部分买卖手续费兑换成指定的分红币，按持币权重发给达到最低持仓要求的持币者。持币越多、持有越久，分到的越多。

## 视频教程

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

分红来自真实交易，交易量决定分红多少；合约逻辑比标准代币复杂，交易 Gas 偏高。

## 准备事项

1. 一个 EVM 钱包：MetaMask 或任意支持目标网络的浏览器钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 费用：BSC 上持币分红代币的平台部署费为 **0.05 BNB**；其他网络以创建页显示的为准。链上 Gas 另付。
3. 代币信息：名称、符号、精度（默认 18）和发行总量。精度和总量上链后不能改。
4. 营销钱包：接收营销手续费的地址，可以点「使用当前钱包」快速填入。
5. 分红设置：交易所/路由、底池币和分红币。底池币、分红币请使用标准无税 ERC-20。

## 操作步骤

### 1. 选择网络并连接钱包

打开发币页 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在顶部网络菜单里选择网络，点右上角「连接钱包」，选 **Injected**（浏览器扩展钱包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择网络</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择持币分红并填写基础信息

在「选择代币类型」里点 **持币分红**，填写代币名称、符号、精度、发行总量和营销钱包地址。

<figure><img src="../.gitbook/assets/holder-form1-2026-12.png" alt=""><figcaption><p>选择持币分红并填写基础信息</p></figcaption></figure>

### 3. 填写交易对与分红设置

在「交易对与分红」里选择交易所/路由、底池币和分红币。分红币就是要发给持币者的代币，例如 BNB 或稳定币。

「功能选项」里打开「买卖手续费设置」，设置买入/卖出税以及分红比例；分红门槛等细节在展开后的设置里填写。分红类代币开启手续费后，买入和卖出分红手续费不能同时为 0，否则不会产生分红。

<figure><img src="../.gitbook/assets/holder-form2-2026-12.png" alt=""><figcaption><p>选择分红币并设置手续费</p></figcaption></figure>

### 4. 核对费用并部署

确认「本次平台部署服务费」为 **0.05 BNB**，钱包网络手续费另计。点「创建代币」，在钱包里核对网络、平台费和 Gas，确认交易后等待上链。

<figure><img src="../.gitbook/assets/holder-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 5. 部署完成后

页面给出合约地址和「代币管理」入口。代币要能买卖，还需要到建池工具添加流动性；有交易量后才会产生分红。

## 结果与注意事项

* 分红按持币权重分配，没达到最低持仓要求的地址分不到。
* 分红来自买卖手续费，交易量低时分红很少。
* 未被分配或兑换失败的手续费会回到营销钱包。
* 默认只对 DEX 买卖扣税；开启转账手续费后，钱包互转也会扣。
* 分红类合约 Gas 偏高，不适合在 Gas 昂贵的链上频繁交易。

## 常见问题

### Q: 怎么才能分到分红？

**A:** 持有代币并达到页面设置的最低持仓要求，交易产生手续费后按持仓权重自动分配。

### Q: 分红币可以换吗？

**A:** 分红币在部署时选定，部署后以合约和控制台显示的可改项为准。

### Q: 为什么没有分红？

**A:** 先确认代币有真实交易量、分红手续费没有设成 0，且持币量达到门槛。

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

