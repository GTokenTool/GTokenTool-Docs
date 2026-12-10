---
---

# 常見錯誤排查

下面把常見問題按場景列出，每項給出快速排查步驟與可行解決方法。遇到緊急問題時先按本頁檢查，仍未解決再到社群 [Telegram 官方群](https://t.me/gtokentool) 尋求幫助。

{% hint style="warning" %}
在動任何“Reset”或“Remove”操作之前，請確保您有正確的助記詞/私鑰備份！任何誤操作都可能導致資產無法恢復。
{% endhint %}

### 1. 錢包連線問題

**問題表現：**&#x44;App 無法連線錢包 / 收不到彈窗授權。

\*\*排查步驟：\*\*1. 確認當前錢包已解鎖並且在正確的瀏覽器（或移動 App）上執行。 2. 檢查是否處於正確網路（檢視 MetaMask 頂部網路選擇）。 3. 關閉並重新開啟瀏覽器擴充套件或移動 App；若仍不行，嘗試切換 RPC（使用備用公共節點）。 4. 若使用瀏覽器外掛，清除頁面快取或在無痕模式/另一個瀏覽器試試。 5. 檢查是否有廣告攔截器或隱私外掛阻止彈窗（停用後重試）。

### 2. 交易失敗 / revert（合約回退）

**問題表現：**&#x4EA4;易被打包但狀態為失敗（reverted），提示 revert 或內含錯誤說明。

\*\*排查步驟：\*\*1. 在區塊瀏覽器檢視該 tx 的詳細失敗原因（有時返回了 revert 的字串訊息）。 2. 檢查輸入引數：目標地址、數量、合約方法名是否正確。 3. 對 ERC20 轉賬：確認傳送者已批准（approve）足夠額度給合約。 4. 若是合約呼叫，確認合約邏輯（例如：合約有白名單、最小持倉、暫停開關等）。聯絡合約開發者或檢查合約公開文件。 5. 對代幣建立/部署失敗，注意合約部署的初始化引數與 constructor 是否正確。

**解決建議：**\* 在測試網先復現（強烈推薦）。

* 如果是 allowance 問題，先呼叫 approve，再執行轉賬/交換。
* 若是合約自身邏輯導致，需開發者修復或按合約要求操作。

### 3. Gas 不足 / Gas 估算失敗

**問題表現：**&#x53D1;送交易被拒絕（insufficient funds）、估算 Gas 失敗、或一直處於 pending。

\*\*排查步驟：\*\*1. 確認賬戶中有足夠的原生代幣（鏈的 Gas 代幣，例如 ETH/BNB/OKB/XPL），並非代幣餘額。 2. 對於支援代付或穩定幣支付的鏈，確認是否需要額外的原生代幣作為最小手續費。 3. 如果交易 pending 太久，可在錢包裡使用“Speed up”（加價替換）或“Cancel”（傳送一筆 nonce 相同、Gas 更高的空 tx 來替換）功能。 4. 若錢包無法估算 Gas，嘗試更換 RPC（臨時切換到 Infura/Alchemy/公共節點）並重新發送。 5. 若頻繁出現估算失敗，可能是 RPC 節點問題或合約有大量計算導致估算超時，建議使用付費節點或分步呼叫合約（減少單次複雜度）。

### 4. 交易卡在 pending（掛單）

**問題表現：**&#x4EA4;易一直 pending，既不失敗也不確認。

\*\*排查步驟：\*\*1. 在區塊瀏覽器檢視交易的 Gas Price 與當前鏈的平均 Gas Price 是否偏低。 2. 如果偏低，使用錢包的 Speed Up 功能以更高 Gas Price 替換；或在高階錢包中“替換交易”（same nonce, higher fee）。 3. 若想取消，傳送 nonce 相同、Gas Price 更高但不做實際操作的“取消”交易（注意風險，並確保操作前已備份助記詞）。 4. 若 RPC 節點有問題（節點不同步），請切換節點再查詢。

### 5. 代幣轉賬但餘額未顯示 / 合約未驗證

**問題表現：**&#x74;x 顯示成功，但錢包頁面沒有顯示代幣餘額，或合約在瀏覽器上未驗證。

\*\*排查步驟：\*\*1. 確認在正確網路下檢視餘額（有時會把代幣發到其他鏈）。 2. 如果是新代幣，手動在錢包中“新增代幣”（使用合約地址與鏈的 token 標準）。 3. 合約未驗證：在瀏覽器（Etherscan / BaseScan / BscScan / PlasmaScan）搜尋合約地址，若未驗證，可聯絡發行方或按瀏覽器指引提交原始碼驗證。 4. 若合約地址是 0x...，但交易顯示成功且日誌有 Transfer，說明鏈上已經有轉賬，只是錢包未顯示該 token 的後設資料。

**解決建議：**\* 手動新增 token 合約與小數位（decimals）資訊。

* 推薦專案方在鏈上釋出並驗證合約原始碼以提高使用者信任度。

### 6. 授權（approve）與被盜風險

**問題表現：**&#x6388;權給合約後無法撤回或擔心被盜。

\*\*排查步驟與建議：\*\*1. 使用 Revoke.cash / Etherscan Token Approvals 檢視並撤銷大額或不再使用的授權。 2. 對不熟悉的合約不要授予 unlimited（無限）授權，優先設定最小額度或一次性授權。 3. 定期檢查授權列表，必要時撤銷高風險授權。

### 7. 錢包顯示“網路不匹配”或鏈引數錯誤

**問題表現：**&#x4D;etaMask 報錯“已連線到錯誤的網路”或交易失敗提示鏈 ID 不符。

\*\*排查步驟：\*\*1. 檢查錢包網路設定中的 RPC URL 與 Chain ID 是否與您要操作的鏈一致。 2. 若使用自定義 RPC，確認填入的 RPC 與 Chain ID、Symbol 匹配。 3. 對新鏈（如 Plasma、X Layer）一定要檢查是否需要額外的 Gas 代幣（OKB、XPL 等）。

### 8. 硬體錢包（Ledger/Trezor）常見問題

**問題表現：**&#x7B7E;名一直等待 / 裝置未檢測到簽名請求。

\*\*排查步驟：\*\*1. 確保硬體錢包的韌體與管理應用（Ledger Live）已更新到最新版。 2. 在連線硬體錢包時，使用官方提供的橋接軟體（如 Ledger Live 或相應的瀏覽器外掛）。 3. 若簽名被拒絕，檢查硬體錢包上是否正確顯示交易詳情（金額、接收地址、鏈）。 4. 某些複雜合約呼叫需要在硬體錢包上手動確認額外資料；仔細閱讀並確認。

### 9. 常用快速自救命令（高階使用者）

* 更換 RPC：在錢包網路設定裡新增/切換到穩定節點（Infura/Alchemy/QuickNode）。
* 重置 MetaMask 賬戶（僅清除本地交易歷史，不會刪除資產）：「Settings → Advanced → Reset Account」。在重置前務必確認已備份助記詞。
* 檢視 nonce 與替換交易：使用區塊瀏覽器檢視最新 nonce 併發送 nonce 相同的新交易覆蓋舊交易。

\*\*\*注意：使用 GTokenTool 時，90% 問題來自 **錢包配置**或 **網路問題**。

{% hint style="success" %}
1. 重新整理頁面 + 切換網路。
2. 清空錢包快取 (MetaMask: Settings > Advanced > Reset)。
3. 檢查 Tx Hash 在瀏覽器中狀態。
{% endhint %}

### 錯誤列表與解決方案速覽

|                錯誤訊息               |      原因      |                   解決方案                  |
| :-------------------------------: | :----------: | :-------------------------------------: |
|           **Out of Gas**          | Gas Limit 太低 | 手動加 Gas Limit 至 500k+。GTokenTool 預設安全值。 |
|       **Nonce Too Low/High**      |   Nonce 衝突   |     錢包等待上一筆確認，或手動設定下一個 Nonce (瀏覽器查)。    |
|       **Insufficient Funds**      |     餘額不足     |    確認 Gas 代幣 (BNB/ETH/OKB)，預留 0.1 單位。   |
|    **Replacement Transaction**    |     重複簽名     |       取消上一筆，或加速 (加 Priority Fee)。       |
| **RPC Error / Network Not Found** |    RPC 失效    |              切換備用 RPC 資源列表。             |
|         **User Rejected**         |     簽名拒絕     |               確認彈窗無誤，重連錢包。              |
|   **Contract Deployment Failed**  |    合約程式碼問題    |        檢查引數 (總供應 >0，無特殊字元)。測試網驗證。       |
|         **Low Gas Price**         |     小費太低     |        提高 Priority Fee 至 1 Gwei+。       |
|       **Execution Reverted**      |     合約邏輯錯    |           檢視詳情 Tx，常見於 LP 池不存在。          |
|         **MetaMask Stuck**        |  Gas 估算 Bug  |         啟用 "Advanced Gas"，手動設定。         |

\*\*仍未解決？\*\*加入 [Telegram 官方群](https://t.me/gtokentool) 截圖求助。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
