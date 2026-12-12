---
description: "Birden fazla cüzdanın pump.fun pozisyonlarını aynı blokta toplu hâlde (bundle) satışa çıkarın."
---

# Pump tek tıkla satış rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/pumpSell)** <!-- tool-cta -->

“Çok cüzdanlı toplu satış”, en fazla yaklaşık 34 adresin satışını tek bir bundle yürütmesinde birleştirerek satışların mümkün olduğunca aynı blokta tamamlanmasını sağlar. Sayfada hizmet ücreti cüzdan başına **0.005 SOL** (abonelikte 0.001 SOL) olarak görünür. Jito / bahşiş ücretini kimin ödediği konusunda formdaki ücret açıklaması ile sayfa başındaki tanıtım ve kılavuz tam örtüşmüyor; göndermeden önce sayfada görünen değer geçerlidir (aşağıdaki adımlara ve SSS’ye bakın).

## Video rehberi

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Satılacak tokenın sözleşme adresi ve o tokenı elinde tutan cüzdanlar.
3. Satışa katılan her cüzdanda ağ ücretini karşılayacak az miktarda SOL kalmalı; sayfaya göre hizmet ücreti ilk cüzdandan tek seferde kesilir.
4. **Ücretler (sayfada o anda görünen değer geçerlidir)**: hizmet ücreti cüzdan başına **0.005 SOL** (abonelikte 0.001 SOL); bahşiş kademeleri varsayılan **0.0001** / hızlı **0.0003** / çok hızlı **0.0008** SOL, özel de girilebilir. Kılavuz tek seferde en fazla **34** adres diyor.

## Adımlar

### 1. Çok cüzdanlı toplu satış sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

Sayfa başlığı “Çok cüzdanlı toplu satış”. **Connect** ile cüzdanı bağlayın ve **Solana Mainnet**’i doğrulayın. Bu sayfada DEX / havuz türü açılır listesi yok; üst çubuktaki PUMP / SEL gibi etiketler statik işaretlerdir.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Çok cüzdanlı toplu satış sayfası, bağlantı yokken tam sayfa"><figcaption><p>Bağlantı yokken tam sayfa: token adresi, cüzdan listesi ve hızlandırma bahşişi; işlem düğmesi Connect</p></figcaption></figure>

### 2. Token adresini girin

“01 Token adresi” bölümünde “lütfen token adresini seçin veya girin” ipucuna göre satılacak tokenı girin.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Token adresi boş giriş"><figcaption><p>Token adresi alanında satılacak tokenı seçin veya girin</p></figcaption></figure>

### 3. Satış cüzdanlarını içe aktarın

“02 Cüzdan listesi”nde “Cüzdanı içe aktar”a tıklayın. “Cüzdanları yenile”, “Tümünü sil”, “Transfer”, “Topla” işlevlerini de kullanabilirsiniz. Boş durum ipucu: henüz içe aktarılmış cüzdan yok, eklemek için “Cüzdanı içe aktar”a tıklayın. Tablo sütunları: #, adres, SOL bakiyesi, işlem.

{% hint style="warning" %}
Yalnızca resmi sayfadaki içe aktarma girişinden işlem yapın; özel anahtarları kimseye göndermeyin veya sohbete yapıştırmayın. İçe aktardıktan sonra önce “Cüzdanları yenile”ye tıklayıp bakiyeyi kontrol etmeniz, sonra devam etmeniz önerilir.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Cüzdan listesi boş durumu"><figcaption><p>Cüzdan listesi boşken “Cüzdanı içe aktar”a tıklayarak ekleyin; cüzdanları yenile, tümünü sil, transfer ve topla kullanılabilir</p></figcaption></figure>

### 4. Ücretleri kontrol edip bahşişi ayarlayın

Cüzdan listesindeki ücret açıklaması şöyle:

* Hizmet ücreti: cüzdan başına 0.005 SOL (abonelikte 0.001 SOL); tüm cüzdanların hizmet ücreti **ilk cüzdandan** tek seferde kesilir.
* Bahşiş: her gönderimde yalnızca bir kez kesilir, cüzdan sayısından bağımsızdır; açıklamaya göre bu da **ilk cüzdandan** kesilir.
* Ağ ücreti: her işlem için ayrı ayrı kesilir; işlemi kim gönderiyorsa ondan kesilir.

“03 Hızlandırma bahşişi”nde **varsayılan 0.0001** / **hızlı 0.0003** / **çok hızlı 0.0008** seçin veya özel bahşiş girin. Bağlantı yokken alttaki düğme **Connect** olur; bağlanıp cüzdanları işaretledikten sonra sayfadaki düğmeye göre satışı yürütün ve cüzdanda onaylayın (bu rehber başarılı sonuç ekran görüntüsü içermez).

Sayfa başındaki tanıtım ve kılavuzun “ücreti kim öder” satırı ayrıca şunu yazıyor: hizmet ücretini ilk adres öder, **Jito bahşişini son adres öder**. Bu, formdaki “bahşiş de ilk cüzdandan kesilir” ifadesiyle çelişiyor. İki açıklamayı birlikte okuyun ve göndermeden önce sayfada yazan metni esas alın.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Ücret açıklaması ve hızlandırma bahşişi"><figcaption><p>Hizmet ücreti, bahşiş ve ağ ücreti açıklamalarını kontrol edip hızlandırma bahşişi kademesini seçin</p></figcaption></figure>

## Sonuç ve önemli notlar

* Toplu satış, birden fazla satış emrinin mümkün olduğunca aynı satış öncesi fiyatı paylaşmasını amaçlar; yine de gerçek zincir üstü işlemdir, önce küçük tutarla deneyin.
* İlk cüzdanda hizmet ücretini (ve formdaki açıklamaya göre bahşişi, eğer o şekilde kesilirse) karşılayacak yeterli SOL olduğundan emin olun.
* Her cüzdanda ağ ücreti için kendi SOL’u kalmalıdır.
* Bu sayfada DEX açılır listesi yok; token artık pump.fun birleşik eğrisinde değilse aracın hâlâ uygun olup olmadığını önce doğrulayın.

## Sıkça sorulan sorular (SSS)

### Q: Neden tek tek satmak yerine toplu satış yapılır?

**A:** Birleşik eğride her satış fiyatı düşürür; sırayla satmak satışı giderek kötüleştirir. Toplu satış, birden fazla satış emrini olabildiğince birlikte yürütmeyi amaçlar.

### Q: Hizmet ücretini ve bahşişi kim öder?

**A:** Formdaki ücret kutusu: hizmet ücreti ve bahşiş ilk cüzdandan kesilir; ağ ücretini işlemi başlatan cüzdan kendisi öder. Sayfa başındaki tanıtım ve kılavuz ayrıca “Jito bahşişini son adres öder” diyor. İkisi çeliştiğinde göndermeden önce sayfada görünen değer geçerlidir; ilgili cüzdanlarda yeterli SOL bırakın.

### Q: En fazla kaç adres destekleniyor?

**A:** Sayfadaki kılavuz en fazla 34 bundle yürütmesi diyor.

### Q: Her cüzdanda SOL olması gerekiyor mu?

**A:** Evet. Hizmet ücreti ilk adres tarafından karşılansa bile her adres ağ ücretini kendi bakiyesinden öder.

## GTokenTool’a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerini görüntüleyin](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden, dilediği zaman ve tamamen kendi takdirine bağlı olarak değiştirme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanmalar gösterir; sanal varlıklarda işlem yapmak yüksek risk taşır. **Lütfen dikkatli yatırım yapın.**
