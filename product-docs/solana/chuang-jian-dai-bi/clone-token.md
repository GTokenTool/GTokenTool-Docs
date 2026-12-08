---
description: 輸入已有代幣的合約地址，自動讀取其資訊，修改後一鍵建立一個新的獨立代幣。
icon: copy
---

# Solana 代幣克隆教學

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 代幣克隆教學" — id: tkylhYFEsA9ZAZJvoNf5, path: /solana/chuang-jian-dai-bi/clone-token

***

### description: 輸入已有代幣的合約地址，自動讀取其資訊，修改後一鍵建立一個新的獨立代幣。

## Solana 代幣克隆教學

GTokenTool 的代幣克隆工具會讀取一個現有 Solana 代幣的引數（名稱、簡稱、精度、總供應量、簡介、Logo 等），自動填進建立表單。你可以在此基礎上修改，再一鍵建立一個新代幣，不需要編寫程式碼，也省去了逐項手動填寫可能帶來的錯誤。

克隆出來的是一個全新的、獨立的代幣，合約地址與原代幣不同，兩者在鏈上沒有任何關聯。適合需要快速釋出同型別代幣、做原型或測試的專案方和開發者。

### 影片教程

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

### 準備事項

1. 一臺電腦或手機。
2. Solana 錢包（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/auxiliary-tutorial/phantom-wallet-installation)）。
3. 平臺服務費為 0.05 SOL。加上賬戶租金、網路費等雜項後，錢包實際要準備的會多於 0.05 SOL，可能需要約 0.15 SOL，具體以頁面提交前顯示為準。
4. 要克隆的代幣合約地址（一個有效的 Solana 代幣地址）。
5. 網路連線穩定。如遇操作失敗，建議換一個更穩定的網路，或開啟 VPN 全域性模式。

### 操作步驟

#### 1. 連線錢包

開啟代幣克隆頁面：[https://sol.gtokentool.com/zh-TW/Token/cloneToken](https://sol.gtokentool.com/zh-TW/Token/cloneToken)

頁面右上角可以切換語言。選擇 **Main** 網路節點，然後點選連線錢包並在錢包中確認。下圖使用測試網演示，實際操作請選擇 Main。

<figure><img src="../../.gitbook/assets/tw-4Ep3RKSkqbwS9VIxRqlu-Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>連線錢包並選擇網路</p></figcaption></figure>

#### 2. 輸入要克隆的代幣合約地址

在輸入框中貼上要克隆的代幣合約地址。

<figure><img src="../../.gitbook/assets/zh-TW-cloneToken-02-form.png" alt=""><figcaption><p>輸入代幣地址</p></figcaption></figure>

如果還不知道合約地址，可以在第三方行情平臺或鏈上查詢。以下是幾個常用平臺中合約地址的位置：

AVE（[https://ave.ai](https://ave.ai)）：

<figure><img src="../../.gitbook/assets/tw-9xPf0vpWiO9gIrwDNmy4-1.png" alt=""><figcaption><p>AVE頁面</p></figcaption></figure>

Dexscreener（[https://dexscreener.com](https://dexscreener.com)）：

<figure><img src="../../.gitbook/assets/tw-0zlHvUfvETub9Q7V7oUO-2.png" alt=""><figcaption><p>Dexscreener頁面</p></figcaption></figure>

GMGN（[https://gmgn.ai](https://gmgn.ai)）：

<figure><img src="../../.gitbook/assets/tw-s6KH974xPP4p86qcP8P4-3.png" alt=""><figcaption><p>GMGN頁面</p></figcaption></figure>

PUMP（[https://pump.fun](https://pump.fun)）：

<figure><img src="../../.gitbook/assets/tw-Ltf5JuGU4tXfknGpUxNP-4.png" alt=""><figcaption><p>PUMP頁面</p></figcaption></figure>

#### 3. 檢視讀取到的代幣資訊

輸入地址後，工具會讀取原代幣的資訊並自動填入表單，包括代幣全稱、代幣簡稱、代幣精度、總供應量、簡介和 Logo。請先核對讀取結果，確認是你要克隆的代幣。

<figure><img src="../../.gitbook/assets/tw-kDOyNSzg9KCRZFNuSXAm-Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>檢視代幣資訊</p></figcaption></figure>

#### 4. 修改克隆資訊和許可權配置

按需要修改各項資訊，例如更換代幣全稱或上傳新的 Logo（建議尺寸 1000×1000 畫素，支援 png、jpg、gif；如果無法上傳圖片，請切換網路）。不需要改的專案保持原樣即可。

然後在許可權配置中決定是否放棄更新、凍結、增發等許可權。各項許可權的含義與普通發幣相同，可參考 [Solana一鍵發幣教程](token-creation.md) 中的“高階選項設定”。

<figure><img src="../../.gitbook/assets/tw-kDOyNSzg9KCRZFNuSXAm-Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>修改代幣資訊</p></figcaption></figure>

#### 5. 提交，完成克隆

確認資訊無誤後提交。錢包彈出交易確認時，點選“`Confirm`”。完成後頁面會彈窗顯示新代幣的地址。

<figure><img src="../../.gitbook/assets/tw-0pqYmGh9uW37AHJjEthz-Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/tw-95Mc38pzz2wyZiSbz6Zx-Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>代幣合約地址顯示</p></figcaption></figure>

### 結果與注意事項

* 彈窗顯示新代幣地址、並能在“管理代幣”頁面找到它，即表示克隆完成。
* 新代幣的合約地址與原代幣不同，是一個完全獨立的代幣。
* 放棄許可權後無法恢復，請在提交前確認許可權配置。

### 常見問題

#### Q: 克隆出來的代幣合約地址（CA）會一樣嗎？

**A:** 不一樣。在 Solana 上，每個代幣的合約地址（Mint Address）都基於特定金鑰對生成，具有唯一性。即使後設資料完全相同，克隆出的新代幣也會有一個全新的合約地址，它是一個獨立的專案，與原代幣在鏈上沒有任何資產關聯。

#### Q: 克隆代幣需要多少費用？

**A:** 收費標準與普通代幣建立一致：平臺服務費為 0.05 SOL。此外還需要支付少量 Solana 網路費和賬戶租金，所以錢包實際要準備的會多於 0.05 SOL，具體以頁面提交前顯示為準。

#### Q: 可以克隆 Token-2022 的代幣嗎？

**A:** 可以。克隆工具主要複製 SPL 代幣的後設資料，Token-2022 代幣同樣支援。

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**

\</cursor\_untrusted\_data\_1337>
