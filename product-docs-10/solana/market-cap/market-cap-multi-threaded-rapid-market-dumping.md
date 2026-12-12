---
description: "Piyasa değeri yönetimi sayfasındaki fiyat düşürme modu ve gelişmiş ayarlardaki çok iş parçacıklı seçenek."
---

# Çok iş parçacıklı hızlı fiyat düşürme rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/jupMarket)** <!-- tool-cta -->

"Fiyat düşür" (dump), "Piyasa değeri yönetimi" sayfasındaki bir çalışma modudur; "çok iş parçacıklı" ise bu modun "Gelişmiş ayarlar" bölümündeki isteğe bağlı seçenektir. İkisi ayrı araç değildir. Token çiftini seçme, cüzdan içe aktarma ve günlüğü inceleme adımları için [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md) sayfasına bakın. [Raydium girişinden](raydium-volume-bot.md) girip ardından "Fiyat düşür"ü de seçebilirsiniz.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Önce ana rehberle hedef tokeni, temel tokeni ve DEX’i seçin, cüzdanları içe aktarın. Fiyat düşürme bir satış işlemidir; cüzdanda yeterli hedef token ve ücretleri ödemek için SOL bulunmalıdır.
3. Ücretler piyasa değeri yönetiminin diğer modlarıyla aynıdır: her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
4. Çalışma sırasında sayfayı açık tutmanız gerekir.
5. "Cüzdan listesi"ndeki "Tümünü sat" başka bir düğmedir ve seçili cüzdanlardaki hedef tokeni satmak için kullanılır. Bu sayfa "Fiyat düşür" modunu anlatır, "Tümünü sat" çalıştırılmadı.

## Adımlar

### 1. Piyasa değeri yönetimine girin, tokeni ve cüzdanları hazırlayın

[https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) adresini açın veya [Raydium girişini](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0) kullanın. Sağ üst köşedeki **Connect** düğmesine tıklayın ve ağın **Solana Mainnet** olduğunu doğrulayın. Bu sayfadaki ekran görüntüleri cüzdan bağlı değilken alınmış boş durumu gösterir.

"Token çifti" bölümünde hedef tokeni ve temel tokeni seçin, "DEX seçimi"nde taban havuzu doğru seçin, ardından "Cüzdan listesi"nde "Cüzdan içe aktar"a tıklayın. Tam adımlar için [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md) sayfasına bakın.

### 2. "Fiyat düşür"ü seçin ve tutarı ayarlayın

"Mod" bölümünde "Fiyat düşür" seçeneğini işaretleyin. Varsayılan tutar "Sabit" 1000’dir ve ekran görüntüsünde SOL son eki yoktur; "Tümü", "Rastgele" veya "Rastgele yüzde" de seçilebilir. Satmak istediğiniz miktarı girin; 1000’i tüm tokenler için geçerli bir varsayılan satış miktarı sanmayın.

Burada "hedef fiyat" alanı yok; RaydiumV2, RaydiumV3 veya ayrı bir "Havuz türü" kontrolü de bulunmuyor.

İşlem aralığı (saniye) varsayılan 0 ile 1 arası, kayma (%) varsayılan 10, GAS varsayılan olarak "Varsayılan" seçili ve değeri 500000’dir. Gelişmiş ayarlar varsayılan olarak kapalıdır: çok iş parçacıklı, birden fazla tokeni birlikte artırma, tur sayısı. Gelişmiş ayarların açıklaması şöyledir: "Tüm isteğe bağlı özellikler burada toplanır ve varsayılan olarak kapalıdır; ihtiyacınız yoksa dokunmayın."

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Fiyat düşürme modunun varsayılan parametreleri, çok iş parçacıklı kapalı"><figcaption><p>"Fiyat düşür" seçin. Varsayılan sabit tutar 1000, çok iş parçacıklı varsayılan olarak kapalı</p></figcaption></figure>

### 3. Aynı anda birden fazla işlem göndermeniz gerekiyorsa "Çok iş parçacıklı"yı açın

