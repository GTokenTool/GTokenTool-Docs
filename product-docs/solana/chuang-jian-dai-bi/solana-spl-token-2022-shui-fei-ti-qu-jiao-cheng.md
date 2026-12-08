---
description: 用提取許可權錢包，把 Token-2022 轉賬稅暫扣在各賬戶中的手續費提取到自己的賬戶。
icon: lock
---

# Solana SPL Token-2022 稅費提取教學

帶轉賬稅擴充套件的 Token-2022 代幣，每次轉賬收取的手續費不會直接到賬，而是暫扣在各個持幣賬戶裡。稅費提取工具會掃描這些暫扣餘額，並把它們提取到提取許可權錢包名下的代幣賬戶。

本工具只適用於帶轉賬稅擴充套件的 Token-2022 代幣。標準 SPL 代幣、早期代幣，以及沒有手續費擴充套件的 Token-2022，載入地址時就會提示不支援：它們本身不暫扣手續費，沒有可提取的金額。建立手續費代幣的方法見 [Solana SPL Token 2022手續費代幣建立教程](token-2022-creation.md)。

## 準備事項

開始前請確認兩件事：

* **連線的錢包必須是該代幣當前的提取許可權**（withdraw withheld authority）。提取許可權已放棄或從未設定時，暫扣手續費無法釋放，會一直留在持幣賬戶裡；轉賬稅配置本身也只有當前許可權錢包才能修改。
* **錢包至少持有 0.052 SOL。** 工具需要先付網路費和優先費才會開始掃描，服務費 0.05 SOL 附加在最後一筆提取交易中。

## 操作步驟

### 1. 選擇代幣

開啟「稅費提取」，從錢包代幣列表中選擇 Token-2022 代幣，或直接貼上代幣地址。頁面會在鏈上讀取 mint，檢查它是否帶轉賬稅配置。

<figure><img src="../../.gitbook/assets/tw-CtkYqXvUMELN6FS2xcMF-image.png" alt=""><figcaption><p>輸入token-2022代幣</p></figcaption></figure>

### 2. 連線持有提取許可權的錢包

連線持有提取許可權的錢包。頁面顯示的提取許可權地址應與當前錢包地址一致。

<figure><img src="../../.gitbook/assets/tw-pheDzVoKILiXuNNUXUg2-image.png" alt=""><figcaption><p>提取許可權地址和當前錢包地址一致</p></figcaption></figure>

### 3. 掃描並提取

點選掃描並確認提取。工具會掃描該代幣全部 token account 的暫扣餘額（包括池子金庫和程式賬戶），只把暫扣數量大於 0 的賬戶打包進交易，並在頁面上顯示命中賬戶數。

<figure><img src="../../.gitbook/assets/tw-cRr1L5r5IhN2Q82csMTK-image.png" alt=""><figcaption><p>點選掃描並提取</p></figcaption></figure>

* 每筆交易最多包含 30 個賬戶，所有交易共用一個 blockhash，一次簽名後依次傳送並逐筆確認。
* 暫扣手續費會進入你名下該代幣的關聯代幣賬戶。賬戶不存在時，會在第一筆交易裡自動建立，租金約 0.00204 SOL，之後關閉賬戶可以退回。
* 頁面最後會給出最後一筆交易的連結。

## 結果怎麼看

* 提取不會增發代幣，也不會改變總量：手續費在每次轉賬時已從付款方扣除，提取只是把暫扣餘額轉進你的賬戶。
* 實際數量可能和“交易額 × 稅率”算出來的不一樣：稅率由基點費率和單筆上限共同決定，暫扣餘額是多筆轉賬的累計，還可能跨越費率調整前後。
* 提示“沒有可提取的手續費”，通常是啟用轉賬稅後還沒發生過轉賬，或者已經提取過。轉入池子或程式賬戶的轉賬同樣計稅，同樣計入暫扣。
* 不能把手續費提到其他錢包：提取交易由許可權錢包簽名，只會轉進它自己的代幣賬戶。要提到別的地址，必須先把提取許可權轉給它。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
