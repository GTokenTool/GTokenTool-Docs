---
description: "Piyasa değeri yönetimi sayfasında token çiftini ve DEX’i seçin, cüzdanları içe aktarın ve fiyat yükseltme, fiyat düşürme, işlem hacmi artırma veya sandwich korumalı hacim artırma modlarıyla toplu işlem yapın."
---

# Piyasa değeri yönetim botu rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/jupMarket)** <!-- tool-cta -->

Piyasa değeri yönetimi, işlem talimatlarını önceden tanımlayıp otomatik olarak yürütmenizi ve seçtiğiniz DEX’te toplu emir göndermenizi sağlar. Dokümandaki sandwich korumalı hacim artırma ve çok iş parçacıklı fiyat düşürme rehberleri ile Raydium girişi, aynı "Piyasa değeri yönetimi" sayfasını açar; yalnızca varsayılan DEX veya anlatılan mod farklıdır.

Bu sayfa "Piyasa değeri" girişinden başlar; açıldığında varsayılan DEX PumpFun AMM’dir ve "Fiyat yükselt" modu tam örnek olarak kullanılır. Sandwich korumalı hacim artırma, fiyat düşürme ve çok iş parçacıklı çalışma ile Raydium girişinin açıklaması sayfa sonundaki bağlantılarda yer alır.

## Video gösterim

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Hedef token adresi. Temel token (değer tokeni) sayfa açıldığında varsayılan olarak SOL’dur.
3. İşlemleri yürütecek cüzdan. "Cüzdan listesi"nde "Cüzdan içe aktar"a tıklayarak ekleyin. Özel anahtarınızı kimseye göndermeyin; sohbetlerde veya ekran görüntülerinde de göstermeyin.
4. İçe aktarılan cüzdanların, platform hizmet ücreti, ağ ücreti ve gas öncelik ücretini ödemek için kendi SOL bakiyesine sahip olması gerekir; alım yaparken ayrıca yeterli temel token bulunmalıdır.
5. Ücretler: piyasa değeri yönetiminde her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; her işlemde ayrıca Solana ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma (slippage) maliyeti ödenir. Cüzdan bağlantısı abonelik durumunu doğrulamak ve bakiyeyi göstermek için kullanılır; işlemleri gerçekte içe aktarılan cüzdanlar imzalar.
6. Çalışma sırasında sayfayı açık tutmanız gerekir. Sekmeyi kapattığınızda emir göndermeye devam eden bir sunucu yoktur.

## Adımlar

### 1. Piyasa değeri yönetimi sayfasını açın ve ağı doğrulayın

