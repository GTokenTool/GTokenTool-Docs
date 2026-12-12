---
description: 加池（LP 分红）代币：交易税按 LP 权重分给流动性提供者，BSC 部署费 0.05 BNB
---

# 加池（LP 分红代币）

**[打开工具](https://www.gtokentool.com/tokenfactory?chainId=56)** <!-- tool-cta -->

加池（LP 分红）代币会把一部分买卖手续费按 LP 权重分给真实的流动性提供者：往池子里加过流动性、持有 LP 的地址按份额得分红。想加深池子、降低滑点、鼓励长期做市的项目适合这个类型。

## 视频教程

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

分红只发给 LP，所以要先有流动性；页面里的「最低加池金额」用来挡住低于门槛的加池交易。

## 准备事项

1. 一个 EVM 钱包：MetaMask 或任意支持目标网络的浏览器钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 费用：BSC 上加池（LP 分红）代币的平台部署费为 **0.05 BNB**；其他网络以创建页显示的为准。链上 Gas 另付。
3. 代币信息：名称、符号、精度（默认 18）和发行总量。精度和总量上链后不能改。
4. 营销钱包：接收营销手续费的地址，可以点「使用当前钱包」快速填入。
5. 分红设置：最低加池金额、交易所/路由、底池币和分红币。

## 操作步骤

### 1. 选择网络并连接钱包

打开发币页 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在顶部网络菜单里选择网络，点右上角「连接钱包」，选 **Injected**（浏览器扩展钱包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择网络</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择加池（LP 分红）并填写基础信息

在「选择代币类型」里点 **加池（LP 分红代币）**，填写代币名称、符号、精度、发行总量和营销钱包地址。

<figure><img src="../.gitbook/assets/lp-form1-2026-12.png" alt=""><figcaption><p>选择加池（LP 分红）并填写基础信息</p></figcaption></figure>

### 3. 填写交易对与分红设置

「最低加池金额」按交易对币实际转入 Pair 的数量填写，例如 USDT 填 5、BNB 填等值数量；低于这个金额的加池交易会直接回滚。

接着选择交易所/路由、底池币和分红币。打开「买卖手续费设置」后设置买入/卖出税及 LP 分红比例。

<figure><img src="../.gitbook/assets/lp-form2-2026-12.png" alt=""><figcaption><p>填写最低加池金额并选择交易对</p></figcaption></figure>

### 4. 核对费用并部署

确认「本次平台部署服务费」为 **0.05 BNB**，钱包网络手续费另计。点「创建代币」，在钱包里核对网络、平台费和 Gas，确认交易后等待上链。

<figure><img src="../.gitbook/assets/lp-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 5. 部署完成后

页面给出合约地址和「代币管理」入口。代币要能买卖，还需要自己建池添加流动性；有 LP 和交易量后才会产生分红。

## 结果与注意事项

* 分红只发给 LP 持有者，没加池的地址没有 LP 分红。
* 低于最低加池金额的加池交易会回滚，填之前按交易对币的实际数量确认。
* 分红来自买卖手续费，交易量低时分红很少。
* 默认只对 DEX 买卖扣税；开启转账手续费后，钱包互转也会扣。

## 常见问题

### Q: 最低加池金额是什么意思？

**A:** 按交易对币实际转入 Pair 的数量计算，低于这个数量的加池交易会直接失败回滚。

### Q: 谁可以拿到 LP 分红？

**A:** 在对应池子里添加过流动性、持有 LP 的地址，按 LP 份额分配。

### Q: 没加池会有分红吗？

**A:** 不会有。LP 分红只发给流动性提供者。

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

