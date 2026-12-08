---
description: 無需編寫程式碼，在 Solana 上一鍵建立 SPL 代幣，支援生成靚號合約地址。
icon: coins
---

# Solana 一鍵發幣教學（可生成靓號）

GTokenTool 的一鍵發幣工具把 SPL 代幣的建立過程做成了視覺化表單：填寫名稱、簡稱、精度、供應量並上傳 Logo，確認後即可在 Solana 上發行代幣，不需要編寫程式碼。工具還支援生成“靚號”合約地址，並可在建立時選擇是否放棄更新、凍結、增發許可權。

本篇介紹標準 SPL 代幣。如需帶轉賬手續費的代幣，請看 [Solana SPL Token 2022手續費代幣建立教程](token-2022-creation.md)。

## 影片教程

{% embed url="https://youtu.be/mn9crkzC3vs?si=t8B6hd5b8YZ32Qix" %}

## 準備事項

1. Solana 錢包（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/auxiliary-tutorial/phantom-wallet-installation)）。
2. 平臺服務費為 0.05 SOL。加上賬戶租金、網路費等雜項後，錢包實際要準備的會多於 0.05 SOL，可能需要約 0.07 SOL 或更多，具體以頁面提交前顯示為準。
3. 準備好翻牆軟體（VPN/加速器），保證網路通暢。
4. 代幣 Logo 和相關資訊（名稱、簡稱、供應量、簡介、社交連結等）。
5. 在手機上發幣時，請使用 Phantom 錢包或歐易 Web3 錢包，不要使用 TP 錢包：TP 錢包無法上傳 Logo。

## 操作步驟

### 1. 連線幻影錢包 Phantom