"Çok iş parçacıklı"yı açtığınızda gelişmiş ayarlar "1 öğe etkin" yazar. "Çok iş parçacıklı (birden fazla işlem aynı anda yürütülür)" alanı varsayılan 4 değeriyle, "Görev yürütme aralığı (saniye)" alanı ise varsayılan 3 ile 4 arası değeriyle görünür. Sayfa içi açıklamada, çok iş parçacıklı açıldığında birden fazla worker’ın her birinin rastgele cüzdan seçip rastgele aralıklarla işlem yürüttüğü belirtilir.

Aynı anda birden fazla işlem göndermeniz gerekmiyorsa "Çok iş parçacıklı"yı kapalı tutun.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Fiyat düşürme modunda çok iş parçacıklı açık, varsayılan 4, aralık 3-4 saniye"><figcaption><p>"Çok iş parçacıklı" açıldığında 1 öğe etkin yazar; varsayılan 4 işlem aynı anda yürür, görev yürütme aralığı 3-4 saniyedir</p></figcaption></figure>

### 4. "Başlat"a tıklayın ve sayfayı açık tutun

"Çalışma günlüğü" bölümünde "Başlat"a tıklayın, bitirmek istediğinizde "Durdur"a tıklayın. Token seçilmediğinde "Güncel fiyat" $ NaN olarak görünebilir. Sağ tarafta "Ücret: 0.001 SOL" görünür. Çalışma sırasında sayfayı açık tutun. Bu sayfada işlem sonucu ekran görüntüsü yoktur.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Çalışma günlüğü: başlat, durdur, ücret 0.001 SOL"><figcaption><p>"Başlat"a tıklayın. Ücret 0.001 SOL’dir</p></figcaption></figure>

## Sonuç ve önemli notlar

* "Fiyat düşür" ve "çok iş parçacıklı" aynı "Piyasa değeri yönetimi" sayfasındadır; ayrı araçlar değildir.
* Mevcut sitedeki fiyat düşürme modunda "hedef fiyat" alanı yok; RaydiumV2, RaydiumV3 veya ayrı bir "Havuz türü" kontrolü de bulunmuyor.
* Her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
* Çalışma sırasında sayfayı açık tutmanız gerekir. Sekmeyi kapattığınızda emir göndermeye devam eden bir sunucu yoktur.
* Her işlem gerçek bir zincir üstü işlemdir. Başlatmadan önce satış miktarını, kaymayı ve cüzdan bakiyelerini doğrulayın.

## Sıkça sorulan sorular

### S: Fiyat düşürmedeki varsayılan 1000 tutarının birimi nedir?

**C:** Mevcut sitede varsayılan "Sabit" 1000’dir ve ekran görüntüsünde bu giriş alanında SOL son eki yoktur. Satmak istediğiniz miktarı kendiniz girin; 1000’i tüm tokenler için geçerli varsayılan bir değer sanmayın. "Tümü", "Rastgele" veya "Rastgele yüzde" de seçebilirsiniz.

### S: Çok iş parçacıklı varsayılan değeri nedir?

**C:** "Çok iş parçacıklı" açıldığında "Çok iş parçacıklı (birden fazla işlem aynı anda yürütülür)" varsayılan 4, "Görev yürütme aralığı (saniye)" ise 3 ile 4 arasıdır. Aynı anda birden fazla işlem göndermeniz gerekmiyorsa kapalı tutmanız yeterli.

### S: "Tümünü sat" ile "fiyat düşür" aynı şey mi?

**C:** Hayır. "Tümünü sat" "Cüzdan listesi"ndeki bir düğmedir ve seçili cüzdanlardaki hedef tokeni satmak için kullanılır. "Fiyat düşür" ise "Mod" bölümündeki bir çalışma biçimidir; tutar ve aralık ayarlayabilir, gerektiğinde çok iş parçacıklıyı açabilirsiniz.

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
