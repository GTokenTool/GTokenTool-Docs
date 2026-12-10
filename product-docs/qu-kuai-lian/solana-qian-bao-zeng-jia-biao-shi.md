---
description: >-
  在Solana錢包中增加標識（如自定義圖示、標籤或名稱）可以幫助您更方便地識別和管理錢包地址或代幣。以下是如何在不同型別的Solana錢包中實現這一功能的說明：
---

# Solana錢包增加標識

## Phantom Wallet

自定義代幣圖示或標籤：

1.開啟 Phantom 錢包擴充套件或移動應用。

2.點選介面上的代幣，然後選擇右上角的設定圖示。

3.如果支援，您可以新增自定義名稱或檢視詳細資訊。

4.如果代幣的圖示未顯示，可以通過手動新增代幣地址的方式重新載入其後設資料。

新增備註： Phantom 當前不支援對錢包地址或交易新增備註功能，但您可以使用外部工具（例如 Excel）來記錄備註。

## Solflare Wallet

新增地址備註：

1.登入 Solflare 錢包。&#x20;

2.導航到“地址簿”或類似的聯絡人功能。&#x20;

3.對儲存的地址新增備註或標籤。

代幣標識：

1.如果代幣圖示未正確載入，確保錢包已連線到有效的 RPC 節點。

2.手動輸入代幣合約地址並重新整理代幣列表。

## 自託管錢包（例如 CLI 或指令碼方式）

自定義標識：

1.如果您使用的是命令列錢包（如 Solana CLI），可以將地址和備註儲存在本地檔案（如 JSON 檔案）中。

2.例如：

{ "wallet1": { "address": "your\_wallet\_address", "note": "Main wallet" }, "wallet2": { "address": "another\_wallet\_address", "note": "For staking" } }

## 自定義開發（例如 DApp 整合）

如果您正在開發與 Solana 區塊鏈互動的應用程式，可以為錢包地址和代幣實現自定義標識功能。

在前端介面上：

1.使用標識（如圖示和描述）關聯錢包地址。

2.將這些標識儲存在去中心化儲存（如 IPFS）或中心化儲存中（如 Firebase）。

## 提示

Token Metadata：確保代幣的後設資料已經正確釋出到 Solana 的代幣後設資料服務（例如 Metaplex Metadata Standard）。

確保安全：在標識中不要暴露敏感資訊，例如私鑰或助記詞。

如有不明白或者不清楚的地方，請加入官方電報群：[https://t.me/gtokentool](https://t.me/gtokentool)
