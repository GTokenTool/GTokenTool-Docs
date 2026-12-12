---
description: 黑洞分红代币：交易税部分销毁、部分奖励销毁者，BSC 部署费 0.01 BNB
---

# 黑洞分红代币发币教程

**[打开工具](https://www.gtokentool.com/tokenfactory?chainId=56)** <!-- tool-cta -->

黑洞分红代币会从买卖交易中收取手续费，一部分转入黑洞地址销毁，一部分奖励主动把代币转入黑洞地址的持币者。分红用什么币、税率怎么分，都在部署时选定；分红币部署后不能修改。

分红依赖真实交易量和用户主动销毁，不会凭空产生。这类合约逻辑复杂，交易 Gas 偏高，不建议在 ETH 等 Gas 昂贵的链上使用。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## 准备事项

1. 一个 EVM 钱包：MetaMask 或任意支持目标网络的浏览器钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 费用：BSC 上黑洞分红代币的平台部署费为 **0.01 BNB**；其他网络以创建页显示的为准。链上 Gas 另付。
3. 代币信息：名称、符号、精度（默认 18）和发行总量。精度和总量上链后不能改。
4. 营销钱包：接收营销手续费的地址，可以点「使用当前钱包」快速填入。
5. 分红设置：交易所/路由、底池币和分红币。底池币、分红币请使用标准无税 ERC-20；分红币部署后不可改。

## 操作步骤

### 1. 选择网络并连接钱包

打开发币页 [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56)，在顶部网络菜单里选择网络，点右上角「连接钱包」，选 **Injected**（浏览器扩展钱包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择网络</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择黑洞分红并填写基础信息

在「选择代币类型」里点 **黑洞分红**，然后填写代币名称、符号、精度、发行总量和营销钱包地址。

<figure><img src="../.gitbook/assets/blackhole-form1-2026-12.png" alt=""><figcaption><p>选择黑洞分红并填写基础信息</p></figcaption></figure>

### 3. 填写交易对与分红

在「交易对与分红」里选择交易所/路由、底池币和分红币，例如 PancakeSwap V2 + BNB + BNB。

下面的「功能选项」按需打开，每个开关展开后是它自己的详细设置：

* **开盘设置**：立即开盘或预约时间；不开时发币后交易保持关闭，可稍后在控制台开启。
* **买卖手续费设置**：买入/卖出税分别设置，按比例分到营销钱包、黑洞、流动性池和分红。
* **杀机器人**：开盘后指定秒数内交易的地址会被拉黑。
* **增加持币地址**：每笔交易向若干随机地址分发最小单位代币。
* **开启限购**：限制单笔买卖和单地址最大持仓。
* **转账手续费**：钱包之间转账也扣税（默认只对 DEX 买卖扣税）。
* **推荐返利**：用户转 1 枚本代币绑定上级，按级返利。

<figure><img src="../.gitbook/assets/blackhole-form2-2026-12.png" alt=""><figcaption><p>选择交易对与分红币，按需打开功能选项</p></figcaption></figure>

### 4. 核对费用并部署

页面往下到「部署」区域，确认平台部署服务费为 **0.01 BNB**，钱包网络手续费另计。点「创建代币」，在钱包里核对网络、平台费和 Gas，确认交易后等待上链。

<figure><img src="../.gitbook/assets/blackhole-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 5. 部署完成后

页面给出合约地址和「代币管理」入口。代币创建后只能转账，还不能交易，需要到建池工具添加流动性后才能买卖。

## 结果与注意事项

* 分红币在部署时固定，之后不能修改。
* 黑洞地址没有私钥（`0x000000000000000000000000000000000000dEaD`），销毁不可逆。
* 默认只对 DEX 买卖扣税；开启转账手续费后，钱包互转也会扣。
* 分红依赖真实交易量和销毁行为，交易量低时分红很少。
* 逻辑复杂，交易 Gas 比标准代币高；不建议在 Gas 昂贵的链上使用。

## 常见问题

### Q: 分红怎么计算？

**A:** 按用户销毁数量占全网销毁量的比例加权分配，销毁越多份额越高；分红币和分配比例在部署时设定。

### Q: 分红币可以换吗？

**A:** 不能。分红币在部署时写入合约，部署后不可修改。

### Q: 转账会扣税吗？

**A:** 默认只在 DEX 买卖时扣税，钱包之间转账不扣；如果在「转账手续费」里开启，转账也会扣。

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
