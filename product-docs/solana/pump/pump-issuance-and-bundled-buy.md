---
description: 在 Pump.fun 建立代幣，並把建立錢包首買與匯入錢包的買入放進同一個 Jito Bundle。
---

# PUMP發幣和捆綁買入教程

開啟「Pump 開盤並買入」後，你可以填寫代幣資訊並上傳 Logo，在建立 pump.fun 代幣的同一筆 Jito Bundle 裡完成建立錢包的首筆買入，以及（可選）多個匯入錢包的買入。整捆交易原子執行：全部成功或全部失敗。未連線錢包時，頁面底部操作按鈕顯示為 **Connect**；連線後才會出現「立即建立」和賄賂小費檔位。

## 影片教程

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## 準備事項

1. Solana 錢包（[幻影錢包 Phantom 安裝教程](../auxiliary-tutorial/phantom-wallet-installation.md)）。頂欄網路請確認為 **Solana Mainnet**。
2. 建立錢包內準備足夠的 SOL，用於：建立錢包「購買數量」首買、平臺服務費、Jito 小費（連線後設置）、網路費，以及可選的「提前生成代幣合約」(0.08 SOL)。
3. 代幣名稱、簡稱、簡介與 Logo（建議 256×256，png / jpg / jpeg / gif）。
4. 若啟用「匯入小號優先買入代幣」，另備匯入錢包及其各自買入金額；請勿在聊天或文件中貼上私鑰。
5. **費用（以頁面當前顯示為準）**：發行區寫明每個地址 **0.02 SOL**，並由建立的錢包支付服務費。同頁指南還寫：VIP 為 0.001；開啟「開盤並遷移買入」後改為 0.1 SOL 一口價。指南中的「單次地址上限」寫 Pump 最多 16 個匯入地址、LetsBonk 12 個，而表單發行區寫「最多支援 12 個地址」——兩者不一致時，請以你操作當下頁面實際顯示為準。

## 操作步驟

### 1. 開啟 Pump 開盤並買入頁面

