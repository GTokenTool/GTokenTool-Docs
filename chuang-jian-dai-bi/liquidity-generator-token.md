---
description: 营销回流代币：交易税自动进入营销钱包并回流流动性，BSC 部署费 0.05 BNB
---

# 营销回流代币

**[打开工具](https://www.gtokentool.com/tokenfactory?chainId=56)** <!-- tool-cta -->

营销回流代币会从买卖交易中收取手续费，自动进入营销钱包、回流到流动性池，也可以选择销毁。营销资金随真实交易自动累积，不依赖每次手动收款，适合需要长期推广预算的项目。

## 视频教程

{% embed url="https://youtu.be/St1s7sSG4ug" %}

买入和卖出税率可以分别设置；回流部分会继续补充池子，让流动性随交易量变厚。

## 准备事项

1. 一个 EVM 钱包：MetaMask 或任意支持目标网络的浏览器钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 费用：BSC 上营销回流代币的平台部署费为 **0.05 BNB**；其他网络以创建页显示的为准。链上 Gas 另付。
3. 代币信息：名称、符号、精度（默认 18）和发行总量。精度和总量上链后不能改。
4. 营销钱包：接收营销手续费的地址，可以点「使用当前钱包」快速填入。
5. 交易对：交易所/路由和底池币，建议使用标准无税 ERC-20。

## 操作步骤

### 1. 选择网络并连接钱包

打开发币页 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在顶部网络菜单里选择网络，点右上角「连接钱包」，选 **Injected**（浏览器扩展钱包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择网络</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择营销回流代币并填写基础信息

在「选择代币类型」里点 **营销回流代币**，填写代币名称、符号、精度、发行总量和营销钱包地址。

<figure><img src="../.gitbook/assets/marketing-form1-2026-12.png" alt=""><figcaption><p>选择营销回流代币并填写基础信息</p></figcaption></figure>

### 3. 填写交易对与功能选项

在「交易对与分红」里选择交易所/路由和底池币，例如 PancakeSwap V2 + BNB。回流手续费会自动加回这个池子。

「功能选项」按需打开：开盘设置、买卖手续费设置（营销/回流/销毁比例）、杀机器人、增加持币地址、开启限购、转账手续费、推荐返利。不开启「买卖手续费设置」时不收买卖税，前述限购等选项也不生效。

<figure><img src="../.gitbook/assets/marketing-form2-2026-12.png" alt=""><figcaption><p>选择交易对，按需配置手续费与功能</p></figcaption></figure>

### 4. 核对费用并部署

确认「本次平台部署服务费」为 **0.05 BNB**，钱包网络手续费另计。点「创建代币」，在钱包里核对网络、平台费和 Gas，确认交易后等待上链。

<figure><img src="../.gitbook/assets/marketing-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 5. 部署完成后

页面给出合约地址和「代币管理」入口。代币要能买卖，还需要到建池工具添加流动性。

## 结果与注意事项

* 卖出手续费进入营销钱包，回流部分自动补充流动性，销毁比例由你在手续费设置里决定。
* 买入、卖出税率可以不同；税率比例在买卖手续费设置里分别填写。
* 默认只对 DEX 买卖扣税；开启转账手续费后，钱包互转也会扣。
* 部署后能改哪些参数，以代币控制台显示的为准。

## 常见问题

### Q: 营销手续费怎么分配？

**A:** 在「买卖手续费设置」里分别设置营销、回流和销毁的比例；营销部分进营销钱包，回流部分加回底池，销毁部分打进黑洞地址。

### Q: 不开买卖手续费会怎样？

**A:** 不收买入/卖出税，也不会产生营销回流；单笔限购等设置同样不生效。

### Q: 转账会扣税吗？

**A:** 默认只在 DEX 买卖时扣税；开启「转账手续费」后，钱包之间转账也会扣。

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

