---
description: "Tokenleri doğrudan belirttiğiniz cüzdan adreslerine satın alır; tokenler önce fon cüzdanına geçmez."
---

# Hedefli alım rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/airdropSection/buyToDesignatedAddress)** <!-- tool-cta -->

Hedefli alım, tokenleri doğrudan girdiğiniz cüzdan adreslerine satın alır; her satıra bir adres yazılır ve tokenler önce fon cüzdanına geçmez. Ödemeyi SOL, USDC veya USDT ile yapabilir ve işlem platformunu kendiniz seçebilirsiniz. Her alım için 0.001 SOL hizmet ücreti alınır ve bu ücret ilgili alım işleminin içine yazılır. Listedeki adresler birer kez denenir ve sonra otomatik olarak durur.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Satın alınacak token adresi ve tokenleri alacak cüzdan adresleri (her satıra bir adet).
3. Bir fon cüzdanı. Bu sayfada fon cüzdanı "Özel anahtar" ile içe aktarılır; "Yerel içe aktarma" adlı bir düğme yoktur. Özel anahtarınızı kimseye göndermeyin; sohbetlerde veya ekran görüntülerinde de göstermeyin. Bu sayfa doldurulmuş özel anahtar alanını göstermez.
4. Fon cüzdanında yeterli ödeme tokeni (sayfa açıldığında varsayılan SOL’dur, USDC veya USDT de kullanılabilir) ve 0.001 SOL hizmet ücreti, ağ ücreti ile alıcı adresin henüz token hesabı yoksa hesap oluşturmak için gereken kirayı karşılayacak kadar SOL bulundurun.
5. Eski adres `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` mevcut girişe yönlendirilir.

## Adımlar

### 1. Hedefli alım sayfasını açın ve ağı doğrulayın

