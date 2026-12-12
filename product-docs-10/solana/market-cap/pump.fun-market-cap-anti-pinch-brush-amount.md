---
description: "Piyasa değeri yönetimi sayfasındaki sandwich korumalı hacim artırma modunun açıklaması; ücret olarak token kullanımı ve flash loan dahil."
---

# Sandwich korumalı hacim artırma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/jupMarket)** <!-- tool-cta -->

"Sandwich korumalı hacim artırma", "Piyasa değeri yönetimi" sayfasındaki bir çalışma modudur; ayrı bir web adresi yoktur. Token çiftini seçme, cüzdan içe aktarma, işlem aralığını ayarlama ve günlüğü inceleme adımları [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md) ile aynıdır. Bu sayfa yalnızca bu moda özgü ek alanları anlatır.

Jup girişinden [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) veya [Raydium girişinden](raydium-volume-bot.md) girebilir, ardından "Mod" bölümünde "Sandwich korumalı hacim artır" seçeneğini işaretleyebilirsiniz.

## Video gösterim

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Önce [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md) ile hedef tokeni, temel tokeni ve DEX’i seçin, cüzdanları içe aktarın.
3. İçe aktarılan cüzdanların, platform hizmet ücreti, ağ ücreti ve gas öncelik ücretini ödemek için kendi SOL bakiyesine sahip olması gerekir; alım yaparken ayrıca yeterli temel token bulunmalıdır.
4. Ücretler piyasa değeri yönetiminin diğer modlarıyla aynıdır: her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
5. Çalışma sırasında sayfayı açık tutmanız gerekir.

## Adımlar

### 1. Piyasa değeri yönetimine girin, tokeni, DEX’i ve cüzdanları hazırlayın

[https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) adresini açın (varsayılan DEX PumpFun AMM) veya [Raydium girişini](raydium-volume-bot.md) kullanın. Sağ üst köşedeki **Connect** düğmesine tıklayın ve ağın **Solana Mainnet** olduğunu doğrulayın. Bu sayfadaki ekran görüntüleri cüzdan bağlı değilken alınmış boş durumu gösterir.

"Token çifti" bölümünde hedef tokeni ve temel tokeni seçin, "DEX seçimi"nde taban havuzu doğru seçin, ardından "Cüzdan listesi"nde "Cüzdan içe aktar"a tıklayın. Bu adımların ekran görüntüleri ve tam açıklaması ana rehberde yer alır.

### 2. "Sandwich korumalı hacim artır" seçeneğini seçin ve alanları doğrulayın

"Mod" bölümünde "Sandwich korumalı hacim artır" seçeneğini işaretleyin. Tutar seçenekleri "Fiyat yükselt" ile aynıdır; varsayılanı "Sabit" 0.01 SOL’dir, "Tümü", "Rastgele", "Rastgele yüzde" de seçilebilir. İşlem aralığı (saniye) varsayılan 0 ile 1 arası, kayma (%) varsayılan 10, GAS varsayılan olarak "Varsayılan" seçili ve değeri 500000’dir.

Sayfa, sandwich korumalı hacim artırma sırasında GAS’in düşürülebileceğini, sandwich saldırısına uğradıysanız GAS’in 2 ila 3 milyona çıkarılabileceğini belirtiyor. Durumunuza göre ayarlayın, yalnızca varsayılan değerlerle yetinmeyin.

Gelişmiş ayarlar varsayılan olarak kapalıdır: çok iş parçacıklı, birden fazla tokeni birlikte artırma, ücret olarak token kullanımı, flash loan, tur sayısı. Bunlardan "ücret olarak token kullanımı" ve "flash loan", fiyat yükseltmeye göre bu moda özgü ek seçeneklerdir. Gelişmiş ayarların açıklaması şöyledir: "Tüm isteğe bağlı özellikler burada toplanır ve varsayılan olarak kapalıdır; ihtiyacınız yoksa dokunmayın."

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Sandwich korumalı hacim artırma modu: tutar, işlem parametreleri, ücret olarak token kullanımı ve flash loan"><figcaption><p>"Sandwich korumalı hacim artır" seçin. Gelişmiş ayarlarda "ücret olarak token kullanımı" ve "flash loan" görünür, varsayılan olarak kapalıdır</p></figcaption></figure>

### 3. "Başlat"a tıklayın ve sayfayı açık tutun

"Çalışma günlüğü" bölümünde "Başlat"a tıklayın, bitirmek istediğinizde "Durdur"a tıklayın. Token seçilmediğinde "Güncel fiyat" $ NaN olarak görünebilir. Sağ tarafta "Ücret: 0.001 SOL" görünür. Çalışma sırasında sayfayı açık tutun. Bu sayfada işlem sonucu ekran görüntüsü yoktur.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Çalışma günlüğü: başlat, durdur, ücret 0.001 SOL"><figcaption><p>"Başlat"a tıklayın. Ücret 0.001 SOL’dir</p></figcaption></figure>

## Sonuç ve önemli notlar

* "Sandwich korumalı hacim artırma" aynı sayfadaki bir moddur; ayrı bir araç değildir ve ayrı bir web adresi yoktur.
* Alımda kayma değerini çok yüksek ayarlamayın ve alımları çok hızlı yapmayın. "Ücret olarak token kullanımı" veya "flash loan" açık olsa bile gerçek risk kayma değerine ve tek işlem tutarına bağlıdır.
* Her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
* Çalışma sırasında sayfayı açık tutmanız gerekir. Her işlem gerçek bir zincir üstü işlemdir.
* Mevcut sayfanın formunda ve yardım metinlerinde Token2022, Ultra, GMGN, RPC veya akıllı kayma ile ilgili ifade yok. Bu sayfa ayrıca eski rehberlerdeki "ağırlıklı olarak PUMP iç piyasasında işlem yapılır" gibi mevcut sayfada bulunmayan kapanış cümlelerini de kullanmıyor.

## Sıkça sorulan sorular

### S: "Sandwich korumalı hacim artırma" ile "işlem hacmi artırma" arasındaki fark nedir?

**C:** "İşlem hacmi artırma" alım ve satış olasılıklarına göre emir gönderir; alım tutarı aralığını, satış tutarı yüzdesini ve "minimum satış tokeni eşiğini ()" kullanır. "Sandwich korumalı hacim artırma"nın tutar seçenekleri "Fiyat yükselt" ile aynıdır ve ek olarak "ücret olarak token kullanımı" ile "flash loan" sunar. İki mod da aynı "Piyasa değeri yönetimi" sayfasındadır.

### S: Sandwich korumalı hacim artırmayı kullanmak için Jup girişi şart mı?

**C:** Hayır. Raydium girişinden de "Sandwich korumalı hacim artır" seçilebilir. Sayfa içi açıklamada bir zamanlar bu modun yalnızca toplayıcı (aggregator) girişinde göründüğü yazıyordu, ancak mevcut sitede her iki girişte de bu mod görünüyor.

### S: Ücretler ne kadar? Sayfayı kapatırsam ne olur?

**C:** Her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; buna ağ ücreti, öncelik ücreti, işlem platformu ücreti ve kayma maliyeti eklenir. Mevcut sayfadan ayrıldığınızda görev durur; emir göndermeye devam eden bir sunucu yoktur.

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
