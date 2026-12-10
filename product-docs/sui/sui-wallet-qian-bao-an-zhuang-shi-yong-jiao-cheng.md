---
description: Sui Wallet（現名 Slush）錢包安裝與使用：外掛與手機端。
---

# Sui Wallet錢包安裝使用教程

Sui Wallet 是 Sui 官方錢包，現已更名為 **Slush**，支援瀏覽器外掛與手機 App。它可以管理 SUI 與各類 Sui 代幣、連線 DApp，並支援在主網、測試網與開發網之間切換。

本文以官方外掛與手機端為例演示安裝流程。如果需要使用其他外掛錢包，請注意 Suiet 已於 2026 年 11 月停止服務，不再推薦。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 使用 Chrome 或基於 Chromium 的瀏覽器，或在安卓裝置上使用 Google Play。
2. 能正常訪問 Chrome 應用商店或 Google Play 的網路環境。
3. 準備好離線方式備份助記詞；密碼用於解鎖錢包，助記詞用於恢復錢包，兩者都要妥善儲存。

## 操作步驟

### 1. 安裝官方錢包外掛

開啟 Chrome 應用商店，搜尋 `Sui Wallet` 或 `Slush`，選擇官方版本並點選「新增至 Chrome」：

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

安裝完成後，在瀏覽器右上角的擴充套件欄開啟錢包：

<figure><img src="../.gitbook/assets/sui-wallet-welcome.png" alt="Slush 錢包歡迎頁"><figcaption><p>Slush（原 Sui Wallet）歡迎頁</p></figcaption></figure>

### 2. 建立或匯入賬戶

點選 `Get started` 後，可以選擇用手機號/郵箱登入，或點選 `Skip` 跳過，進入賬戶建立方式選擇：

* **Social login**：使用 Google、Apple、Facebook 或 Twitch 登入
* **Passphrase**：建立或匯入 12 詞恢復短語（推薦，錢包由自己掌控）
* **Private key**：用私鑰匯入已有賬戶
* **Ledger**：連線硬體錢包

<figure><img src="../.gitbook/assets/sui-wallet-create-account.png" alt="選擇賬戶建立方式"><figcaption><p>選擇賬戶建立方式：社交登入 / 12 詞短語 / 私鑰 / Ledger</p></figcaption></figure>

### 3. 備份助記詞並設定密碼

選擇 `Passphrase → Create`，錢包會生成 12 個單詞的恢復短語。請按順序抄寫到離線位置，不要截圖、不要發到聊天工具；確認儲存後勾選 `I saved my passphrase`，點選 `Next`。

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="儲存 12 詞恢復短語"><figcaption><p>儲存 12 詞恢復短語（示意圖，詞已遮擋）</p></figcaption></figure>

隨後設定錢包密碼：密碼用於解鎖錢包與確認交易，不能代替助記詞恢復錢包。

### 4. 錢包主介面

建立完成後進入錢包主頁，左側為 `Home / Earn / Activity / Apps / Profile`，左下角顯示當前地址，點選複製圖示即可複製完整地址。

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Slush 錢包主頁"><figcaption><p>錢包主介面（示意圖為 Devnet 環境）</p></figcaption></figure>

### 5. 切換網路（開發者）

點選左下角 `Profile` → `Network`，可以在 `Mainnet / Testnet / Devnet` 之間切換：

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="切換網路"><figcaption><p>Profile → Network 切換主網 / 測試網 / 開發網</p></figcaption></figure>

* 真實發幣與交易請使用 `Mainnet`。
* 測試網/開發網的測試 SUI 可通過 Sui 官方水龍頭獲取：[https://faucet.sui.io/](https://faucet.sui.io/)。

### 6. 使用手機端

官方錢包已全面更名為 **Slush**（原名 Sui Wallet）：

* 安卓使用者在 Google Play 搜尋「Slush」下載；iOS 使用者在 App Store 搜尋「Slush」下載。
* 舊版 Sui Wallet 將於 **2026 年 2 月 17 日** 停止支援，請使用新版 Slush。
* 手機端的賬戶建立流程與外掛一致：選擇「Passphrase」建立或匯入 12 詞賬戶（也可用社交登入/私鑰匯入），儲存助記詞並設定密碼。
* 開發者在「Profile → Network」切換主網 / 測試網 / 開發網；測試 SUI 通過 Sui 官方水龍頭獲取：[https://faucet.sui.io/](https://faucet.sui.io/)。

<figure><img src="../.gitbook/assets/sui-wallet-mobile-welcome.png" alt="Slush 移動端歡迎頁"><figcaption><p>Slush 移動端：歡迎頁</p></figcaption></figure>

<figure><img src="../.gitbook/assets/sui-wallet-mobile-create.png" alt="Slush 移動端建立賬戶"><figcaption><p>Slush 移動端：選擇賬戶建立方式</p></figcaption></figure>

## 結果與注意事項

* 密碼與助記詞都要安全儲存：密碼用於解鎖，助記詞用於恢復，丟失後無法找回。
* 外掛安裝完成後，回到 GTokenTool 頁面點選「連線錢包」，選擇 Sui Wallet（Slush）即可連線。
* 測試網的 SUI 沒有真實價值，主網發幣與交易需要真實 SUI。
* 官方錢包已更名 Slush，安裝時搜尋 `Sui Wallet` 或 `Slush` 均可。
* 建議在可信裝置上操作，不要在無痕視窗或公共電腦上建立錢包。

## 常見問題

### Q: Sui Wallet 和 Slush 是什麼關係？

**A:** 同一個官方錢包，Slush 是新品牌名；外掛與手機端均為同一團隊維護。

### Q: Suiet 錢包還能用嗎？

**A:** 不能。Suiet 已於 2026 年 11 月 14 日停止服務，Chrome 擴充套件已下線；請改用 Sui Wallet（Slush）或其他支援 Sui 的錢包。

### Q: 水龍頭領的 SUI 能用嗎？

**A:** 只能在 Testnet / Devnet 使用，沒有真實價值；主網發幣需要真實 SUI。

## 連線 GTokenTool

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
