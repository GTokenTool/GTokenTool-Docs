---
description: 市值机器人：用自己的批量钱包刷量、买入、卖出、高抛低吸，支持多条 EVM 链
---

# 市值机器人

**[打开工具](https://www.gtokentool.com/bot/robot?chainId=56)** <!-- tool-cta -->

市值机器人用你生成或导入的一批钱包去买卖自己的代币：交易量和持币活跃度都来自你控制的钱包，而不是租来的。策略有买入、卖出、刷交易量、高抛低吸（含防夹刷量），金额区间、间隔和滑点都可以调，每笔交易都记进运行日志。

## 视频教程

{% embed url="https://youtu.be/wogKatGN3Ls" %}

机器人跑在你自己的浏览器标签页里，不上传服务器；网络跟随页面顶部的网络菜单，主站支持的 EVM 链都能用。

## 准备事项

1. 一个浏览器钱包：MetaMask 或任意 EVM 钱包，用来连接页面主钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 运行钱包：在「机器人钱包」里一次生成一批，或导入已有私钥。私钥只保存在本机浏览器，可以设置解锁方式；每个钱包要单独充值：单笔买入金额 + 一点 Gas。
3. 费用：每笔服务费按链不同（BSC 上 0.0001 BNB/笔，Ethereum 上 0.00003 ETH/笔，以页面显示为准）；开通市值会员后使用平台公用节点不再按笔收费。**市值会员只能在 BNB Chain 开通**，开通后其他链也能用。
4. 代币已经建池：填入合约地址后，面板会自动列出能刷的池子（池子类型、计价币、费率档位）。

## 操作步骤

### 1. 选择网络并连接钱包

打开 [市值机器人](https://www.gtokentool.com/bot/robot?chainId=56)，在顶部网络菜单里选链，点右上角「连接钱包」，选 **Injected**（浏览器扩展钱包，如 MetaMask）。

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 填写代币地址并选择池子

在「1 · 交易标的」里粘贴代币合约地址，面板会自动读取可交易的池子。节点默认是平台节点（会员用公用节点不收费）；池子可以选「自动按流动性」或「手动指定」。

<figure><img src="../.gitbook/assets/bot-target-2026-12.png" alt=""><figcaption><p>填写代币地址，选择节点和池子</p></figcaption></figure>

### 3. 选择策略并设置参数

在「2 · 运行策略」里选一种策略：买入、卖出、刷交易量、高抛低吸或防夹刷量。然后设置每笔金额区间、每一批之间的间隔和滑点；「高级设置」里可以配置目标价和钱包分配。

<figure><img src="../.gitbook/assets/bot-strategy-2026-12.png" alt=""><figcaption><p>选择策略，设置金额、间隔和滑点</p></figcaption></figure>

### 4. 准备钱包并开始运行

在「3 · 运行」里点「管理钱包」，生成或导入运行钱包；先做「钱包准备」（给每个钱包补 Gas 和买入金额），再点「提前授权」。

执行方式选「稳妥」或「快速」，设置每轮钱包数。第一次运行建议每轮 1 个钱包、小额试跑，确认日志里的成交和失败原因正常后再放大。

<figure><img src="../.gitbook/assets/bot-wallets-2026-12.png" alt=""><figcaption><p>机器人钱包：生成或导入批量钱包</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bot-run-2026-12.png" alt=""><figcaption><p>设置执行方式和每轮钱包数，开始运行</p></figcaption></figure>

### 5. 查看运行记录与停止

运行日志按每轮、每笔显示，交易哈希可以直接点开看区块浏览器。切换页面不会停止机器人，关闭或刷新页面才会停止；停止后在同一页把代币和原生币归集到一个地址。

## 结果与注意事项

* 每一轮「买 + 卖」的固定损耗是：买入税 + 卖出税 + 池子手续费 × 2 + 价格冲击 × 2 + Gas × 2。零税池子大约 0.6%–1%，5%/5% 的税币一次来回就超过 10%。
* 刷得过快容易被三明治攻击（夹子），建议先用每轮 1 个钱包并适当拉长间隔。
* 私钥只在本机浏览器，导出件要自己保管好，拿到它的人就能拿走里面的币。
* 机器人跟着标签页运行，关闭或刷新页面会停止正在运行的任务。
* 市值会员只能在 BNB Chain 开通；开通后其他链的机器人也能用公用节点、不按笔收费。

## 常见问题

### Q: 一定要开通会员才能用吗？

**A:** 不开也能跑，但额度更低、每笔服务费更高；开通会员后使用公用节点不再按笔收费。会员只能在 BNB Chain 开通，开通后各链通用。

### Q: 钱包私钥存在哪？

**A:** 生成的钱包存在你的浏览器里，刷新不会丢，也可以随时导出；可以设置解锁方式加密保存。

### Q: 支持哪些链？

**A:** 跟随顶部网络菜单，主站支持的 EVM 链（BNB Chain、Ethereum、Base、Arbitrum、Polygon、opBNB、Core、X Layer、Conflux eSpace、ApeChain、Morph、ARC、Robinhood 等）都能用。

### Q: 为什么会被夹？

**A:** 夹子（三明治攻击）是别人看到你的买单后抢在你前后各插一笔吃掉差价。可以选「防夹刷量」策略，或把间隔拉长、每轮钱包数调小。

### Q: 刷量要花多少成本？

**A:** 每轮买卖的固定损耗见上面「结果与注意事项」；刷量的目标是把固有亏损压到最小，而不是赚钱。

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

