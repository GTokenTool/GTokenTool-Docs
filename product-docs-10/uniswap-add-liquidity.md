---
description: Uniswap V2 havuzuna likidite ekleyin.
icon: droplet
---

# Uniswap'ta likidite ekleme

Uniswap, Ethereum'daki en yaygın kullanılan merkeziyetsiz borsadır. Aşağıda standart V2 likidite ekleme adımları yer alır. Bu sayfadaki ekran görüntüleri Uniswap'ın Türkçe (tr-TR) arayüzündendir; çekilirken cüzdan bağlanmamış, işlem imzalanmamış veya gönderilmemiştir.

## Uniswap'ta likidite ekleme adımları

### **1. Uniswap pozisyon oluşturma sayfasını açın ve sağ üstteki Başlayın düğmesine tıklayın**

Uniswap likidite ekleme sayfasını açın: [Uniswap](https://app.uniswap.org/positions/create/v2)

![connect](.gitbook/assets/uniswap-connect-tr.png)

Sağ üst düğme **Başlayın** şeklindedir.

![wallet](.gitbook/assets/uniswap-wallet-picker-tr.png)

Panel başlığı cüzdan bağlama metnidir.

### **2. v2 pozisyonu seçin (eski sürüm, daha basit)**

![v2](.gitbook/assets/uniswap-v2-create-tr.png)

Ekranda havuz oluşturma ve **v2 pozisyonu** görünür.

### **3. İşlem çifti adreslerini girin**

![pair](.gitbook/assets/uniswap-pair-tr.png)

Çift seçimi (ETH seçili; ikinci token hâlâ token seçimi gösterir).

### **4. Yatırmak istediğiniz tutarları girin**

![amounts](.gitbook/assets/uniswap-amounts-tr.png)

Yatırma tutarı örneği (100 USDC / 0,067146936487803076 ETH).

### **5. Tutarları girdikten sonra birincil düğme Cüzdan bağla olur**

Cüzdan bağlı değilken Review/Create görünmez. Cüzdanı bağladıktan sonra pozisyonu gözden geçirip cüzdanda onaylayın.

![review](.gitbook/assets/uniswap-review-tr.png)

Tutarları girdikten sonra birincil düğme **Cüzdan bağla**dır (cüzdan olmadan Review/Create ekranı yoktur).

## SSS

### **Q: What happens to my assets after I add liquidity?**

**A:** You receive LP tokens and earn a share of the trading fees on that pair (typically 0.3%). Fees accrue in the pool and are included when you withdraw.

### **Q: Why is the add-liquidity button greyed out?**

**A:** Common causes:

* The wallet is not connected (for example, MetaMask).
* The token balance is too low.
* The contract has not been approved to spend the tokens.
* The amount is 0 or invalid.

### **Q: Why did I receive fewer tokens than I deposited when I withdrew?**

**A:** Impermanent loss or price movement can change the ratio. If one token has risen sharply, you typically withdraw more of the token that lagged and less of the token that outperformed.

### **Q: Can I exit at any time after adding liquidity?**

**A:** Yes, but you will pay gas. You withdraw both tokens at the current pool ratio (including any accrued fees).

### **Q: Why does one token in the pair show “-”?**

**A:** It may be a new token or a pool with little liquidity. Be careful — pools like this can be very risky.

## GTokenTool'a bağlanın

* **Telegram**: [https://t.me/gtokentool](https://t.me/gtokentool)
* **Twitter (X)**: [https://x.com/gtokentool](https://x.com/gtokentool)
* **Docs**: [https://docs.gtokentool.com/tr](https://docs.gtokentool.com/tr)
* **GitHub**: [https://github.com/Gtokentool/docs/blob/master/SUMMARY.md](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [https://www.youtube.com/@GTokenTool](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu herhangi bir zamanda, tamamen kendi takdirine göre ve herhangi bir nedenle, önceden bildirimde bulunmaksızın değiştirebilir, düzenleyebilir veya geri çekebilir.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki herhangi bir sanal varlığı, ürünü veya promosyonu önermez veya garanti etmez. Sanal varlık fiyatları oldukça dalgalıdır; işlem yapmak önemli risk içerir. **Dikkatli yatırım yapın.**
