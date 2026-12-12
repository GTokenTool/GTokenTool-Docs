---
description: "Raydium girişinden aynı piyasa değeri yönetimi aracına ulaşılır; varsayılan DEX Raydium AMM’dir."
---

# Raydium piyasa değeri botu rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/jupMarket?dex=0)** <!-- tool-cta -->

Raydium girişi, aynı "Piyasa değeri yönetimi" aracını açar; yalnızca sol menü Raydium olur, sağ sütunda "Bu modül · Raydium özel alanı" görünür ve varsayılan DEX Raydium AMM’dir. Sayfa başlığı yine "Piyasa değeri yönetimi"dir; dört mod, cüzdan listesi ve çalışma günlüğü Jup girişiyle aynıdır. Token çiftleri, modlar ve ücretler hakkında tam açıklama için [Piyasa değeri yönetim botu rehberi](jup-volume-bot.md) sayfasına bakın.



## Video gösterim

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Hedef token adresi ve işlemleri yürütecek cüzdan.
3. İçe aktarılan cüzdanların, platform hizmet ücreti, ağ ücreti ve gas öncelik ücretini ödemek için kendi SOL bakiyesine sahip olması gerekir; alım yaparken ayrıca yeterli temel token bulunmalıdır.
4. Ücretler Jup girişiyle aynıdır: her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma (slippage) maliyeti ödenir.
5. Çalışma sırasında sayfayı açık tutmanız gerekir.

## Adımlar

### 1. Raydium girişinden piyasa değeri yönetimine girin

Raydium girişini açın: [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Sol menünün Raydium olduğunu, sağ sütunda "Bu modül · Raydium özel alanı" yazdığını ve "DEX seçimi"nin varsayılan olarak Raydium AMM olduğunu doğrulayın. Sağ üst köşedeki **Connect** düğmesine tıklayın; ağın **Solana Mainnet**, dilin Türkçe olduğunu doğrulayın. Bu sayfadaki ekran görüntüleri cüzdan bağlı değilken alınmış boş durumu gösterir.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Raydium girişinden piyasa değeri yönetimine giriş, varsayılan DEX Raydium AMM"><figcaption><p>Raydium girişinde sayfa başlığı yine piyasa değeri yönetimidir, varsayılan DEX Raydium AMM’dir</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Token çifti, DEX seçimi varsayılan olarak Raydium AMM"><figcaption><p>Jup girişiyle aynı token çifti alanı; yalnızca varsayılan DEX Raydium AMM’dir</p></figcaption></figure>

Sayfada RaydiumV2, RaydiumV3 veya ayrı bir "Havuz türü" kontrolü yok. Raydium ailesinde havuz değiştirmek istiyorsanız "DEX seçimi"nden Raydium AMM, Raydium CPMM veya Raydium CLMM’i seçin. 11 maddelik tam liste ve sayfa içi açıklamadaki "Raydium Auto" ile açılır menünün uyuşmaması konusu için [Piyasa değeri yönetim botu rehberi](jup-volume-bot.md) sayfasına bakın.

### 2. Token çiftini seçin, cüzdanı içe aktarın ve modu ayarlayın

Ana rehberle aynıdır: "Token çifti" bölümünde hedef tokeni ve temel tokeni seçin, "Cüzdan listesi"nde "Cüzdan içe aktar"a tıklayın, ardından fiyat yükseltme, fiyat düşürme, işlem hacmi artırma veya sandwich korumalı hacim artırma modlarından birini seçin. "Kullanmadan önce okuyun" uyarısı burada da geçerlidir: kayma değeri çok yüksek olmamalı, alımlar çok hızlı yapılmamalı; birden fazla taban havuz varsa ilgili DEX’i seçin.

### 3. "Başlat"a tıklayın ve sayfayı açık tutun

"Çalışma günlüğü" bölümündeki düğmeler de "Başlat", "Durdur", "Günlüğü temizle" ve "Likidite havuzunu sorgula" şeklindedir; sağ tarafta "Ücret: 0.001 SOL" görünür. "Başlat"a tıkladıktan sonra sayfayı açık tutun, bitirmek istediğinizde "Durdur"a tıklayın. Bu sayfada işlem sonucu ekran görüntüsü yok; "Likidite havuzunu sorgula" veya "Tümünü sat" da tıklanmadı.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Çalışma günlüğü: başlat, durdur, ücret 0.001 SOL"><figcaption><p>Raydium girişindeki çalışma günlüğü Jup girişiyle aynıdır, ücret 0.001 SOL’dir</p></figcaption></figure>

## Sonuç ve önemli notlar

* Bu, aynı "Piyasa değeri yönetimi" aracının Raydium girişidir; ayrı bir ürün değildir. Varsayılan DEX Raydium AMM’dir, PumpFun AMM değil.
* Sayfada RaydiumV2, RaydiumV3 veya ayrı bir "Havuz türü" kontrolü yok.
* Her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
* Çalışma sırasında sayfayı açık tutmanız gerekir. Her işlem gerçek bir zincir üstü işlemdir.

## Sıkça sorulan sorular

### S: Eski marketManagement adresi artık nereye yönleniyor?

**C:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` adresi Jup girişine, yani `https://sol.gtokentool.com/zh-CN/market/jupMarket` adresine yönlendirilir. Raydium girişinden girip varsayılan olarak Raydium AMM seçili olsun istiyorsanız `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0` adresini kullanın.

### S: Hâlâ Raydium V2 veya V3 seçilebiliyor mu?

**C:** Mevcut sayfada RaydiumV2, RaydiumV3 veya ayrı bir "Havuz türü" kontrolü yok. "DEX seçimi"nden doğrudan Raydium AMM, Raydium CPMM veya Raydium CLMM seçin.

### S: Ücretler ve modlar Jup rehberiyle aynı mı?

**C:** Evet. Dört mod, cüzdan listesi, çalışma günlüğü ve ücretler aynı sayfada yer alır. Tam adımlar için [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md) sayfasına bakın.

## GTokenTool ile iletişim <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve yasal feragat**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, herhangi bir gerekçeyle ve tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen yatırımınızı dikkatle yapın.**
