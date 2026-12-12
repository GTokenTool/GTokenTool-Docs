---
description: 在浏览器本机一次生成多个全新 EVM 钱包（地址 + 私钥），可复制或下载成 CSV。
---

# 批量生成钱包

**[打开工具](https://www.gtokentool.com/wallet/generate?chainId=56)** <!-- tool-cta -->

批量生成钱包一次给你一批全新地址，每个都是独立的私钥 + 地址，可以整批复制，也可以下载成表格慢慢用。整个过程在你的浏览器里完成：不用连接钱包、不产生链上交易、也不收费。反过来说，私钥只在这台设备上生成，页面里没有加密选项，生成完要当场导出保存。

## 准备事项

1. 一个钱包工具页面：[https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56)。
2. 想好生成多少个：只能填 1 以上的整数，页面不设上限；一次填太多表格会拉得很长，建议按批生成。
3. 准备一个离线保存的位置：本地文件夹或密码管理器。别用聊天工具传私钥。
4. 这些是新生成的热钱包，只放当下要用的资金；生成本身不收费，往地址里转币才需要 Gas。

## 操作步骤

### 1. 填生成数量

打开页面，在「批量生成钱包」卡片里填「生成数量」。输入框只收整数，最少 1 个；没填或填 0 会红字提示，点「生成」也会被拦下来。

<figure><img src="../../.gitbook/assets/wallet-gen-form.png" alt=""><figcaption><p>填写生成数量，未生成时「复制全部」和「下载私钥表格」是灰的</p></figcaption></figure>

### 2. 点生成，拿到地址和私钥

点「生成」，浏览器在本机生成对应数量的钱包，每一条显示地址和私钥，右侧有「复制私钥」。私钥不经过服务器，所以生成速度只取决于这台设备。

<figure><img src="../../.gitbook/assets/wallet-gen-result.png" alt=""><figcaption><p>生成结果：一行一个钱包，地址在上、私钥在下（图中私钥已打码）</p></figcaption></figure>

### 3. 导出备份

生成后立刻导出，两种方式：

* **复制全部**：把所有钱包按「私钥,地址」逐行复制到剪贴板。
* **下载私钥表格**：下载 `wallets-N.csv`，表头是「私钥,地址」，Excel / WPS 双击就是两列。

点完页面会弹提示确认已复制或已下载。生成结果只存在当前页面里，刷新或关掉页面列表就清空了，先导出再去做别的事。

<figure><img src="../../.gitbook/assets/wallet-gen-copy-toast.png" alt=""><figcaption><p>点「复制全部」后的提示</p></figcaption></figure>

页面底部还有一块安全提醒，说的就是这件事：私钥只在本机生成、不会上传，但存在这台设备上就等于存在这台设备上。

<figure><img src="../../.gitbook/assets/wallet-gen-security.png" alt=""><figcaption><p>页面底部的安全提醒</p></figcaption></figure>

## 结果与注意事项

* 生成即得到私钥，平台不保存；刷新或关页后列表清空，找不回来，必须当场导出。
* 没有密码或加密选项：复制出来的文本和下载的 CSV 都是明文，别放同步盘、别发聊天工具。
* 不连接钱包、不收费、不发任何链上交易；只有给这些地址转币时才需要 Gas。
* 生成的是普通 EVM 钱包：同一份私钥在 BNB Chain、Ethereum、Base、Arbitrum 等 EVM 链通用，可以直接导入 MetaMask。
* 数量不限，但一次生成太多会让表格很长，按需分批更稳妥。
* 新地址要拿去领币或跑机器人，先小额测试一笔，确认私钥导入和备份都正常再放大额。

## 常见问题

### Q: 生成钱包要收费吗？

**A:** 不收费。它在浏览器本地生成，没有链上交易，也没有平台服务费。

### Q: 私钥会上传到服务器吗？

**A:** 不会。私钥只在本机生成和显示，导出文件也由浏览器直接保存到你的设备。

### Q: 刷新页面后钱包还在吗？

**A:** 不在。生成结果只保存在当前页面，刷新或关闭标签页就清空，所以生成后要立刻「复制全部」或「下载私钥表格」。

### Q: 生成的钱包能导入 MetaMask 吗？

**A:** 能。它就是一个普通 EVM 钱包，用私钥导入即可，和手动创建的钱包没有区别。

### Q: 支持哪些链？

**A:** 同一个私钥在所有 EVM 链通用：BNB Chain、Ethereum、Base、Arbitrum、Polygon 等，不需要为每条链单独生成。

### Q: 一次可以生成多少个？

**A:** 输入框限制的只有「至少 1 个」，数量不设上限。实际体验上表格越长越难核对，建议每批几十到几百个，导出一批再生成下一批。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
