---
description: 创建质押挖矿矿池：设置每日奖励、挖矿时长、锁仓期与推荐返利，用户质押代币按秒挖奖励。
---

# 创建质押挖矿

**[打开工具](https://www.gtokentool.com/mining?chainId=56)** <!-- tool-cta -->

质押挖矿是把代币放进矿池，按时间持续产出另一种代币的玩法。用户质押得越多、质押得越久，累计的奖励越多；奖励按秒累计，可以随时领取，解押时拿回原来的代币。

GTokenTool 的质押挖矿工具可以一键部署矿池：设置开始时间、挖矿时长、每日奖励和锁仓期即可。创建后用户可以在矿池页质押、解押和领取收益，项目方可以在管理页补项目资料、调整锁仓时长。



## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），钱包里准备原生币支付部署费与 Gas。
2. 确定两个代币：
   * **质押代币**：用户质押进来的代币。
   * **奖励代币**：用户挖到的奖励，由创建者钱包发放。
3. 奖励代币要准备足额：**总奖励 = 每日奖励 × 挖矿天数**。部署时会先授权给即将创建的矿池，再由矿池从创建者钱包拉取。
4. 决定是否设置单地址最小/最大质押量、推荐返利和锁仓期。

## 操作步骤

### 1. 连接钱包并选择网络

打开 [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56)，连接钱包并选择网络。部署费按当前网络显示。

<figure><img src="../.gitbook/assets/mx-mining-form.png" alt=""><figcaption><p>填写挖矿参数</p></figcaption></figure>

### 2. 填写挖矿参数

<figure><img src="../.gitbook/assets/mx-mining-form.png" alt=""><figcaption><p>填写质押代币、奖励代币与每日奖励</p></figcaption></figure>

* **开始时间**：到点才开始计息，可以设为将来。
* **挖矿时长（天）**：矿池运行多少天。
* **质押代币**：用户质押进来的 ERC-20 代币地址。
* **奖励代币**：用户挖到的奖励代币地址。页面会自动读取名称与精度。
* **所有者地址**：矿池管理员，可以修改项目资料与锁仓时长。默认是当前钱包。
* **每日奖励**：每天发放多少奖励代币，支持小数。

### 3. 可选限制

<figure><img src="../.gitbook/assets/mx2-mining-1.png" alt=""><figcaption><p>设置锁仓期与单地址上限等可选限制</p></figcaption></figure>

* **最大质押**：限制每个地址最多质押多少。
* **最小质押**：限制每个地址至少质押多少。
* **推荐返利（%）**：邀请人可以从下级的挖矿收益里分成。
* **锁仓期（天）**：用户质押后要等这么多天才能解押；填 0 表示不锁仓。

页面会实时计算「总奖励数量」，提交前核对它和钱包里的奖励代币余额是否匹配。

### 4. 核对费用并创建

页面底部会显示部署服务费。确认参数后点 `确认创建质押挖矿`，在钱包里完成奖励代币授权并支付部署费和 Gas。授权额度足够时会跳过授权，直接部署。

<figure><img src="../.gitbook/assets/mx2-mining-submit.png" alt=""><figcaption><p>核对部署费后创建矿池</p></figcaption></figure>

## 结果与注意事项

* 矿池会出现在 [质押挖矿列表](https://www.gtokentool.com/miningList)，用户可以按质押代币地址搜索并进入质押页。
* 矿池页会展示参与人数、总质押量、起止时间、总发放量、锁仓时长和质押/奖励代币。用户在这里质押、解押和领取收益。

<figure><img src="../.gitbook/assets/mx-mining-pool.png" alt=""><figcaption><p>矿池页展示的链上数据</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-mining-stake.png" alt=""><figcaption><p>用户质押与领取收益</p></figcaption></figure>

* 所有者在 [矿池管理](https://www.gtokentool.com/mining/info?chainId=56) 里可以：
  * 修改项目名称、简介、官网、Telegram、Twitter、YouTube，质押页会展示这些信息；
  * 修改锁仓时长，修改后从用户最后一次质押开始计算；
  * 查看质押量、奖励余额等链上信息。
* 除项目资料和锁仓时长外，奖励、时长、额度等参数在创建后不可修改。

<figure><img src="../.gitbook/assets/mx-mining-manage.png" alt=""><figcaption><p>矿池管理页</p></figcaption></figure>

## 常见问题

### Q: 奖励是怎么计算的？

**A:** 按秒累计。矿池的每日奖励固定，用户按自己的质押量占全网质押量的比例瓜分；页面显示的待领取收益是链上实时快照，可以随时领取。

### Q: 用户质押的代币会被拿走吗？

**A:** 不会。质押期间代币由矿池合约保管，解押后返回给用户。创建者需要准备的是奖励代币，不是用户的质押代币。

### Q: 锁仓期内能解押吗？

**A:** 不能。锁仓期从用户最后一次质押开始计算，到期后才能解押。锁仓期内仍可领取已产出的奖励。

### Q: 创建后还能改每日奖励或挖矿时长吗？

**A:** 不能。这两个参数写在合约里。所有者可以修改项目资料与锁仓时长，其他参数需要重新创建矿池。

### Q: 奖励池发完了会怎样？

**A:** 矿池仍可质押，但不再产生新的奖励，需要项目方补充奖励代币后才会继续发放。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
