---
description: 用单币在 PancakeSwap V3 建稳定币交易对池子：选 USDT/USDC/DAI 底池币，填交易价格与加池数量，链上一步完成建池。
icon: water
---

# 创建 V3 稳定池教程

**GTokenTool 创建 V3 稳定池**只存入项目代币，按你填的价格把流动性放到「项目币 × 稳定币」的一侧窄区间里。适配 PancakeSwap V3、费率档固定 0.01%，适合稳定币、同质化代币等价格波动较小的资产。

稳定池只支持**标准代币**；带税收或其他机制的代币请走 V2 加池。

## 核心摘要

* **入口**：`https://www.gtokentool.com/stableSwap`。
* **需要连接钱包**：建池交易由连接的钱包发起。
* **底池币**：USDT / USDC / DAI 等稳定币（以页面下拉为准）。
* **单币建池**：只存项目代币，系统按价格把流动性放到稳定币对的一侧窄区间。
* **费率档**：PancakeSwap V3 的 0.01%。
* **费用**：建池手续费 0.02 BNB + Gas。

## 准备事项

1. 一台电脑或者一部手机。
2. BSC 钱包（[小狐狸 MetaMask 钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要建池的项目代币地址，且必须是标准代币（无税收/无转账机制）。
4. 钱包里准备：项目代币 + 0.02 BNB 手续费 + Gas。

## 创建 V3 稳定池具体流程

### 第1步，连接钱包并确认网络

进入 `https://www.gtokentool.com/stableSwap`，点右上角「连接钱包」，选择浏览器钱包（如 Injected / MetaMask）并切换到 **BNB Chain**。

连接成功后，右上角会显示你的钱包地址。

<figure><img src="../.gitbook/assets/kunbang-stable-01.png" alt=""><figcaption><p>创建 V3 稳定池页面</p></figcaption></figure>

<figure><img src="../.gitbook/assets/kunbang-stable-02.png" alt=""><figcaption><p>连接钱包：选择浏览器钱包，并切换到 BNB Chain</p></figcaption></figure>

### 第2步，选择底池币

「选择交易所」固定为 **PancakeSwap V3**；在「选择底池币」里选 USDT、USDC 或 DAI（以页面下拉为准）。

底池币就是池子另一侧的稳定币，后面填的价格都按这个币计价。

<figure><img src="../.gitbook/assets/kunbang-stable-03a.png" alt=""><figcaption><p>选择交易所和底池币</p></figcaption></figure>

### 第3步，输入项目代币地址

把项目代币合约地址填进「代币地址」。读到合约后，下方会显示「代币简称 · 精度」和钱包余额。

{% hint style="info" %}
稳定池只支持标准代币。有税收、转账扣费或其他机制的代币，请创建 V2 流动性池，不要用稳定池。
{% endhint %}

<figure><img src="../.gitbook/assets/kunbang-stable-03c.png" alt=""><figcaption><p>输入项目代币地址，确认简称、精度和余额</p></figcaption></figure>

### 第4步，填写交易价格和加池数量

* **交易价格**：`1 项目币 = ? 底池币`。例如填 1，就是 1 个项目币 = 1 USDT。
* **加池数量**：要放进池子的项目币数量；点「全部」会按当前余额填入。

页面按 0.01% 费率只把流动性放在项目币这一侧：项目币是 token0 时区间开在现价之上，是 token1 时开在现价之下。填价格前先确认项目币和底池币的排序，避免把区间开反。

<figure><img src="../.gitbook/assets/kunbang-stable-03.png" alt=""><figcaption><p>选择底池币、填写代币地址、价格和加池数量</p></figcaption></figure>

### 第5步，点击「立即加池」

确认「手续费 : 0.02 BNB」和加池数量后，点「立即加池」。

首次使用该代币时需要先授权给建池路由，钱包会弹两次确认：**授权**和**建池**。交易成功后页面显示「建池成功」和交易哈希。

<figure><img src="../.gitbook/assets/kunbang-stable-04.png" alt=""><figcaption><p>建池成功：显示交易哈希</p></figcaption></figure>

## 常见问题 FAQ

### Q: 什么是 V3 单币稳定池？

**A:** PancakeSwap V3 的集中流动性池，可以只存项目币这一侧，把流动性集中在稳定币对的一个窄价格区间里。资金利用率比 V2 高，滑点也更低。

### Q: 只能稳定币用吗？

**A:** 稳定池适合价格接近 1:1 的锚定资产交易对；波动大的代币更适合 V2 或普通 V3 区间池。

### Q: 建池要两种币吗？

**A:** 不需要。页面只要求存入项目代币，按你填的价格换算另一侧；底池币只作为计价和交易对。

### Q: 有税收的代币能建稳定池吗？

**A:** 不能。稳定池只支持标准代币；带税收或其他机制的代币请创建 V2 流动性池。

### Q: 价格填 1 是什么意思？

**A:** 表示 1 个项目币 = 1 个底池币。价格决定流动性区间的位置，填错方向会导致区间开在现价的另一侧，需要撤池重来。

### Q: 费用是多少？

**A:** 建池手续费 0.02 BNB，另加授权和建池的 Gas。页面「手续费」一行会直接显示当前费用。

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