開啟發幣頁面：[https://sol.gtokentool.com/zh-TW/Token/createToken](https://sol.gtokentool.com/zh-TW/Token/createToken)

點選“連線錢包”，在錢包中確認連線，並在網路節點中選擇 **Main**（主網）。連線成功後，頁面右上角會顯示你的錢包地址。下圖使用測試網演示，實際發幣請選擇 Main。

<figure><img src="../../.gitbook/assets/tw-iMm1uAu3UcoApDpKoYMQ-image.png" alt=""><figcaption><p>連線錢包</p></figcaption></figure>

### 2. 選擇發幣模式，填寫代幣資訊並上傳 Logo

先在“代幣模式”中選擇發幣模式（本篇建立標準 SPL 代幣，選擇“標準代幣”），然後按下列說明填寫代幣資訊：

<figure><img src="../../.gitbook/assets/tw-5DNYOrQ4WeS0rOB3R564-image.png" alt=""><figcaption><p>填寫代幣資訊</p></figcaption></figure>

**代幣全稱**：代幣的名稱（如 GTokenTool），支援英文、中文或中英文混合，最多 32 個字元。

**代幣簡稱**：代幣的簡稱，也就是代幣符號（如 GTT），支援英文、中文或中英文混合，最多 10 個字元。

**代幣精度**：決定代幣最小可以分割到多小的單位。SPL 代幣的最大精度是 9；常見設定是 6（實用型代幣）和 9（高精度應用），0 精度通常用於 NFT。可參考下表設定：

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>精度引數參考</p></figcaption></figure>

**總供應量**：代幣的發行總量，上限與精度有關：精度為 9 時不能超過 100 億，精度為 8 時不能超過 1000 億，以此類推。

**簡介（選填）**：代幣的簡介。

**Logo**：代幣頭像，會在錢包等處顯示，圖片大小不超過 2M。

### 3. 新增聯絡方式（選填）

如需展示專案的社交連結，開啟“`新增聯絡方式`”開關，填寫需要的專案即可，不需要的可以留空。

<figure><img src="../../.gitbook/assets/tw-4Z9FIOLWCNlt9zIeUNFC-image.png" alt=""><figcaption><p>新增聯絡方式</p></figcaption></figure>

**官網**：專案官網連結。

**電報**：Telegram 連結。

**推特**：Twitter（X）連結。

**Discord**：Discord 連結。

### 4. 高階選項設定（選填）

**靚號合約**：如果想自定義代幣合約地址的樣式，可以使用靚號合約功能生成地址，再用它建立代幣。

<figure><img src="../../.gitbook/assets/tw-H79VcelDQTFvrxaJqp12-image.png" alt=""><figcaption><p>靚號合約生成</p></figcaption></figure>

**許可權設定**：在這裡決定建立時是否放棄代幣的更新、凍結、增發許可權，以及是否把代幣鑄造到其他地址。

* **放棄更新許可權**：放棄後將無法再修改代幣後設資料（名稱、簡稱、Logo 等）。
* **放棄凍結許可權**：放棄後將無法凍結持有者錢包中的代幣。
* **放棄增發許可權**：放棄後將無法再鑄造新的代幣，總供應量就此固定。放棄增發通常能讓投資者更放心。
* **鑄造到指定地址**：代幣會鑄造到你填寫的地址，而不是發幣錢包地址。

<figure><img src="../../.gitbook/assets/tw-wlQE5qylrfyWto2mUyqe-image.png" alt=""><figcaption><p>高階設定</p></figcaption></figure>

{% hint style="warning" %}
放棄許可權無法撤銷。如果之後打算在 Raydium 新增流動性，需要放棄凍結許可權和增發（鑄幣）許可權；更新許可權可以自行決定，放棄後就不能再修改後設資料。
{% endhint %}

### 5. 點選“Confirm”，建立代幣

核對所有資訊後，點選“`Confirm`”按鈕。錢包會彈出交易確認，在錢包中點選“`Confirm`”支付費用，即可完成建立。

<figure><img src="../../.gitbook/assets/tw-w7qYNPAZdfIdk8TaLHKk-image.png" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

### 6. 檢視代幣資訊

建立成功後，頁面會彈出提示框並顯示代幣地址，請複製儲存。你也可以在 Solana 區塊鏈瀏覽器 [https://solscan.io](https://solscan.io) 中搜尋該地址檢視代幣資訊。

<figure><img src="../../.gitbook/assets/tw-G3uifoslL3ygBwC5Ycza-Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>區塊鏈瀏覽器代幣資訊顯示</p></figcaption></figure>

## 結果與注意事項

* 頁面彈出代幣地址、並能在 Solscan 查到該代幣，即表示建立完成。之後可以按需建立流動性池，代幣就能交易了。
* 錢包裡暫時顯示“未知代幣”或沒有 Logo 是常見情況，通常是錢包資訊更新有延遲，詳見下方常見問題。
* 放棄更新、凍結、增發許可權後都無法恢復。如果還需要增發，請在建立時保留增發許可權。

## 常見問題

### Q: Solana 發幣需要合約開源嗎？

**A:** 不需要。Solana 上的代幣是透過官方已釋出的合約建立出來的賬戶，所有 SPL 代幣用的都是同一個合約。

### Q: 為什麼發幣之後錢包顯示未知代幣，或不顯示 Logo？

**A:** Phantom 錢包的資訊有時會延遲，需要一段時間才能顯示 Logo 和代幣名稱。可以先在 Solana 瀏覽器中搜尋代幣地址檢視。

### Q: 什麼情況下需要放棄許可權？

**A:** 需要在 Raydium 新增流動性的代幣，要放棄凍結和鑄幣（增發）許可權。後設資料修改許可權可以自行選擇是否放棄，放棄後將不能修改後設資料。

### Q: 上傳 Logo 需要收費嗎？

**A:** 不需要。平臺使用 IPFS 儲存，上傳免費。

### Q: 代幣 Logo 不見了怎麼辦？

**A:** 可能是代幣不符合錢包的展示要求。要讓使用者看到 Logo，代幣需要在 CoinGecko 或 Birdeye.so 上列出。Phantom 錢包出於效率和資源考慮，並非所有代幣都會顯示 Logo，新代幣、TVL 較低或市值較低的代幣尤其如此。

### Q: 代幣符號是什麼？

**A:** 代幣符號是代幣的簡短標識，通常由幾個大寫字母組成，例如 SOL 或 USDC，對應建立頁面中的“代幣簡稱”。

### Q: 代幣精度是什麼，怎麼填寫？

**A:** 精度定義了代幣可以分割到多小的單位。SPL 代幣的最大精度是 9，常見設定是 6（實用型代幣）和 9（高精度應用），0 精度通常用於 NFT。

### Q: 為什麼要放棄後設資料修改權？

**A:** 放棄後，代幣的基本屬性（名稱、符號、影象等）將無法再更改。這通常用於增強專案透明度，表明專案方不會再改動代幣資訊。

### Q: 什麼是放棄凍結權？

**A:** 放棄凍結權後，建立者無法再凍結或解凍任何持有者的代幣，使用者對代幣的信任度也會更高。

### Q: 什麼是放棄鑄幣權？

**A:** 放棄鑄幣權後，代幣發行完成就無法再增發，供應量被固定，可以防止通貨膨脹。

### Q: 如何保證我建立的代幣的安全？

**A:** GTokenTool 的代幣建立工具遵循 Solana 網路的標準安全實踐。保護好你的私鑰、不要分享給不可信的第三方，是保證代幣安全的關鍵。

### Q: 建立代幣需要多長時間？

**A:** 通常只需幾分鐘。提交全部資訊並支付費用後，代幣幾乎可以立即在 Solana 網路上生效。

### Q: 可以增發 Solana SPL 代幣嗎？

**A:** 可以，前提是建立時保留了增發許可權。如果已放棄該許可權，將無法再增發。

### Q: Gas 費不足怎麼辦？

**A:** 平臺服務費為 0.05 SOL。建立代幣和相關賬戶還需要支付賬戶租金、網路費等雜項，合計可能約 0.13 SOL，請確保錢包餘額充足。這不是固定總價，具體以頁面提交前顯示為準。

### Q: 代幣無法轉賬怎麼辦？

**A:** 接收方需要先建立關聯的 Token Account（可透過 `spl-token create-account` 建立）。

### Q: 不小心放棄了許可權怎麼辦？

**A:** 許可權放棄後無法恢復。例如誤銷燬增發許可權（mint authority）後就無法再增發代幣，所以請在操作前規劃好。

### Q: 想在 CoinMarketCap 等平臺展示圖示和資訊，需要做什麼？

**A:** 需要透過 Metaplex 上傳代幣後設資料。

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
