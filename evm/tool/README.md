---
description: 所有权、合约调用、EVM 铭文铭刻与流动性修复四个链上工具的入口。
---

# 工具

四个不用发币也能用的链上工具：读写任意合约、把字符串写进交易 calldata、转移或放弃合约所有权、把 V2 池子的储备调到目标值。多数操作只需要一个 EVM 钱包和 Gas。

每篇教程按「准备事项 → 操作步骤 → 结果与注意事项 → 常见问题」的顺序编写。涉及写入的工具都会在签名前先模拟执行，参数不对时在签名前拦下，避免白付 Gas。

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-key">:key:</i></h3></td><td><strong>所有权工具：转移 / 放弃合约所有权</strong></td><td>读取 owner()，转给新地址或永久放弃</td><td><a href="ownership.md">ownership.md</a></td></tr><tr><td><h3><i class="fa-square-terminal">:square-terminal:</i></h3></td><td><strong>合约调用工具：粘贴 ABI 读写任意合约</strong></td><td>按 ABI 列出方法，可重复调用 N 次</td><td><a href="call.md">call.md</a></td></tr><tr><td><h3><i class="fa-pen-nib">:pen-nib:</i></h3></td><td><strong>EVM 铭文铭刻</strong></td><td>文本或十六进制写进 calldata，支持多钱包批量</td><td><a href="inscriber.md">inscriber.md</a></td></tr><tr><td><h3><i class="fa-fill-drip">:fill-drip:</i></h3></td><td><strong>修复流动性</strong></td><td>输入目标储备，合约只补差额并铸 LP</td><td><a href="repair-liquidity.md">repair-liquidity.md</a></td></tr></tbody></table>