開啟：[https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

頁面標題為「Pump 開盤並買入」。點選右上角 **Connect** 連線錢包，並確認網路為 **Solana Mainnet**。語言切換顯示為「中文」。

<figure><img src="../../.gitbook/assets/pump-bundle-01-full-unconnected.png" alt="Pump 開盤並買入未連線整頁"><figcaption><p>未連線時的整頁：可見代幣資訊、代幣圖示、功能選項、其他錢包買入引數、代幣合約與發行區；發行按鈕為 Connect</p></figcaption></figure>

### 2. 填寫代幣資訊並選擇募集幣種

在「代幣資訊」中填寫：

* **代幣全稱**
* **代幣簡稱**
* **購買數量 (SOL)**：這是建立錢包在開盤交易中的首買金額。頁面說明：pump 發幣所有代幣都會加入流動性，你可以優先買入少部分代幣，請確保發幣錢包有相應餘額。
* **簡介**
* **募集幣種**：SOL 或 USDC

<figure><img src="../../.gitbook/assets/pump-bundle-02-token-fields.png" alt="代幣資訊欄位"><figcaption><p>填寫代幣全稱、簡稱、購買數量，並選擇募集幣種 SOL 或 USDC</p></figcaption></figure>

### 3. 上傳代幣圖示

在「代幣圖示」中拖入或點選上傳 Logo。建議尺寸 256×256 畫素；支援 png、jpg、jpeg、gif。若無法上傳，可嘗試切換網路。

<figure><img src="../../.gitbook/assets/pump-bundle-03-logo-upload.png" alt="代幣圖示上傳區空狀態"><figcaption><p>代幣圖示上傳區：拖入或點選上傳，推薦 256×256</p></figcaption></figure>

### 4. 按需開啟功能選項

「功能選項」中可開關（預設關閉）：

* **新增聯絡方式 （選填）**
* **混亂模式**
* **持有者獎勵**
* **開盤並遷移買入**

首次使用建議先保持後三項關閉，弄清費用與首買要求後再開啟。開啟「新增聯絡方式」後，可填寫官網、電報、推特等空欄位。

<figure><img src="../../.gitbook/assets/pump-bundle-04-options.png" alt="功能選項開關均關閉"><figcaption><p>功能選項：新增聯絡方式、混亂模式、持有者獎勵、開盤並遷移買入</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/pump-bundle-07-contacts-empty.png" alt="新增聯絡方式展開後的空欄位"><figcaption><p>開啟「新增聯絡方式」後，可填寫官網、電報、推特（選填）</p></figcaption></figure>

### 5. （可選）匯入小號優先買入代幣

在「其他錢包買入引數設定」中開啟「匯入小號優先買入代幣」，按頁面提示新增匯入錢包並填寫各自買入金額。服務費由建立錢包支付。

{% hint style="warning" %}
匯入私鑰僅用於在瀏覽器本地簽名。請不要把私鑰發給任何人，也不要在教程截圖或聊天裡暴露私鑰。每個匯入錢包的買入金額不要佔滿餘額，需預留網路費。
{% endhint %}

<figure><img src="../../.gitbook/assets/pump-bundle-05-import-wallets-off.png" alt="匯入小號優先買入代幣開關關閉"><figcaption><p>「匯入小號優先買入代幣」關閉時的引數區；需要時再開啟並按頁面提示匯入</p></figcaption></figure>

### 6. 核對費用與代幣合約選項，連線後建立

「代幣合約」可選「提前生成代幣合約 (0.08 SOL)」。發行區寫明：最多支援 12 個地址，所有服務費由建立的錢包支付；費用每個地址 0.02 SOL。

未連線時，發行按鈕為 **Connect**。連線錢包後，按頁面「怎麼做」選擇賄賂小費檔位（指南示例：0.0001 / 0.0003 / 0.0008 或自定義），核對全部配置後點擊「立即建立」，並在錢包中確認簽名。結果彈窗會顯示合約地址等資訊（本教程不展示已簽名結果截圖）。

同頁指南中的地址上限與表單「最多支援 12 個地址」可能不一致，請以你提交前頁面實際文案為準。

<figure><img src="../../.gitbook/assets/pump-bundle-06-tip-and-fee.png" alt="發行區費用與頁內指南"><figcaption><p>發行區費用說明，以及同頁「如何在 pump.fun 上捆綁買入」指南中的地址上限與服務費說明</p></figcaption></figure>

## 結果與注意事項

* 建立與買入作為一個 Jito Bundle 提交：整包成功或整包失敗。指南寫明未上鍊時建立、買入、服務費和小費都不產生。
* 儲存結果中的代幣合約地址，可在 Solscan 或 Pump.fun 上核對。
* 放棄或寫死的後設資料（名稱、簡稱等）建立後很難再改，提交前請再核對。
* 「混亂模式」「持有者獎勵」「開盤並遷移買入」會改變費用與首買要求，開啟前請讀頁面說明。

## 常見問題

### Q: 其他錢包是同時買入嗎？

**A:** 是。建立代幣、建立錢包首買、服務費和小費都在同一個 bundle 中提交；匯入錢包的買單分組緊隨其後。頁面說明 bundle 會同時提交到多個 Jito block engine。

### Q: 一次開盤最多帶多少個地址？

**A:** 表單發行區寫「最多支援 12 個地址」。同頁指南寫 Pump 最多 16 個匯入地址、LetsBonk 12 個。請以操作當下頁面顯示為準，不要超過你所看到的上限。

### Q: 服務費怎麼算、由誰支付？

**A:** 發行區顯示每個地址 0.02 SOL，由建立的錢包支付。同頁 FAQ 還寫 VIP 0.001；開啟「開盤並遷移買入」後改為 0.1 SOL 一口價；提前生成合約另收 0.08 SOL。

### Q: 建立時的「購買數量」是什麼？

**A:** 這是建立錢包的首買金額。建立錢包餘額要覆蓋首買、服務費、Jito 小費和網路費。

### Q: 整包失敗會扣費嗎？

**A:** 按頁面指南，bundle 原子執行：沒有上鍊時，建立、買入、服務費和小費都不產生。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
