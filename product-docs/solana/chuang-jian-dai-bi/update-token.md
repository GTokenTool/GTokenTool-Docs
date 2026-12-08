---
description: 在保留更新許可權的前提下，修改代幣的名稱、簡稱、Logo、簡介和社交連結。
icon: arrows-rotate
---

# Solana 更改代幣資訊教學

\<cursor\_untrusted\_data\_1337 source="CallDynamicTool">

Page "Solana 更改代幣資訊教學" — id: HncNlT6h2xa7GJiORhby, path: /solana/chuang-jian-dai-bi/update-token

***

### description: 在保留更新許可權的前提下，修改代幣的名稱、簡稱、Logo、簡介和社交連結。

## Solana 更改代幣資訊教學

本教程說明如何修改已發行代幣的鏈上展示資訊（後設資料），包括代幣名稱、簡稱、Logo、簡介、官網和社交媒體連結。常見用途是專案品牌升級、更換 Logo，或修正建立時填錯的資訊。

能否修改取決於更新許可權（Update Authority）：只有建立代幣時沒有放棄更新許可權，並且當前連線的錢包持有該許可權，才能修改。許可權一旦放棄，資訊就不能再改。

### 影片教程

{% embed url="https://youtu.be/6J1c61mLBfI" %}

### 準備事項

1. 持有該代幣更新許可權的 Solana 錢包。
2. 錢包內準備足夠支付手續費的 SOL：更新代幣資訊需要 0.05 SOL。
3. 要修改的代幣地址，以及新的名稱、簡稱、Logo 等資料。

### 操作步驟

#### 1. 進入代幣更新頁面並連線錢包

開啟代幣更新頁面：[https://sol.gtokentool.com/zh-TW/Token/management/actions/update](https://sol.gtokentool.com/zh-TW/Token/management/actions/update)

連線錢包，並在網路節點中選擇 **Main**（主網）。

<figure><img src="../../.gitbook/assets/tw-OzBDggOwJ5uGdrlGJdB1-image.png" alt=""><figcaption><p>連線錢包並選擇主網</p></figcaption></figure>

#### 2. 輸入代幣，確認是否有更新許可權

輸入代幣地址，頁面會載入並顯示該代幣當前的資訊。

<figure><img src="../../.gitbook/assets/zh-TW-update-02-form.png" alt=""><figcaption><p>輸入代幣載入代幣資訊</p></figcaption></figure>

如果當前錢包沒有更新許可權，頁面下方會顯示無法修改。這時請換成持有更新許可權的錢包；如果更新許可權已經放棄，則該代幣的資訊無法再修改。

<figure><img src="../../.gitbook/assets/tw-jR4QID17h6KnYJybQEzu-image.png" alt=""><figcaption><p>沒有許可權的效果</p></figcaption></figure>

#### 3. 填寫新的代幣資料

確認擁有更新許可權後，按需要填寫更新後的資訊：

**代幣名稱**：代幣的名稱（如 GTEST），支援英文、中文或中英文混合，最多 32 個字元。

**代幣簡稱**：代幣的簡稱（如 GTT），支援英文、中文或中英文混合，最多 10 個字元。

**Logo**：代幣頭像，會在錢包等處顯示，圖片大小不超過 2M。

以下為選填資訊：

**簡介（選填）**：代幣的簡介。

**官網**：專案官網連結。

**電報**：Telegram 連結。

**推特**：Twitter（X）連結。

**Discord**：Discord 連結。

#### 4. 點選“確定”，提交修改

核對資訊後點選“確定”，錢包彈出交易確認時，點選“`Confirm`”。

<figure><img src="../../.gitbook/assets/tw-Ey71hpHnElCEwPlNChvX-image.png" alt=""><figcaption><p>錢包確認</p></figcaption></figure>

{% hint style="warning" %}
一般來說，扣費成功就說明資訊已修改成功。如果錢包已扣費，但頁面提示修改失敗，請不要重複點選，先去 Solana 瀏覽器搜尋合約地址，確認資訊是否已經修改。
{% endhint %}

#### 5. 檢視是否修改成功

可以在錢包中檢視代幣資訊，也可以在 [Solana 瀏覽器](https://solscan.io/) 中搜尋代幣地址檢視。

<figure><img src="../../.gitbook/assets/tw-0AXdgZgPDJTq9wkEH2Xg-image.png" alt=""><figcaption><p>鏈上資訊對比</p></figcaption></figure>

### 結果與注意事項

* Solana 瀏覽器中顯示的是新資訊，即表示修改成功。鏈上資料會立即更新，錢包內的顯示需要等錢包重新採集資料。
* 只要不放棄更新許可權，理論上可以無限次修改資訊。但為了專案的長期執行，建議謹慎操作。

### 常見問題

#### Q: 可以透過 GTokenTool 更新哪些代幣資訊？

**A:** 支援修改代幣全稱、代幣簡稱、Logo、簡介及相關連結等後設資料。

#### Q: 更新代幣資訊需要多少手續費？

**A:** 更新代幣資訊需要 0.05 SOL。

#### Q: 更新代幣資訊會立即生效嗎？

**A:** 會。鏈上資料即時更新，錢包內的資料需要等待錢包重新採集後才會變化。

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
