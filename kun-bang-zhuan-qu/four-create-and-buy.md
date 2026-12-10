---
description: 在 Four.meme 创建代币的同时，用多个钱包在同一区块完成首买。支持上传 Logo、自定义税收和每个钱包单独设置买入金额。
icon: link
---

# FOUR创建代币并捆绑买入教程

**GTokenTool Four 专区**把「创建 Four.meme 代币」和「多个钱包首买」编成一批交易：创建那笔和各钱包的买入会尽量落在同一个区块里，减少建币与首买之间的抢跑窗口。

整个过程**不需要连接浏览器钱包**，付款和创建都由你在页面里导入或生成的钱包完成，私钥只在本地签名。

## 核心摘要

* **入口**：`https://www.gtokentool.com/bundle`，仅 BNB Chain 主网。
* **同一区块**：创建代币、服务费和各钱包买入一起提交，通常 1–2 分钟确认。
* **代币信息**：Logo（上传或链接）、名称、简称、描述，官网/X/Telegram 选填。
* **底池币**：默认 BNB，也可选 USDT、USD1、BUSD、U、DOGE、FIST，或粘贴代币地址。
* **税收可选**：买入/卖出税率 1%–10%，税收分配合计必须 100%。
* **收费**：0.03 BNB/地址（10 个及以下），超过 10 个全部按 0.005 BNB/地址，由第 1 个钱包支付。

{% hint style="success" %}
**Four.meme 创建代币并买入 | 创建与首买同区块 | 多钱包批量首买**

