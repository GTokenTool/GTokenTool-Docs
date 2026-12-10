---
description: 从官网安装 MetaMask 小狐狸钱包，创建或导入钱包，备份助记词，并添加 BNB Chain 网络。
---

# 小狐狸 MetaMask 钱包安装教程

MetaMask（小狐狸）是一款浏览器插件钱包，支持 Chrome、Edge、Brave、Firefox，也有手机 App。私钥和助记词只保存在你自己的设备上，GTokenTool 不会也不能替你保管。

本文按桌面浏览器从头安装，装好后添加 **BNB Chain** 网络；手机 App 的注意事项放在文末。

## 视频教程

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## 准备事项

1. 一台电脑，安装 Chrome、Edge、Brave 或 Firefox 浏览器。
2. 10 分钟左右时间，以及一个**离线**记录助记词的地方（纸笔即可）。
3. 一点 BNB 作为后续链上操作的 Gas（装钱包本身不需要付费）。

{% hint style="warning" %}
只从官网 `metamask.io` 或浏览器的官方应用商店安装。搜索结果里可能混入同名假插件，安装前认准发布者 **metamask.io**。
{% endhint %}

## 操作步骤

### 1. 安装浏览器扩展

打开 [MetaMask 官网下载页](https://metamask.io/download/)，选择你的浏览器；也可以直接在 Chrome 应用商店搜索 **MetaMask**。

认准小狐狸图标和发布者 `metamask.io`，点「Add to Chrome」→「添加扩展程序」，安装完成后在浏览器工具栏把图标固定住，方便下次打开。

<figure><img src="../.gitbook/assets/1 (4).png" alt=""><figcaption><p>在 Chrome 应用商店搜索 MetaMask，认准发布者 metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/2 (1).png" alt=""><figcaption><p>点「Add to Chrome」安装扩展</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>在浏览器弹窗里点「添加扩展程序」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>安装完成后，把 MetaMask 图标固定在工具栏</p></figcaption></figure>

### 2. 创建新钱包或导入已有钱包

首次打开 MetaMask，选择：

* **创建新钱包**：生成一个全新的钱包，适合第一次使用。
* **导入钱包**：已经有助记词或私钥时选这个，按提示输入 12 个助记词即可恢复原钱包。

创建新钱包时需要设置一个**登录密码**。这个密码只用于解锁本机上的 MetaMask，不是助记词，也不是链上密码；忘记密码可以用助记词重新导入。

### 3. 备份助记词

创建钱包后，MetaMask 会显示 12 个英文单词，这就是**助记词（Secret Recovery Phrase）**。它是钱包的唯一凭证：

* 按顺序抄在纸上，放在只有你能拿到的地方；
* 不要截图、不要存网盘、不要发到聊天工具里；
* 任何人拿到这 12 个词，都能转走钱包里的全部资产；
* 按提示依次点击单词完成确认，再进入钱包首页。

{% hint style="danger" %}
助记词一旦丢失，钱包和资产无法找回；泄露则等于把钱包交给别人。GTokenTool 客服不会向你索要助记词或私钥。
{% endhint %}

### 4. 添加 BNB Chain 网络

MetaMask 默认显示以太坊网络。点钱包顶部的网络选择器，在列表里找到 **Binance Smart Chain / BNB Chain**：

* 如果显示「添加」，点它，再在钱包弹窗里点「批准」；
* 如果已经启用，直接选中即可。

添加成功后切到 BNB Chain，钱包地址不变，余额单位会变成 BNB。

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>点钱包顶部的网络选择器</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>在列表里找到 Binance Smart Chain，点「添加」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>在钱包弹窗里核对网络信息并点「批准」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>切到 Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>切换后地址不变，余额显示为 BNB</p></figcaption></figure>

{% hint style="info" %}
如果网络列表里没有 BNB Chain，可以点「添加自定义网络」，填写：

* 网络名称：BNB Chain
* RPC URL：`https://bsc-dataseed.binance.org/`
* Chain ID：`56`
* 货币符号：`BNB`
* 区块浏览器：`https://bscscan.com`

保存后切到该网络即可。
{% endhint %}

### 5. 手机 App（可选）

手机端在 App Store 或 Google Play 搜索 **MetaMask**，认准发行方；也可以在官网下载页扫码。

手机和电脑可以共用同一个钱包：在手机上选「导入钱包」，输入同一组 12 个助记词即可看到相同地址和资产。不要在别人的手机或不信任的设备上导入助记词。

## 结果与注意事项

* 浏览器工具栏出现小狐狸图标，网络已切到 **BNB Chain**，地址以 `0x` 开头。
* 从交易所提 BNB 到这个地址时，网络要选 **BNB Chain（BEP-20）**，选错网络资产可能不到账。
* 助记词只离线保存；怀疑泄露时，立刻新建钱包并把资产转过去。
* 安装钱包免费，链上操作才需要 BNB 作为 Gas。

## 常见问题

### Q: 安装后找不到小狐狸图标？

**A:** 点浏览器右上角的扩展程序图标，在列表里找到 MetaMask，点旁边的固定按钮。也可以打开 `chrome://extensions` 确认扩展已启用。

### Q: 忘记登录密码怎么办？

**A:** 登录密码只用于本机解锁。在 MetaMask 登录页选择「忘记密码」，用助记词重新导入钱包并设置新密码即可。

### Q: 助记词丢了还能找回吗？

**A:** 不能。助记词是钱包的唯一凭证，MetaMask 和 GTokenTool 都无法找回。请务必在创建时离线备份。

### Q: 为什么钱包里显示 0 BNB？

**A:** 新钱包没有余额是正常的。从交易所或别的钱包转入 BNB 后才会显示；转账时网络要选 BNB Chain。

### Q: 一定要添加 BNB Chain 吗？

**A:** 使用 GTokenTool 的 BSC 工具时需要。新版 MetaMask 可能已经把 BNB Chain 放在网络列表里，选中或点「添加」即可。

### Q: 电脑和手机是同一个钱包吗？

**A:** 用同一组助记词导入，就是同一个钱包、同一个地址；不导入则是两个独立钱包。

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
