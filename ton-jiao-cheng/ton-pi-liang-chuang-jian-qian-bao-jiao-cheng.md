---
description: 在浏览器本地批量生成 TON V4R2 钱包地址和私钥，并导出 Excel。
icon: wallet
---

# TON批量创建钱包教程

批量创建钱包工具用于一次生成多个 TON 钱包地址和私钥：填写数量、点「生成钱包」，密钥对在浏览器本地创建，生成过程显示实时进度，可随时停止，结果可整份导出 Excel。适合在批量发送、批量归集前准备小号钱包。

生成数量没有 500 上限；再次生成会用新一批替换当前表格，不会累加。新钱包初始余额为 0 TON，需要先转入 TON 才能发起交易。

## 准备事项

1. 建议先断开网络，再生成钱包，降低私钥在联网环境暴露的风险。
2. 确定要生成的数量；没有固定上限，建议先小批量试跑，几千个可以分多轮生成并分别导出。
3. 准备一个离线保存位置（U 盘、离线电脑等），导出的 Excel 是明文。
4. 明白导出文件就等于钱包控制权：谁拿到文件，谁就能动用这些地址里的资产。

## 操作步骤

### 1. 打开批量创建钱包页

打开页面：[https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

页面不需要连接钱包，填数量即可生成。

<figure><img src="../.gitbook/assets/ton-batch-wallets-2026-12.png" alt="批量创建钱包"><figcaption><p>批量创建钱包：输入数量后生成或导出</p></figcaption></figure>

### 2. 填写生成数量

在「输入数量」里填要生成的钱包个数。没有 500 上限；数量越大生成时间越长。

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="输入生成数量"><figcaption><p>输入数量，例如 3 个</p></figcaption></figure>

### 3. 点击生成钱包

点「生成钱包」后，页面会显示「生成中 x / 总数」和进度条，表格每 25 个更新一次。生成过程中可以随时点「停止」，已经生成的钱包会保留。

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="生成进度"><figcaption><p>生成中显示进度，可随时停止（助记词已打码）</p></figcaption></figure>

全部生成完后，表格会列出每个钱包的地址和私钥（助记词）；截图里的助记词已打码。

<figure><img src="../.gitbook/assets/ton-batch-wallets-generated-2026-12.png" alt="生成结果"><figcaption><p>生成完成：地址和私钥（截图已打码）</p></figcaption></figure>

### 4. 导出 Excel 并离线保存

点「导出 Excel」，把当前生成的钱包整份导出。导出文件包含地址和私钥，属于明文敏感信息，请保存到离线位置，不要放在网盘、聊天记录或公开仓库里。

如果准备生成下一批，先导出当前这批；新一批会替换当前表格，不会累加。

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="导出 Excel"><figcaption><p>点「导出 Excel」导出整份钱包</p></figcaption></figure>

## 结果与注意事项

* 表格里出现地址和私钥，并且能导出 Excel，即表示生成完成。
* 数量没有固定上限；再次生成会替换当前表格，不会累加。数量大时建议分多轮，每轮先导出 Excel。
* 私钥只在本地生成和保存，页面不会上传；但仍建议断网生成，并在离线设备上保存导出文件。
* 新钱包里没有 TON，也没有链上账户；需要先转入 TON 才能发送交易或归集资产。

## 常见问题

### Q: 生成的钱包真的归我吗？

**A:** 是。私钥在浏览器本地生成，谁持有私钥谁就控制钱包；平台不保存你的私钥。

### Q: 导出文件丢了能找回吗？

**A:** 不能。导出文件是恢复这些钱包的唯一凭证，丢失后无法找回，请离线备份。

### Q: 一次能生成多少个？

**A:** 没有 500 上限；实际能生成多少取决于浏览器和设备。建议先小批量试跑，几千个可以分多轮生成并分别导出 Excel。

### Q: 新钱包里有余额吗？

**A:** 没有。新钱包初始为 0 TON，需要先从其他钱包转入 TON 才能发起交易。

### Q: 私钥会被上传到服务器吗？

**A:** 不会。生成过程在浏览器本地完成，私钥不会上传；但导出文件是明文，请自行妥善保管。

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
