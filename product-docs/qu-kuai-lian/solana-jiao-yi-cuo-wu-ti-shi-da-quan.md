---
description: 本文記錄一些Sol鏈的常見錯誤及原因
---

# Solana交易錯誤提示大全

**1.交易代幣時錯誤提示"Program Error. "instruction #3 Failed- Account is frozen"是什麼意思?**

答: 代幣賬戶被凍結，未放棄許可權的代幣的管理者Owner，可以凍結代幣下的賬戶，被凍結的賬戶無法進行交易、轉賬等操作。

**2.錯誤提示: "Program Error: "Instruction #5 Failed - null"" 或 "Program Error: "Instruction #5 Failed - InvalidInput""**

答: 交易項的#5出現錯誤，一般是交易引數錯誤導致。 這裡的#幾代表哪條交易資訊出錯。

**3.錯誤提示: "Program Error: "Instruction #3 Failed - insufficient funds""**

答: 交易所需資金不足提示。