[立即体验>>>](https://www.gtokentool.com/bundle)
{% endhint %}

## 视频教程

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## 准备事项

1. 一台电脑或者一部手机。
2. BSC 钱包（[小狐狸 MetaMask 钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 多个**全新的**钱包地址：至少 1 个（负责创建和付款）；想让多个钱包参与首买就准备多个。
4. 第 1 个钱包准备足够的 BNB：服务费 + 创建费用 + Gas；其余钱包各自预留约 0.001 BNB Gas。
5. 每个钱包的买入金额（BNB 或所选底池币）。

{% hint style="info" %}
本文截图中的代币名称、地址和余额仅作演示，操作时请换成你自己的代币和钱包。
{% endhint %}

## FOUR.MEME 创建并捆绑买入步骤

### 第1步，打开 Four 专区并确认网络

进入 `https://www.gtokentool.com/bundle`，确认右上角网络是 **BNB Chain**。

Four 专区只在 BNB Chain 主网可用；页面顶部如果出现「仅 BNB Chain」的提示，先切换网络。

<figure><img src="../.gitbook/assets/kunbang-four-create-01.png" alt=""><figcaption><p>Four 专区：创建 Four.meme 代币并用多个钱包同区块首买</p></figcaption></figure>

### 第2步，填写代币信息并上传 Logo

在「代币信息」里填写：

* **Logo URL**：点「上传图片」选本地图片，或直接把图片链接粘贴到「粘贴图片链接」框里。支持 JPG / PNG / GIF / SVG，建议图片不超过 1 MB。
* **代币名称**：例如 `Four 专区演示币`。
* **代币简称**：例如 `FOURDEMO`。
* **描述**：一句话介绍这个币。
* **官网 / X / Telegram**：选填，填了会写进创建参数。

<figure><img src="../.gitbook/assets/kunbang-four-create-02.png" alt=""><figcaption><p>填写代币信息、上传 Logo，社交链接选填</p></figcaption></figure>

### 第3步，选择底池币

「底池币」默认 **BNB**，直接用 BNB 买入；也可以从下拉里选 USDT、USD1、BUSD、U、DOGE、FIST，或直接粘贴代币合约地址。

右侧会显示这个底池的募捐总额、首档金额和价格阶梯；不同底池的参数不同，以页面显示为准。

<figure><img src="../.gitbook/assets/kunbang-four-create-03.png" alt=""><figcaption><p>选择底池币，右侧显示募捐总额和价格阶梯</p></figcaption></figure>

### 第4步，设置税率（选填）

不启用税收就是标准代币，买卖不扣税。需要含税代币时勾选「启用税收」，然后填写：

* **买入税率 / 卖出税率**：1%–10%。
* **税的去向**：钱包（营销/捐赠）、销毁、分红、回流（加流动性）四项，**合计必须等于 100%**。
* **钱包分成接收地址**：钱包分成不为 0 时必填。
* **最小分红持仓**：持有超过这个数量才能拿分红，最低 10000 枚。

页面会实时显示「当前合计 x%」，只有等于 100% 才能提交。

<figure><img src="../.gitbook/assets/kunbang-four-create-04.png" alt=""><figcaption><p>启用税收后，四项分配合计必须 100%</p></figcaption></figure>

### 第5步，导入或生成钱包

在「批量钱包」里点「生成钱包」或「导入钱包」：

* **生成钱包**：填数量后点「生成」，钱包会加密保存在本机浏览器；生成后请立刻导出私钥备份。
* **导入钱包**：每个私钥一行粘贴。

注意事项：

* 所有钱包请使用**全新地址**；
* 第 1 个钱包负责创建和支付全部服务费，余额要充足；
* 每个钱包预留约 0.001 BNB 作为买入 Gas；
* 私钥只在本地签名，不上传、不落盘；用完建议更换钱包。

<figure><img src="../.gitbook/assets/kunbang-four-create-05a.png" alt=""><figcaption><p>钱包管理：导入私钥或直接生成新钱包</p></figcaption></figure>

### 第6步，设置每个钱包的买入金额

在表格的「买入金额（BNB）」列里逐行填写。数量相同可以用「统一买入金额」+「应用到全部」；想按余额买满点该行「最大」。

页面会汇总「买入合计」和服务费。以 3 个钱包为例，将发 **5 笔**：创建 + 服务费 + 3 笔买入。

<figure><img src="../.gitbook/assets/kunbang-four-create-05.png" alt=""><figcaption><p>生成 3 个钱包，逐行填写买入金额</p></figcaption></figure>

### 第7步，点击「创建并首买」

确认服务费和买入合计无误后，点「创建并首买」。页面会依次执行：

1. 签名登录 Four 接口；
2. 上传 Logo（如果选的是本地图片）；
3. 准备创建参数；
4. 计算这次创建会生成的代币地址；
5. 整束模拟：任一笔不通过就停下，不花钱；
6. 本地签名并提交交易。

成功后下方会显示这次创建的**代币合约地址**，可以直接复制，也可以点「去市值机器人」带着这个地址继续操作。

<figure><img src="../.gitbook/assets/kunbang-four-create-06.png" alt=""><figcaption><p>确认服务费和买入合计，点击创建并首买</p></figcaption></figure>

<figure><img src="../.gitbook/assets/kunbang-four-create-07.png" alt=""><figcaption><p>创建成功：显示代币地址和已完成步骤</p></figcaption></figure>

## 常见问题 FAQ

### Q: 这个功能怎么收费？

**A:** 阶梯收费：10 个及以下地址 **0.03 BNB/地址**，超过 10 个全部按 **0.005 BNB/地址**，由第 1 个钱包统一支付。创建费用、买入金额和各钱包 Gas 另计。

### Q: 需要准备多少 BNB？

**A:** 第 1 个钱包要覆盖「全部服务费 + 创建费用 + 自己的买入金额 + Gas」，其余钱包各自准备「买入金额 + 约 0.001 BNB Gas」。页面上的「服务费合计」和「买入合计」可以直接核对。

### Q: 为什么提示「模拟失败」？

**A:** 常见原因是某个钱包 BNB 不够、底池币余额不够，或税收分配不等于 100%。页面会指出是第几笔没过；按提示补齐后重试，模拟阶段不会花钱。

### Q: 创建成功后在哪里看代币？

**A:** 页面会显示代币合约地址，可复制到 Four.meme 或区块浏览器查看。Four.meme 的联合曲线达到 100% 后会迁移到 PancakeSwap，具体规则以 Four.meme 官方为准。

### Q: 标准代币和含税代币怎么选？

**A:** 不需要交易税就保持「启用税收」不勾选；需要营销、分红、销毁或回流机制时再启用。税收分配四项合计必须是 100%。

### Q: 私钥安全吗？

**A:** 私钥只在浏览器本地签名，不会上传服务器。请使用专门的新钱包，创建完成后及时更换，不要在长期存放资产的钱包上操作。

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
