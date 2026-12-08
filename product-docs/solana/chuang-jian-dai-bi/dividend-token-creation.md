---
description: 基於 Token-2022 建立持幣變異代幣：按設定費率收取轉賬手續費，並按比例分配給持幣者。
icon: coins
---

# Solana 持幣變異代幣創建教學

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 持幣變異代幣創建教學" — id: klnEo5NT7UsA0kuCO2He, path: /solana/chuang-jian-dai-bi/dividend-token-creation

***

### description: 基於 Token-2022 建立持幣變異代幣：按設定費率收取轉賬手續費，並按比例分配給持幣者。

## Solana 持幣變異代幣創建教學

持幣變異代幣基於 Token-2022 標準：建立時設定轉賬手續費率，之後每次轉賬收取的手續費，會由系統按比例自動分配給持幣者，形成“交易即分紅”的模式。整個過程透過視覺化介面完成，不需要編寫智慧合約。

如果只需要收取手續費、由自己提取，請看 [Solana SPL Token 2022手續費代幣建立教程](token-2022-creation.md)。

### 影片教程

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

### 準備事項

1. 一臺電腦或手機。
2. Solana 錢包，如 Phantom（[幻影錢包Phantom安裝教程](https://docs.gtokentool.com/auxiliary-tutorial/phantom-wallet-installation)）。
3. 平臺服務費為 0.05 SOL。加上賬戶租金、網路費等雜項後，錢包實際要準備的會多於 0.05 SOL，具體以頁面提交前顯示為準。
4. 準備好翻牆軟體（VPN/加速器），保證連線 Solana 主網時網路穩定。

### 操作步驟

#### 1. 連線幻影錢包 Phantom

開啟發幣頁面：[https://sol.gtokentool.com/zh-TW/Token/createToken](https://sol.gtokentool.com/zh-TW/Token/createToken)

點選“連線錢包”，在錢包中確認連線，並在網路節點中選擇 **Main**（主網）。下圖使用測試網演示，實際建立請選擇 Main。

<figure><img src="../../.gitbook/assets/01-connect.png" alt=""><figcaption><p>連線錢包並選擇網路</p></figcaption></figure>

#### 2. 選擇代幣模式，填寫代幣資訊和手續費設定

先在“代幣模式”中選擇“持幣變異”，然後填寫代幣基礎資訊：

{% hint style="warning" %}
選擇“持幣變異”後，頁面會提示：該代幣僅支援 Raydium V3 交易所，其他 DApp 均不支援，請謹慎使用。
{% endhint %}

<figure><img src="../../.gitbook/assets/02-form.png" alt=""><figcaption><p>填寫代幣基礎資訊</p></figcaption></figure>

**代幣名稱**：代幣的名稱（如 GTOKEN），支援英文、中文或中英文混合，最多 32 個字元。

**代幣簡稱**：代幣的簡稱（如 G），支援英文、中文或中英文混合，最多 10 個字元。

**代幣精度**：代幣的小數位數，預設為 9。精度決定了總供應量的上限。

**總供應量**：代幣的發行總量。精度為 9 時不能超過 100 億，精度為 8 時不能超過 1000 億，以此類推。

**簡介（選填）**：代幣的簡介。

**Logo**：代幣頭像，會在錢包等處顯示，圖片大小不超過 2M。

接著填寫手續費相關設定：

<figure><img src="../../.gitbook/assets/tw-1PuN9k66KOpNz7hFdD3s-Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>轉賬費率設定</p></figcaption></figure>

**轉賬費率**：每次交易或轉賬收取的手續費比例，單位為百分比。

**最高費用**：單筆轉賬或交易收取手續費的上限。

**許可權錢包地址**：控制該代幣全部許可權的地址，預設為當前連線的錢包地址。

#### 3. 新增聯絡方式（選填）

如需展示專案的社交連結，開啟“`新增聯絡方式`”開關，填寫需要的專案即可。

<figure><img src="../../.gitbook/assets/03-contacts.png" alt=""><figcaption><p>新增聯絡方式</p></figcaption></figure>

**官網**：專案官網連結。

**電報**：Telegram 連結。

**推特**：Twitter（X）連結。

**Discord**：Discord 連結。

#### 4. 高階設定（選填）

{% hint style="warning" %}
如果不瞭解以下高階功能，請不要填寫或修改，保持預設即可。
{% endhint %}

<figure><img src="../../.gitbook/assets/05-advanced.png" alt=""><figcaption><p>高階設定</p></figcaption></figure>

**許可權委託**：把代幣許可權委託給另一個地址，該地址將可以燃燒或轉移任意數量的代幣。

**計息利率%（0.00 - 100）**：為代幣設定利率，模仿債券等現實世界資產，持有期間可獲得利息。需要先設定交易費率。

**不可轉賬（靈魂繫結代幣）**：預設關閉。開啟後代幣不能轉讓給其他地址，通常用於成就證明等型別的專案。

#### 5. 高階選項：靚號合約和許可權設定（選填）

**靚號合約**：如果想自定義代幣合約地址的樣式，可以使用靚號合約功能生成地址，再用它建立代幣。

<figure><img src="../../.gitbook/assets/04-vanity.png" alt=""><figcaption><p>靚號合約生成</p></figcaption></figure>

**許可權設定**：決定建立時是否放棄以下許可權：

* **放棄更新許可權**：放棄後將無法再修改代幣後設資料（名稱、簡稱、Logo 等）。
* **放棄凍結許可權**：放棄後將無法凍結持有者錢包中的代幣。
* **放棄增發許可權**：放棄後將無法再鑄造新的代幣，總供應量就此固定。放棄增發通常能讓投資者更放心。

<figure><img src="../../.gitbook/assets/tw-Abm4aBAehIk3z40t747Q-Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>許可權設定</p></figcaption></figure>

#### 6. 點選“Confirm”，建立代幣

核對所有資訊後，點選“`Confirm`”按鈕。錢包會彈出交易確認，在錢包中點選“`Confirm`”支付費用，即可完成建立。

<figure><img src="../../.gitbook/assets/tw-IUXYIt5FwHuGwHhRYXJg-Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

#### 7. 檢視代幣

建立成功後，頁面會先彈出“提現錢包地址”視窗，再顯示代幣地址。

<figure><img src="../../.gitbook/assets/tw-VGDzwxsc0UN4A2RCyzEz-Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>提現錢包私鑰顯示</p></figcaption></figure>

{% hint style="danger" %}
“提現錢包地址”視窗中顯示的是提現錢包的私鑰，並且只出現一次。請點選複製並妥善儲存，不要發給任何人，儲存好後再點選“確定”關閉視窗。
{% endhint %}

<figure><img src="../../.gitbook/assets/tw-CaR9e0yHmJXVt427cDFS-Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>代幣合約地址顯示</p></figcaption></figure>

之後可以進入“`管理代幣`”，在分紅代幣列表中找到剛建立的代幣，進行後續管理；也可以在頁面上方的搜尋框中輸入代幣地址直接查詢。

<figure><img src="../../.gitbook/assets/tw-BWEXN5iVK0KnieoRvfQ5-Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>代幣列表</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/tw-C0lwd9ah9Ge2my5BdNQa-Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>代幣查詢結果</p></figcaption></figure>

你也可以在 Solana 區塊鏈瀏覽器 [https://solscan.io](https://solscan.io) 中搜尋代幣地址檢視資訊。

<figure><img src="../../.gitbook/assets/tw-Vi3bfbTaAHZuNguH5mE3-Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>區塊鏈瀏覽器代幣資訊顯示</p></figcaption></figure>

### 結果與注意事項

* 彈窗顯示代幣地址、並能在“管理代幣”的分紅代幣列表或 Solscan 中找到該代幣，即表示建立完成。
* 提現錢包的私鑰只出現一次，請在關閉彈窗前儲存好。
* 持幣變異代幣僅支援 Raydium V3 交易所，其他 DApp 均不支援。
* 放棄更新、凍結、增發許可權後都無法恢復，請在建立前想清楚。
* 如有不明白的地方，請加入官方電報群：[https://t.me/gtokentool](https://t.me/gtokentool)

### 常見問題

#### Q: Solana 上發幣需要合約開源嗎？

**A:** 不需要。Solana 上的代幣是透過官方已釋出的合約建立出來的賬戶，所有 SPL 代幣用的都是同一個合約。

#### Q: 為什麼發幣之後錢包顯示未知代幣，或不顯示 Logo？

**A:** Phantom 錢包的資訊有時會延遲，需要一段時間才能顯示 Logo 和代幣名稱。可以先在 Solana 瀏覽器中搜尋代幣地址檢視。

#### Q: 上傳 Logo 需要收費嗎？

**A:** 不需要。平臺使用 IPFS 儲存，上傳免費。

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
