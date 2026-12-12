---
description: "LetsBonk token çıkarma ve toplu alım (bundled buy) akışı; özgün video korunur, ücretler ve adres üst sınırı açıklanır."
---

# Letsbonk token çıkarma ve toplu alım (bundled buy) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/bundle)** <!-- tool-cta -->

Bu araç LetsBonk’ta token çıkarıp toplu alım yapmak için kullanılır. İşlemler PUMP token çıkarma ve toplu alım (bundled buy) rehberi ile aynı formu kullanır; [Pump lansmanı ve alım](https://sol.gtokentool.com/zh-CN/pump/bundle) sayfasını açabilirsiniz. Aynı sayfadaki kılavuz ve SSS hâlâ LetsBonk’u ayrı ele alıyor: adres üst sınırı kılavuzu Pump için en fazla 16 içe aktarılan adres, LetsBonk için **12** diyor; SSS Pump için adres başına **0.02** SOL (LetsBonk **0.03**), VIP 0.001 yazıyor. Formun ihraç bölümü ise “en fazla 12 adres desteklenir”, adres başına 0.02 SOL diyor.

## Video rehberi

{% embed url="https://youtu.be/6ICoqC45aKA" %}

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Oluşturan cüzdanda yeterli SOL: ilk alım, hizmet ücreti, Jito bahşişi, ağ ücreti; isteğe bağlı “token sözleşmesini önceden oluştur” (0.08 SOL).
3. Token adı, sembolü, açıklaması ve logosu (256×256 önerilir).
4. **Ücretler ve üst sınır**: Form adres başına **0.02 SOL** ve en fazla **12** adres yazıyor. SSS ayrıca LetsBonk için **0.03** SOL/adres diyor; kılavuz LetsBonk üst sınırını **12**, Pump’ı en fazla **16** olarak veriyor. Sayfada görünen üst sınırı aşmayın.

## Adımlar

### 1. Token çıkarma sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

Sayfa başlığı “Pump lansmanı ve alım”. Daha ayrıntılı adımlar için PUMP token çıkarma ve toplu alım (bundled buy) rehberine bakın.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tAzERjp0Ek5xNCpaGrph/pump-bundle-01-full-unconnected.png" alt="Pump lansman ve alım sayfası, bağlantı yokken tam sayfa"><figcaption><p>Token bilgilerini doldurun, simgeyi yükleyin; işlev seçeneklerini, içe aktarılan cüzdanları ve ihraç bölümünü kontrol edin</p></figcaption></figure>

### 2. Token bilgilerini doldurup simgeyi yükleyin

“Token bilgileri”nde ad, sembol, alım miktarı ve açıklamayı doldurun, toplama para birimi olarak SOL/USDC seçin; “Token simgesi” alanına logoyu yükleyin.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/3xosoQq65EmltYG0vYgj/pump-bundle-02-token-fields.png" alt="Token bilgileri alanları"><figcaption><p>Token adı, sembolü, alım miktarı ve açıklamayı doldurun</p></figcaption></figure>

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/MQysh8zQqU7qg6lFaD6j/pump-bundle-03-logo-upload.png" alt="Token simgesi yükleme alanı"><figcaption><p>Token simgesini önerilen boyutta yükleyin</p></figcaption></figure>

### 3. İhtiyaca göre işlev seçeneklerini açın

“İşlev seçenekleri”ndeki “İletişim bilgileri ekle”, “Kaos modu”, “Sahip ödülleri” ve “Lansman ve taşıma alımı” varsayılan olarak kapalıdır; yalnızca gerektiğinde açın ve sayfadaki açıklamayı okuyun.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1PVtYcVnLvha9cTy9gQy/pump-bundle-04-options.png" alt="İşlev seçenekleri varsayılan olarak kapalı"><figcaption><p>İşlev seçenekleri varsayılan olarak tümüyle kapalı; açmadan önce ücret ve koşul değişikliklerini okuyun</p></figcaption></figure>

### 4. İçe aktarılan hesaplarla öncelikli alım (isteğe bağlı)

“İçe aktarılan hesaplarla öncelikli token alımı”nı açtıktan sonra sayfadaki yönlendirmeyi izleyerek içe aktarılan cüzdanları ve her birinin alım tutarını ekleyin. Hizmet ücretini oluşturan cüzdan öder.

{% hint style="warning" %}
İçe aktarılan özel anahtarlar yalnızca yerel imzalama için kullanılır. Özel anahtarları başkalarına göndermeyin. Her içe aktarılan cüzdanda ağ ücreti için pay bırakılmalıdır.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/FCe5EqVWJ9XoavkE0xFu/pump-bundle-05-import-wallets-off.png" alt="İçe aktarılan hesap anahtarı kapalı durumu"><figcaption><p>“İçe aktarılan hesaplarla öncelikli token alımı” varsayılan olarak kapalı; açtıktan sonra adres ekleyin</p></figcaption></figure>

### 5. Ücretleri kontrol edip ihraç edin

İhraç bölümü şunu yazar: en fazla 12 adres desteklenir, tüm hizmet ücretlerini oluşturan cüzdan öder; ücret adres başına 0.02 SOL. Aynı sayfadaki kılavuz/SSS LetsBonk için ayrıca 0.03 SOL/adres ve 12 adres üst sınırı yazıyor. Bağlantı yokken ihraç düğmesi **Connect**; bağlandıktan sonra sayfadaki “Hemen oluştur”a tıklayıp cüzdanda onaylayın.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bWut7cbUVoWEZUoD5DEs/pump-bundle-06-tip-and-fee.png" alt="İhraç bölümü ücretleri ve sayfa içi kılavuz"><figcaption><p>İhraç bölümündeki ücretler ile aynı sayfadaki kılavuzdaki adres üst sınırı ve hizmet ücreti açıklaması (LetsBonk farkları dahil)</p></figcaption></figure>

İsteğe bağlı olarak “İletişim bilgileri ekle”yi açıp resmi site/Telegram/Twitter bilgilerini doldurabilirsiniz:

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/OSxelWcaBswGJ5utv2es/pump-bundle-07-contacts-empty.png" alt="İletişim bilgileri boş alanları"><figcaption><p>İsteğe bağlı iletişim bilgileri alanları; diğer işlev anahtarları kapalı kalır</p></figcaption></figure>

## Sonuç ve önemli notlar

* Formun ihraç bölümü adres başına 0.02 SOL ve en fazla 12 adres yazıyor; SSS ayrıca LetsBonk için 0.03 SOL/adres, kılavuz LetsBonk üst sınırını 12, Pump’ı en fazla 16 olarak veriyor.
* Oluşturma ve alım bir Jito Bundle olarak gönderilir: paket ya tümüyle başarılı olur ya da başarısız.
* Alanların ayrıntılı açıklaması için PUMP token çıkarma ve toplu alım (bundled buy) rehberine bakın.

## Sıkça sorulan sorular (SSS)

### Q: LetsBonk ücretleri ve adres üst sınırı nedir?

**A:** SSS: Pump adres başına 0.02 SOL (LetsBonk 0.03), VIP 0.001. Kılavuz: Pump en fazla 16 içe aktarılan adres, LetsBonk 12. Formun ihraç bölümü en fazla 12 adres ve adres başına 0.02 SOL yazıyor.

### Q: Pump rehberini de okumam gerekir mi?

**A:** Karşılaştırmak için PUMP token çıkarma ve toplu alım (bundled buy) rehberine bakmanız önerilir; alan açıklamaları daha ayrıntılıdır.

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
