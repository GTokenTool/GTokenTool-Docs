---
description: 合約靚號、代幣快照、圖片上傳、所有權、合約呼叫、銘文銘刻與流動性修復等鏈上工具。
---

# 工具

不用發幣也能用的鏈上工具：合約靚號、代幣快照、批次上傳圖片、讀寫任意合約、把字串寫進交易 calldata、轉移或放棄合約所有權、把 V2 池子的儲備調到目標值。多數操作只需要一個 EVM 錢包和 Gas。

每篇教程按「準備事項 → 操作步驟 → 結果與注意事項 → 常見問題」的順序編寫。涉及寫入的工具都會在簽名前先模擬執行，引數不對時在簽名前攔下，避免白付 Gas。

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h3><i class="fa-key">:key:</i></h3></td><td><strong>所有權工具：轉移 / 放棄合約所有權</strong></td><td>讀取 owner()，轉給新地址或永久放棄</td><td><a href="ownership.md">ownership.md</a></td></tr><tr><td><h3><i class="fa-square-terminal">:square-terminal:</i></h3></td><td><strong>合約呼叫工具：貼上 ABI 讀寫任意合約</strong></td><td>按 ABI 列出方法，可重複呼叫 N 次</td><td><a href="call.md">call.md</a></td></tr><tr><td><h3><i class="fa-pen-nib">:pen-nib:</i></h3></td><td><strong>EVM 銘文銘刻</strong></td><td>文本或十六進位制寫進 calldata，支援多錢包批次</td><td><a href="inscriber.md">inscriber.md</a></td></tr><tr><td><h3><i class="fa-fill-drip">:fill-drip:</i></h3></td><td><strong>修復流動性</strong></td><td>輸入目標儲備，合約只補差額並鑄 LP</td><td><a href="repair-liquidity.md">repair-liquidity.md</a></td></tr><tr><td><h3><i class="fa-cube">:cube:</i></h3></td><td><strong>合約靚號工具</strong></td><td>掃 CREATE2 salt，讓地址帶 8888 這類標記</td><td><a href="../../kuai-jie-gong-ju/vanity-address-generator.md">../../kuai-jie-gong-ju/vanity-address-generator.md</a></td></tr><tr><td><h3><i class="fa-camera-viewfinder">:camera-viewfinder:</i></h3></td><td><strong>代幣快照</strong></td><td>匯出持幣地址與餘額，可篩選後匯出</td><td><a href="../../kuai-jie-gong-ju/token-snapshot.md">../../kuai-jie-gong-ju/token-snapshot.md</a></td></tr><tr><td><h3><i class="fa-camera-viewfinder">:camera-viewfinder:</i></h3></td><td><strong>批次上傳圖片</strong></td><td>傳圖取連結，可直接寫進合約</td><td><a href="../../kuai-jie-gong-ju/upload-images.md">../../kuai-jie-gong-ju/upload-images.md</a></td></tr></tbody></table>
