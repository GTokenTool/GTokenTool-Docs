---
icon: shuffle
---

# SOL中转转账教程

{% hint style="success" %}
**Solana中转转账 | 隐藏转账痕迹 | 提高账户隐私和安全性**中转转账功能，旨在为用户提供一种更加隐蔽和安全的转账方式。通过多次中转，用户可以有效隐藏转账路径，从而提高资金转移的隐私性和安全性。

[立即体验>>>](https://sol.gtokentool.com/zh-CN/batchTool/relayTransfer)
{% endhint %}

## 核心摘要

* **功能定位：**&#x53;olana 链上**隐私增强型转账协议**。通过引入中转机制，打破发送方与接收方之间的直接关联，实现资金流转的深度隐匿。
* **技术特性：\*多级中转路由：**&#x91C7;用多次自动中转逻辑，有效阻断链上追踪工具对转账路径的直接溯源。
* **痕迹抹除技术：**&#x5728;交易执行过程中动态优化路径，最大程度降低关联账户的曝光风险。
* **高隐私交互：**&#x4E3A;用户提供一种更加隐蔽且非线性的资金转移方式，确保护航账户的绝对私密。
* **应用价值：**&#x5927;幅提升个人或机构的资金隐私安全，有效防范针对特定账户的恶意监控，是执行**高安全性资产调度**的必备辅助工具。
* **目标受众：**&#x5BF9;转账隐私有极高要求的专业交易者、需隐匿资金流向的机构用户，以及注重账户安全的 Solana 资深玩家。

## 准备事项 <a href="#zhun-bei-shi-xiang" id="zhun-bei-shi-xiang"></a>

1. 一台电脑或者一部手机
2. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）
3. 要转出和接收SOL的钱包
4. 确保转出地址有足够的SOL

## SOL中转转账具体步骤

### 1. 连接钱包

SOL中转转账：[https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

进入SOL中转转账页面，右上角支持切换成中文。选择 Main 网络并连接钱包。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-15-51.png" alt=""><figcaption><p>连接钱包并选择Main网络</p></figcaption></figure>

### 2. 选择钱包操作或者私钥操作

**钱包操作：**&#x4F7F;用当前连接的钱包进行转出操作。

**私钥操作：**&#x5BFC;入要转出的钱包地址私钥，使用导入的钱包进行转出操作。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-17-21.png" alt=""><figcaption><p>钱包操作</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-18-05.png" alt=""><figcaption><p>私钥操作</p></figcaption></figure>

### 3. 设置转账数量

转出的 SOL 数量，最终到账的金额需要扣除转账 GAS 和服务费。

<mark style="background-color:$warning;">服务费 0.0001 SOL/地址（100 个地址合计 0.01 SOL）。</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-20-22.png" alt=""><figcaption><p>设置转账数量</p></figcaption></figure>

### 4. 设置转账次数

支持快捷设置和自定义地址数量设置。转出金额后会经过每个中转地址，到最终接收的地址中。

设置好转账数量和转账次数后，可以看到下面的预估到账金额。若金额小于0.001，转账不会成功。<mark style="color:purple;">SOL 最小转账金额为 0.001 SOL，需要确保最终到账的金额大于 0.001 SOL才可成功。</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-20-57.png" alt=""><figcaption><p>设置转账次数</p></figcaption></figure>

### 5. 设置最终接收地址

<mark style="color:purple;">避免钓鱼，不要从最近转账记录中复制钱包地址。</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-22-57.png" alt=""><figcaption><p>设置最终接收地址</p></figcaption></figure>

### 6. Jito小费设置

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-24-14.png" alt=""><figcaption><p>Jitto小费设置</p></figcaption></figure>

### 7. 生成中转地址并下载保存

点击“`生成地址`”，会根据设置的中转地址数生成，生成完成后钱包列表里会记录生成的地址和私钥。若没有下载地址文件，可以再次点击的“`下载`”，再次下载钱包地址文件。

然后点击第二步“`下载地址`”，<mark style="color:purple;">为避免中转转账造成资产损失，务必检查中转转账所需地址文件已经保存。最好打开文件检查数据是否保存完整！！！</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-40-57.png" alt=""><figcaption><p>下载中转地址</p></figcaption></figure>

### 8. 点击“立即转账”

点击“`立即转账`”后，会弹出提示：<mark style="color:purple;">即将开始中转转账，请再次检查中转所需地址已下载，请务必打开已下载的Excel表格，核对地址信息是否完整保存！！！</mark>请确认好后再点击“`继续转账`”。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-45-09.png" alt=""><figcaption><p>确认中转地址下载完整</p></figcaption></figure>

开始交易后，可以实时看到转账的进度。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-06_10-49-18.png" alt=""><figcaption><p>转账进度</p></figcaption></figure>

转账完成会显示最后一次转账的哈希，可以点击哈希值去查看交易。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-24_13-38-25.png" alt=""><figcaption><p>中转转账成功哈希</p></figcaption></figure>

## 常见问题 FAQ

### Q: 中转转账和普通转账有何区别？

**A:** 中转转账通过在发送者和接收者之间插入一组中间钱包，实现多条转账路径，从而提升隐私性，防止链上追踪。

### Q: 我需要为每个中转钱包单独准备SOL吗？

**A:** 不需要，系统自动生成中转钱包并执行转账，但你的手续费钱包需预留足够 SOL 用于支付每一笔转账的手续费。

### Q: 中转过程安全吗？我能控制中转钱包吗？

**A:** 所有中转钱包私钥将提供给用户保存，整个过程在本地或可信环境中执行，GTokenTool 不保留用户密钥，确保安全可控。

### 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
