---
icon: toolbox
description: 合约靓号、代币快照、图片上传、所有权、合约调用、铭文铭刻与流动性修复等链上工具。
---

# 工具

不用发币也能用的链上工具：合约靓号、代币快照、批量上传图片、读写任意合约、把字符串写进交易 calldata、转移或放弃合约所有权、把 V2 池子的储备调到目标值。多数操作只需要一个 EVM 钱包和 Gas。

每篇教程按「准备事项 → 操作步骤 → 结果与注意事项 → 常见问题」的顺序编写。涉及写入的工具都会在签名前先模拟执行，参数不对时在签名前拦下，避免白付 Gas。

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-key">:key:</i></h3></td><td><strong>所有权工具：转移 / 放弃合约所有权</strong></td><td>读取 owner()，转给新地址或永久放弃</td><td><a href="ownership.md">ownership.md</a></td></tr><tr><td><h3><i class="fa-square-terminal">:square-terminal:</i></h3></td><td><strong>合约调用工具：粘贴 ABI 读写任意合约</strong></td><td>按 ABI 列出方法，可重复调用 N 次</td><td><a href="call.md">call.md</a></td></tr><tr><td><h3><i class="fa-pen-nib">:pen-nib:</i></h3></td><td><strong>EVM 铭文铭刻</strong></td><td>文本或十六进制写进 calldata，支持多钱包批量</td><td><a href="inscriber.md">inscriber.md</a></td></tr><tr><td><h3><i class="fa-fill-drip">:fill-drip:</i></h3></td><td><strong>修复流动性</strong></td><td>输入目标储备，合约只补差额并铸 LP</td><td><a href="repair-liquidity.md">repair-liquidity.md</a></td></tr><tr><td><h3><i class="fa-cube">:cube:</i></h3></td><td><strong>合约靓号工具</strong></td><td>扫 CREATE2 salt，让地址带 8888 这类标记</td><td><a href="../../kuai-jie-gong-ju/vanity-address-generator.md">../../kuai-jie-gong-ju/vanity-address-generator.md</a></td></tr><tr><td><h3><i class="fa-camera-viewfinder">:camera-viewfinder:</i></h3></td><td><strong>代币快照</strong></td><td>导出持币地址与余额，可筛选后导出</td><td><a href="../../kuai-jie-gong-ju/token-snapshot.md">../../kuai-jie-gong-ju/token-snapshot.md</a></td></tr><tr><td><h3><i class="fa-camera-viewfinder">:camera-viewfinder:</i></h3></td><td><strong>批量上传图片</strong></td><td>传图取链接，可直接写进合约</td><td><a href="../../kuai-jie-gong-ju/upload-images.md">../../kuai-jie-gong-ju/upload-images.md</a></td></tr></tbody></table>
