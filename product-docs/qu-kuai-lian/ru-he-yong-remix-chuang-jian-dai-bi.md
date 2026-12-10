# 如何用remix建立代幣

## 步驟 1: 開啟 Remix IDE <a href="#id-3bac" id="id-3bac"></a>

1. 開啟你的瀏覽器，訪問 Remix IDE。

## 步驟2: 建立一個新的 Solidity 檔案 <a href="#id-39c1" id="id-39c1"></a>

1. 在 Remix 左側檔案瀏覽器中，點&#x51FB;**“檔案資源管理器”**。
2. 點&#x51FB;**“contracts”**&#x6587;件夾。
3. 點&#x51FB;**“Create New File”**&#x6309;鈕，命名檔案為`MyToken.sol`。

## 步驟3:編寫代幣方案程式碼 <a href="#id-991c" id="id-991c"></a>

在`MyToken.sol`檔案中，編寫以下 Solidity 程式碼，這是一個基於 ERC-20 標準的簡單代幣合約：

```
// SPDX-License-Identifier: MIT
 pragma solidity ^ 0.8 .0 ;

匯入 “@openzeppelin/contracts/token/ERC20/ERC20.sol” ;
匯入 “@openzeppelin/contracts/access/Ownable.sol” ;

合約MyToken是ERC20，Ownable {
    建構函式（uint256 initialSupply）ERC20（“MyToken”，“MTK”）{ 
        _mint（msg.sender ， initialSupply）; 
    } 
}
```

## 步驟4：編譯程式 <a href="#id-5a52" id="id-5a52"></a>

1. 在 Remix 左側面板中，點&#x51FB;**“Solidity Compiler”**&#x56FE;標。
2. 選擇適當的 Solidity 版本（與合約中的`pragma`語句匹配）。
3. 點&#x51FB;**“Compile MyToken.sol”**&#x6309;鈕。如果合約編譯成功，你就會看到綠色的複選標記。

## 步驟5：部署合約 <a href="#id-7abd" id="id-7abd"></a>

1. 在 Remix 左側面板中，點&#x51FB;**“部署並執行交易”**&#x56FE;標。
2. 確&#x4FDD;**“Environment”**&#x8BBE;置&#x4E3A;**“Injected Web3”**&#x6216;&#x8005;**“JavaScript VM”**。
3. &#x5728;**“契約”**&#x4E0B;拉選單中，選擇`MyToken`。
4. &#x5728;**“Deploy”**&#x90E8;分，輸入初始供應量（例如：`1000000`），這是初始鑄造的代幣數量。
5. 點&#x51FB;**“部署”**&#x6309;鈕。

> 自此，你的代幣就部署完成了，不過需要部署合約還需要自己編寫程式碼，這裡推薦GTokenTool一鍵部署平臺：[https://www.gtokentool.com/](https://www.gtokentool.com/)

交流群：[https://t.me/gtokentool](https://t.me/gtokentool)