Hedefli alım sayfasını açın: [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Sağ üst köşedeki **Connect** düğmesine tıklayarak cüzdanı bağlayın; ağın **Solana Mainnet**, dilin Türkçe olduğunu doğrulayın. Bu sayfadaki ekran görüntüleri cüzdan bağlı değilken alınmış boş durumu gösterir.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Hedefli alım sayfası, sağ üstte Connect ve Solana Mainnet"><figcaption><p>Hedefli alım sayfasını açın, cüzdanı bağlayın ve ağın Solana Mainnet olduğunu doğrulayın</p></figcaption></figure>

### 2. "Alınacak token"u doldurun, ödeme tokenini ve DEX’i seçin

"01 Alınacak token" bölümünde "Alınacak token" alanına token adresini girin; alanın ipucu metni "Lütfen token adresini girin" şeklindedir.

Ödeme tokeni seçenekleri: SOL yerel tokeni (sayfa açıldığında varsayılan), USDC stablecoin, USDT stablecoin.

"DEX seçimi" sayfa açıldığında varsayılan olarak Raydium CLMM’dir. Açılır menüde toplam 10 madde vardır ve etiketler sırasıyla şöyledir: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump resmi site, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. Sayfa içi açıklamada Pump.fun, Boop.fun yazımı geçebilir; adımlarda menü etiketleri esas alınır. Bir DEX seçtikten sonra "Güncel işlem rotası" ödeme tokeninden "hedef tokene" kadar gösterilir ve ilgili platformun rozetini taşır.

Sayfa içi açıklamada kaymanın sabit %10 (1000 bps) olduğu belirtilir. Bu sayfada değiştirilebilir bir kayma giriş alanı yoktur.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Ödeme tokeni ve DEX seçimi, açılır menünün ilk yarısı"><figcaption><p>Ödeme tokeni varsayılan SOL; DEX seçimi varsayılan Raydium CLMM. Açılır menünün ilk yarısında Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump resmi site var</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="DEX seçimi açılır menüsünün ikinci yarısı"><figcaption><p>Açılır menünün ikinci yarısında ayrıca PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca var</p></figcaption></figure>

### 3. Fon cüzdanını içe aktarın

"02 Fon cüzdanı" bölümünde alanın adı "Özel anahtar"dır; boş durumda "Henüz içe aktarılmadı" rozeti görünür ve giriş alanının ipucu metni "Base58 formatında özel anahtar girin" şeklindedir. Sağdaki "Cüzdanı oku" düğmesi içe aktarma yapılmadan kullanılamaz. İçe aktarma başarılı olduğunda cüzdan adresi, SOL bakiyesi ve TOKEN bakiyesi görüntülenebilir.

Özel anahtarı yalnızca resmi sayfada girin ve kimseye göndermeyin. Bu sayfadaki ekran görüntüleri içe aktarma yapılmamış durumu gösterir; doldurulmuş özel anahtar alanı gösterilmez.

Tüm ücretler fon cüzdanından ödenir: her alım için 0.001 SOL hizmet ücreti, ağ ücreti ve alıcı adresin henüz token hesabı yoksa kira.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Fon cüzdanı: özel anahtar, henüz içe aktarılmadı, cüzdanı oku"><figcaption><p>Fon cüzdanı "Özel anahtar" ile içe aktarılır. İçe aktarılmadığında "Henüz içe aktarılmadı" görünür ve "Cüzdanı oku" kullanılamaz</p></figcaption></figure>

### 4. Tokenlerin alınacağı cüzdan adreslerini girin

"03 Alım parametreleri" bölümünde "Tokenlerin alınacağı cüzdan adresleri" alanına alıcı adresleri girin; alanın ipucu metni "Her satıra bir cüzdan adresi" şeklindedir. Altında "Her satıra bir cüzdan adresi · tekrarlar çıkarıldıktan sonraki adres sayısı" gösterilir; boş durumda 0’dır.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Tokenlerin alınacağı cüzdan adresleri, boş durum"><figcaption><p>Her satıra bir alıcı adresi girin; tekrarlar çıkarıldıktan sonraki adres sayısı altında gösterilir</p></figcaption></figure>

### 5. Alım tutarını ayarlayın

Varsayılan olarak "Alım tutarı · rastgele" kapalıdır ve tek "Alım tutarı" alanı 0.00001 SOL’dir (sabit değer). Bu tutarı gerçek ihtiyacınıza göre değiştirin; gerçekten bu kadar az almak istemiyorsanız sayfanın varsayılan değerini olduğu gibi kullanmayın.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Varsayılan sabit alım tutarı 0.00001 SOL"><figcaption><p>Varsayılan olarak "Alım tutarı · rastgele" kapalıdır; "Alım tutarı" 0.00001 SOL’dir</p></figcaption></figure>

Rastgele tutar istiyorsanız "Alım tutarı · rastgele"yi açın ve "Minimum" ile "Maksimum" değerlerini girin. Sayfa içi açıklamada rastgele tutarın yalnızca bir kez çekildiği ve bu turda her adres için aynı değerin kullanıldığı belirtilir; kesin miktar istiyorsanız sabit tutar kullanın.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Alım tutarı · rastgele açıldığında minimum ve maksimum alanları"><figcaption><p>"Alım tutarı · rastgele"yi açtıktan sonra minimum ve maksimum değerleri girin</p></figcaption></figure>

### 6. "Başlat"a tıklayın ve işlem günlüğünü inceleyin

"04 Yürütme parametreleri" bölümünde boştayken düğme "Başlat"tır; sağ tarafta "Ücret 0.001 SOL" görünür. "İşlem günlüğü" sütunları #, zaman, cüzdan adresi, HASH. Boş durumdaki mesaj: "Her yürütme cüzdan, zaman ve işlem hash’iyle birlikte burada görünür."

"Başlat"a tıkladıktan sonra adresler sırayla tek tek satın alınır. Son adres tamamlandığında otomatik olarak durur; sayfa içi açıklamada işlem sırasında da durdurulabileceği belirtilir. Bir satır başarısız olursa günlüğe yazılır ve bir sonraki adresle devam edilir. Görev bitene kadar sayfayı açık tutun. Bu sayfada işlem sonucu ekran görüntüsü yoktur.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Yürütme parametreleri: başlat, ücret 0.001 SOL, boş işlem günlüğü"><figcaption><p>"Başlat"a tıklayın. Ücret 0.001 SOL’dir; işlem günlüğü boşken açıklama metnini gösterir</p></figcaption></figure>

## Sonuç ve önemli notlar

* Tokenler doğrudan listelediğiniz alıcı adreslere alınır; önce fon cüzdanına aktarılıp oradan gönderilmez.
* Her alım için 0.001 SOL hizmet ücreti alınır ve ilgili alım işleminin içine yazılır; ayrıca Solana ağ ücreti ödenir. Alıcı adresin henüz token hesabı yoksa hesap oluşturma kirası da fon cüzdanından ödenir.
* Kayma sabit %10 (1000 bps) olarak ayarlıdır; bu sayfada kayma değiştirilemez.
* Fon cüzdanının özel anahtarını kimseye göndermeyin, ekran görüntülerinde de göstermeyin.
* Görev sürerken sayfayı açık tutun. Her işlem gerçek bir zincir üstü işlemdir.

## Sıkça sorulan sorular

### S: Hedefli alımın ücreti nedir?

**C:** Her alım için 0.001 SOL hizmet ücreti alınır ve ilgili alım işleminin içine yazılır. Ayrıca Solana ağ ücreti ödenir; alıcı adresin henüz token hesabı yoksa hesap oluşturma kirası fon cüzdanından ödenir.

### S: Hangi tokenlerle ödeme yapabilirim? Hangi DEX’ler destekleniyor?

**C:** Ödeme tokeni SOL, USDC veya USDT’dir; sayfa açıldığında varsayılan SOL’dur. DEX seçimi menü etiketleri: Raydium AMM, Raydium CPMM, Raydium CLMM (varsayılan), Bonk, Pump resmi site, PumpFun Swap, BoopFun, Moonit, Meteora (Believe) ve Orca. Kayma sabit %10’dur.

### S: Sayfada "Yerel içe aktarma" düğmesi var mı?

**C:** Yok. Fon cüzdanı alanında "Özel anahtar", "Henüz içe aktarılmadı" rozeti, "Base58 formatında özel anahtar girin" ipucu metni ve içe aktarma yapılmadığında kullanılamayan "Cüzdanı oku" düğmesi görünür.

### S: Rastgele tutarı açtığımda her adresin tutarı farklı mı olur?

**C:** Hayır. Aralık ilk işlemden önce yalnızca bir kez çekilir ve bu turda her adres için aynı değer kullanılır. Kesin miktar istiyorsanız sabit tutar kullanın.

### S: Adreslerden biri başarısız olursa ne olur?

**C:** O satır günlükte başarısız olarak işaretlenir ve bir sonraki adresle devam edilir. Tur, son adres tamamlandığında veya siz işlemi durdurduğunuzda biter.

### S: Fon cüzdanının özel anahtarı yükleniyor mu?

**C:** Yalnızca resmi sayfada girin. Özel anahtarı kimseye göndermeyin. Bu sayfa doldurulmuş özel anahtar alanını göstermez.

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
