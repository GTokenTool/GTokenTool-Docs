---
description: NFT 分红 + LP 分红代币：交易税同时分给 NFT 持有者和 LP，BSC 部署费 0.05 BNB
---

# NFT分红+ LP分红代币

**[打开工具](https://www.gtokentool.com/tokenfactory?chainId=56)** <!-- tool-cta -->

NFT 分红 + LP 分红代币会把买卖手续费同时分给两部分人：持有指定 NFT 集合的地址，和往池子里加过流动性的 LP。适合已经有 NFT 社区、想把 NFT 和代币绑定的项目。

## 视频教程

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

NFT 合约只能是平台发行、不可销毁的集合；用其他 ERC-721 可能导致卡牌漏扫或分红发不出去。

## 准备事项

1. 一个 EVM 钱包：MetaMask 或任意支持目标网络的浏览器钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 费用：BSC 上 NFT 分红 + LP 分红代币的平台部署费为 **0.05 BNB**；其他网络以创建页显示的为准。链上 Gas 另付。
3. 代币信息：名称、符号、精度（默认 18）和发行总量。精度和总量上链后不能改。
4. NFT 合约地址：只支持平台发行的不可销毁 NFT 集合。
5. 分红设置：每张 NFT 每次分红（按分红币计价，默认 0.005）、最低加池金额、交易所/路由、底池币和分红币。

## 操作步骤

### 1. 选择网络并连接钱包

打开发币页 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在顶部网络菜单里选择网络，点右上角「连接钱包」，选 **Injected**（浏览器扩展钱包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择网络</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择 NFT 分红 + LP 分红并填写基础信息

在「选择代币类型」里点 **NFT 分红 + LP 分红**，填写代币名称、符号、精度、发行总量和营销钱包地址。

<figure><img src="../.gitbook/assets/nft-form1-2026-12.png" alt=""><figcaption><p>选择 NFT 分红 + LP 分红并填写基础信息</p></figcaption></figure>

### 3. 填写 NFT、交易对与分红设置

依次填写：

* **NFT 合约地址**：仅支持平台发行、不可销毁的 NFT 集合。
* **每张 NFT 每次分红**：按分红币计价，默认 0.005；买卖或普通转账时检查分红路由余额并自动发放。
* **最低加池金额**：按交易对币实际转入 Pair 的数量填写，低于该金额的加池交易会回滚。
* **交易所/路由、底池币、分红币**。

<figure><img src="../.gitbook/assets/nft-form2-2026-12.png" alt=""><figcaption><p>填写 NFT 合约、分红金额与交易对</p></figcaption></figure>

### 4. 核对费用并部署

确认「本次平台部署服务费」为 **0.05 BNB**，钱包网络手续费另计。点「创建代币」，在钱包里核对网络、平台费和 Gas，确认交易后等待上链。

<figure><img src="../.gitbook/assets/nft-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 5. 部署完成后

页面给出合约地址和「代币管理」入口。代币要能买卖，还需要到建池工具添加流动性；有交易量后才会产生 NFT 和 LP 分红。

## 结果与注意事项

* NFT 合约必须是平台发行、不可销毁的集合，否则可能漏扫或发不出分红。
* NFT 分红和 LP 分红同时发放，两部分比例在手续费设置里配置。
* 分红来自买卖手续费，交易量低时分红很少。
* 默认只对 DEX 买卖扣税；开启转账手续费后，钱包互转也会扣。

## 常见问题

### Q: 可以用自己的 NFT 合约吗？

**A:** 不建议。只支持平台发行、不可销毁的 NFT 集合；使用其他 ERC-721 可能导致卡牌漏扫或分红无法正常发放。

### Q: NFT 分红怎么发？

**A:** 买卖或普通转账时检查分红路由余额，按每张 NFT 的设定金额自动发放给 NFT 持有者。

### Q: NFT 和 LP 的分红比例能调吗？

**A:** 在「买卖手续费设置」里分别配置 NFT 分红和 LP 分红的比例。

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

