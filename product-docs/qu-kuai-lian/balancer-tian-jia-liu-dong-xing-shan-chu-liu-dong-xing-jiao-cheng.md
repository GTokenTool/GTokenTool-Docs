# Balancer新增流動性/刪除流動性教程

在 Balancer 上新增流動性（成為流動性提供者，LP）的步驟如下：

***

## **一、新增流動性池**

#### **1. 準備工作**

* **錢包連線**：確保你已安裝 Web3 錢包（如 [MetaMask](../fu-zhu-xin-xi/metamask-installation.md)、WalletConnect），並連線到 Balancer 支援的區塊鏈網路（如 [Ethereum、Arbitrum](../evm/start/duo-lian-zhi-chi.md)、[Polygon](polygon-shi-shen-me-polygon-qu-zhong-xin-hua-shen-me-yi-si.md) 等）。
* **資金準備**：準備好要存入[流動性池](../qu-zhong-xin-hua-jiao-yi/create-liquidity.md)的代幣。Balancer 支援 **加權池**（不同代幣權重不同）和 **穩定池**（如穩定幣池），需按池要求的比例存入代幣。

***

#### **2. 選擇流動性池**

1. 訪問 [Balancer 官網](https://balancer.fi/)。
2. 點選 **"Trade"** → **"Pools"**，瀏覽可用的流動性池。
3. 選擇目標池（如 80/20 ETH/DAX 池），檢視其：
   * **代幣組成及權重**（如 50% USDC + 50% USDT）。
   * **手續費比例**（通常 0.01%\~1%）。
   * **當前 APR**（年化收益率）。

***

#### **3. 新增流動性**

1. 進入目標池頁面，點選 **"Add Liquidity"**。
2. **輸入存入金額**：
   * 系統會自動計算其他代幣的所需數量（按池權重比例）。
   * 也可選擇 **單邊存入**（僅存一種代幣），但會自動兌換部分代幣以匹配池比例（可能產生滑點）。
3. **確認交易**：
   * 錢包會提示你授權代幣轉賬和合約互動，需支付 Gas 費。
   * 成功後會收到 **Balancer LP 代幣**（BPT），代表你的流動性份額。

***

#### **4. 注意事項**

* **無常損失（Impermanent Loss）**：當池內代幣價格波動時，LP 可能面臨損失（相比單純持有代幣）。
* **手續費收益**：交易手續費按 LP 份額分配，需權衡收益與風險。
* **鎖定期**：部分池（如 Boosted Pools）可能有鎖定期，需提前確認。

***

#### **5. 管理流動性**

* **檢視頭寸**：在 Balancer 的 "Portfolio" 頁面或 DeBank 等工具中跟蹤 LP 頭寸。
* **退出流動性**：隨時通過 **"Remove Liquidity"** 贖回代幣（按當前比例返還）。

***

#### **常見問題**

* **Gas 費最佳化**：在以太坊主網費用較高時，可考慮使用 Layer2（如 Arbitrum）或側鏈（Polygon）。
* **池安全性**：謹慎選擇未經審計的第三方池，避免智慧合約風險。

## **二、移除流動性**

在 Balancer 上刪除流動性（即[移除流動性](../solana/auxiliary-tutorial/raydium-v3-add-liquidity-remove-liquidity.md)並贖回代幣）的步驟如下：

***

#### **1. 準備工作**

* **連線錢包**：確保你的 Web3 錢包（如 MetaMask）已連線到 Balancer 所在的區塊鏈網路（如 Ethereum、Arbitrum 等）。
* **確認 LP 頭寸**：在 Balancer 的 [Portfolio 頁面](https://balancer.fi/portfolio/) 檢視你持有的流動性池份額（BPT 代幣）。

***

1. **進入池頁面**：
   * 在 Balancer 官網點選 **"Trade" → "Pools"**，找到你提供流動性的池。
   * 或直接在 "Portfolio" 頁面選擇目標池。
2. **點選 "Remove Liquidity"**：
   * 選擇移除比例（如 25%、50%、100%），或手動輸入數量。
   * 系統會顯示你將收到的各代幣數量（按當前池比例計算）。
3. **選擇贖回模式**：
   * **比例贖回**：按池的當前權重返還所有代幣（預設選項）。
   * **單代幣贖回**：將流動性全部兌換為單一幣種（需啟用“高階模式”，可能產生更高滑點）。
4. **確認交易**：
   * 錢包會提示你授權 BPT 代幣銷燬並接收贖回的代幣。
   * 支付 Gas 費後，交易完成，代幣將返回你的錢包。

***

#### **3. 注意事項**

* **價格影響**：大額移除可能因滑點導致實際到賬代幣減少，可調整滑點容忍度（預設 0.1%）。
* **無常損失**：若代幣價格波動較大，贖回時的代幣數量可能與存入時不同。
* **Gas 費**：在以太坊主網高峰期費用較高，可考慮 Layer2 網路（如 Arbitrum）降低成本。

***

#### **4. 常見問題**

* **找不到 LP 頭寸？**\
  檢查錢包是否連線正確，或嘗試在 [Zapper.fi](https://zapper.xyz/) 等聚合平臺檢視持倉。
* **贖回後代幣未到賬？**\
  在區塊鏈瀏覽器（如 Etherscan）查詢交易狀態，確認是否成功。
* **緊急退出池**：\
  某些池（如暫停交易的池）可能需要通過 Balancer 的 [緊急贖回介面](https://balancer.fi/emergency/) 處理。

如有不明白或者不清楚的地方，請加入官方電報群：[**https://t.me/gtokentool**](https://t.me/gtokentool)