Piyasa değeri yönetimi sayfasını açın: [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

Sol menüde "Piyasa değeri", sağ sütunda "Bu modül · Piyasa değeri yönetimi" yazar. Sayfa başlığı "Piyasa değeri yönetimi"dir ve varsayılan DEX PumpFun AMM’dir. Eski adres `https://sol.gtokentool.com/zh-CN/market/marketManagement` bu sayfaya yönlendirilir.

Sağ üst köşedeki **Connect** düğmesine tıklayarak cüzdanı bağlayın; ağın **Solana Mainnet**, dilin Türkçe olduğunu doğrulayın. Bu sayfadaki ekran görüntüleri cüzdan bağlı değilken alınmış boş durumu gösterir.

Sayfanın üst kısmında "Piyasa değeri yönetimi" ve "Çalışma geçmişi" olmak üzere iki sekme ile "Tam ekran" bulunur. Altında "Veri raporu" ("mevcut veriler her 40 saniyede bir otomatik yenilenir" etiketiyle) ve "Bakiye doğrulama" yer alır.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Piyasa değeri yönetimi sayfası, solda piyasa değeri, varsayılan DEX PumpFun AMM"><figcaption><p>"Piyasa değeri" girişinden piyasa değeri yönetimine girin, cüzdanı bağlayın ve ağın Solana Mainnet olduğunu doğrulayın</p></figcaption></figure>

### 2. Token çiftini ve DEX’i seçin

"Token çifti" (01) bölümünde "Hedef token seç"e tıklayarak hedef tokeni girin. "Temel token (değer tokeni)" varsayılan olarak SOL’dur (ekran görüntüsünde adres So11...1112 olarak görünür). Tıkladığınızda "Temel token seç" penceresi açılır; liste şöyledir: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Token çifti: hedef token seçimi, temel token SOL, DEX PumpFun AMM"><figcaption><p>Hedef tokeni ve temel tokeni seçin. "Piyasa değeri" girişinde varsayılan DEX PumpFun AMM’dir</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Temel token seçme penceresi"><figcaption><p>Temel token seçin: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

"DEX seçimi" "Piyasa değeri" girişinde varsayılan olarak PumpFun AMM’dir. Açılır menüde toplam 11 madde vardır ve etiketler sırasıyla şöyledir: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. Menüde Letsbonk veya LetsBonk adı yok; Raydium Auto, RaydiumV2 veya RaydiumV3 adlı bir seçenek de bulunmuyor, sayfada ayrı bir "Havuz türü" kontrolü de yok.

Sayfa içi açıklamada Raydium Auto’nun AMM v4 / CPMM / CLMM arasından havuzu otomatik seçtiği belirtiliyor; bu yalnızca açıklamadaki bir ifade, açılır menüde "Raydium Auto" maddesi yok. Sıkça sorulan sorularda, aynı anda birden fazla token çalıştırıldığında bu tokenlerin aynı havuz türünü kullanması gerektiği yazıyor.

Token çiftinin altında "Kullanmadan önce okuyun" uyarısı yer alır: alımda kayma değeri çok yüksek ayarlanmamalı, alımlar çok hızlı yapılmamalı, aksi halde sandwich botlarının saldırısına uğrama riski vardır; birden fazla taban havuz varsa ilgili DEX’i seçin. Hatalı ayar veya yanlış havuz seçiminden doğan ekonomik kayıplardan platform sorumlu değildir. Sayfadaki uyarılar esas alınmalıdır.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="DEX seçimi açılır menüsünün ilk yarısı"><figcaption><p>DEX seçiminin ilk yarısı: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="DEX seçimi açılır menüsünün ikinci yarısı"><figcaption><p>DEX seçiminin ikinci yarısı: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Cüzdanları içe aktarın

"Cüzdan listesi" (06) bölümündeki düğmeler "Cüzdan içe aktar", "Cüzdanları yenile", "Tümünü sil", "Tümünü sat", ayrıca "Transfer" ve "Toplama" şeklindedir. Tablo sütunları: #, adres, SOL bakiyesi, işlem, alım, satış. Boş durumda şu mesaj görünür: henüz cüzdan içe aktarılmadı, eklemek için "Cüzdan içe aktar"a tıklayın. Altta içe aktarılan ve işaretlenen cüzdan sayısı gösterilir.

"Tümünü sat", seçili cüzdanlardaki hedef tokeni satmak için kullanılır. Bu sayfa yalnızca düğmenin işlevini açıklar, "Tümünü sat" çalıştırılmadı. Her kullanımdan önce güncel bakiyeleri görmek için "Cüzdanları yenile"ye tıklamanız önerilir. Özel anahtarları rehberlerde veya sohbetlerde yapıştırmayın.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Cüzdan listesi boş durumu"><figcaption><p>Eklemek için "Cüzdan içe aktar"a tıklayın. İçe aktarılmadığında liste boştur</p></figcaption></figure>

### 4. Önce dört moda bakın, sonra "Fiyat yükselt" örneğiyle parametreleri ayarlayın

"Mod" (02) bölümünde dört seçenek vardır: fiyat yükseltme, fiyat düşürme, işlem hacmi artırma, sandwich korumalı hacim artırma. Raydium girişinde de bu dört mod bulunur.

* **Fiyat yükselt:** Varsayılan tutar "Sabit" 0.01 SOL’dir; "Tümü", "Rastgele", "Rastgele yüzde" de seçilebilir. İşlem aralığı (saniye) varsayılan 0 ile 1 arası, kayma (%) varsayılan 10, GAS varsayılan olarak "Varsayılan" seçili ve değeri 500000’dir ("Hızlı" değil). Gelişmiş ayarlar varsayılan olarak kapalıdır: çok iş parçacıklı, birden fazla tokeni birlikte artırma, maksimum alım limiti, tur sayısı, al ve hemen sat. "Hedef fiyat" alanı yoktur.
* **Fiyat düşür:** Varsayılan tutar "Sabit" 1000’dir (ekran görüntüsünde SOL son eki yok). İşlem aralığı, kayma ve GAS fiyat yükseltmeyle aynıdır. Gelişmiş ayarlar varsayılan olarak kapalıdır: çok iş parçacıklı, birden fazla tokeni birlikte artırma, tur sayısı. Ayrıntılı adımlar için [Çok iş parçacıklı hızlı fiyat düşürme rehberi](market-cap-multi-threaded-rapid-market-dumping.md) sayfasına bakın.
* **İşlem hacmi artır:** Alım olasılığı (%) varsayılan 50, satış olasılığı (%) varsayılan 50, alım tutarı (SOL) varsayılan 0.01 ile 0.02 arası, satış tutarı yüzdesi (%) varsayılan 40 ile 60 arası, minimum satış tokeni eşiği () varsayılan 1’dir. İşlem parametreleri yukarıdakiyle aynıdır. Gelişmiş ayarlar varsayılan olarak kapalıdır: çok iş parçacıklı, birden fazla tokeni birlikte artırma, tur sayısı.
* **Sandwich korumalı hacim artır:** Tutar seçenekleri fiyat yükseltmeyle aynıdır, varsayılanı da "Sabit" 0.01 SOL’dir. Gelişmiş ayarlar varsayılan olarak kapalıdır: çok iş parçacıklı, birden fazla tokeni birlikte artırma, ücret olarak token kullanımı, flash loan, tur sayısı. Ayrıntılar için [Sandwich korumalı hacim artırma rehberi](pump.fun-market-cap-anti-pinch-brush-amount.md) sayfasına bakın.

Gelişmiş ayarların açıklaması şöyledir: "Tüm isteğe bağlı özellikler burada toplanır ve varsayılan olarak kapalıdır; ihtiyacınız yoksa dokunmayın."

Bu sayfa örnek olarak "Fiyat yükselt"i kullanır: modun "Fiyat yükselt" olduğunu doğrulayın, tutarı, işlem aralığını, kaymayı ve GAS’i kontrol edin, ardından gerekiyorsa gelişmiş ayarları açın.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Fiyat yükseltme modunun varsayılan tutarı, işlem parametreleri ve gelişmiş ayarları"><figcaption><p>"Fiyat yükselt" örneği: varsayılan sabit 0.01 SOL, işlem aralığı 0-1 saniye, kayma %10, GAS varsayılan 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Fiyat düşürme modunun varsayılan parametreleri"><figcaption><p>Fiyat düşürme moduna genel bakış. Tam adımlar için çok iş parçacıklı hızlı fiyat düşürme rehberine bakın</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="İşlem hacmi artırma modunun varsayılan parametreleri"><figcaption><p>İşlem hacmi artırma moduna genel bakış: alım ve satış olasılıkları, alım tutarı aralığı, satış tutarı yüzdesi</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Sandwich korumalı hacim artırma modunun varsayılan parametreleri"><figcaption><p>Sandwich korumalı hacim artırma moduna genel bakış. Tam adımlar için sandwich korumalı hacim artırma rehberine bakın</p></figcaption></figure>

### 5. "Başlat"a tıklayın ve çalışma günlüğünü inceleyin

"Çalışma günlüğü" (07) bölümünde "Başlat" ve "Durdur" düğmeleri bulunur. Token seçilmediğinde "Güncel fiyat" $ NaN olarak görünebilir. "Günlüğü temizle" ve "Likidite havuzunu sorgula" da kullanılabilir (bu sayfa yalnızca düğme adını açıklar, "Likidite havuzunu sorgula" tıklanmadı). Sağ tarafta "Ücret: 0.001 SOL" görünür.

"Başlat"a tıkladıktan sonra sayfayı açık tutun, bitirmek istediğinizde "Durdur"a tıklayın. Çalışma sonuçları günlükte görünür. Bu sayfada işlem sonucu ekran görüntüsü yoktur.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Çalışma günlüğü: başlat, durdur, ücret 0.001 SOL"><figcaption><p>"Başlat"a tıklayın. Ücret 0.001 SOL’dir. Token seçilmediğinde güncel fiyat $ NaN olarak görünebilir</p></figcaption></figure>

## Sonuç ve önemli notlar

* "Piyasa değeri" girişi, Raydium girişi ile sandwich korumalı hacim artırma ve fiyat düşürme rehberleri aynı "Piyasa değeri yönetimi" sayfasını kullanır.
* Her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
* Alımda kayma değerini çok yüksek ayarlamayın ve alımları çok hızlı yapmayın; aksi halde sandwich botlarının saldırısına uğrama riski vardır. Tokenin birden fazla taban havuzu varsa ilgili DEX’i seçin.
* Çalışma sırasında sayfayı açık tutmanız gerekir. Sekmeyi kapattığınızda emir göndermeye devam eden bir sunucu yoktur.
* Her işlem, içe aktardığınız cüzdandan çıkan gerçek bir zincir üstü işlemdir ve herkese açık kayıt bırakır.
* Mevcut sayfanın formunda ve yardım metinlerinde Token2022, Ultra, GMGN, RPC veya akıllı kayma ile ilgili ifade yok; bu sayfa eski rehberlerdeki bu anlatımları artık kullanmıyor.

## Sıkça sorulan sorular

### S: Cüzdan bağlamak zorunlu mu? Yalnızca özel anahtar içe aktarmak yeterli mi?

**C:** Cüzdan bağlantısı abonelik durumunu doğrulamak ve bakiyeyi göstermek için kullanılır; işlemleri gerçekte içe aktarılan cüzdanlar imzalar. İçe aktarılan cüzdanın ağ ücreti ve öncelik ücreti için kendi SOL bakiyesine, alım yaparken ayrıca temel tokene ihtiyacı vardır. Özel anahtarınızı kimseye göndermeyin.

### S: Bir tur yaklaşık ne kadar tutar?

**C:** Piyasa değeri yönetiminde her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; buna ağ ücreti, öncelik ücreti, işlem platformu ücreti ve kayma maliyeti eklenir. Sayfadaki "Ücret: 0.001 SOL" ve sayfa içindeki "Maliyet ve gönderim" açıklaması esas alınmalıdır.

### S: Açılır menüde neden Raydium Auto yok?

**C:** Sayfa içi açıklama Raydium Auto’nun AMM v4 / CPMM / CLMM arasından havuzu otomatik seçtiğini belirtiyor, ancak "DEX seçimi" açılır menüsünde "Raydium Auto" maddesi yok. Menü etiketlerine göre seçim yapın; örneğin Raydium AMM, Raydium CPMM veya Raydium CLMM.

### S: Sayfayı yenilersem veya kapatırsam ne olur?

**C:** Döngü mevcut sayfada çalışır. Sayfadan ayrıldığınızda durur. Parametreler ve çalışma geçmişi yerelde kalabilir, ancak sekmeyi kapattığınızda emir göndermeye devam eden bir sunucu yoktur. Görev boyunca sekmeyi açık tutun.

### S: Bu işlemler herkese açık şekilde zincire yazılır mı?

**C:** Evet. Her işlem gerçek bir zincir üstü takastır; gerçek ücretler ödenir ve herkese açık kayıt bırakır.

### S: Sandwich korumalı hacim artırma, fiyat düşürme, Bonk ve Raydium girişi nasıl kullanılır?

**C:** Hepsi aynı "Piyasa değeri yönetimi" sayfasında yer alır. Bkz. [Sandwich korumalı hacim artırma rehberi](pump.fun-market-cap-anti-pinch-brush-amount.md), [Çok iş parçacıklı hızlı fiyat düşürme rehberi](market-cap-multi-threaded-rapid-market-dumping.md), [Raydium piyasa değeri botu rehberi](raydium-volume-bot.md). Bonk, "DEX seçimi"ndeki bir seçenektir; ayrı bir Bonk sayfası yoktur.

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
