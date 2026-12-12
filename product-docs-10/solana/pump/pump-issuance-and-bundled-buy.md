---
description: "Pump.fun’da token oluşturun; oluşturan cüzdanın ilk alımı ile içe aktarılan cüzdanların alımlarını aynı Jito Bundle’a koyun."
---

# PUMP token çıkarma ve toplu alım (bundled buy) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/bundle)** <!-- tool-cta -->

“Pump lansmanı ve alım”ı açtığınızda token bilgilerini doldurup logo yükleyebilir; pump.fun tokenını oluşturduğunuz Jito Bundle’ın içinde oluşturan cüzdanın ilk alımını ve (isteğe bağlı olarak) birden fazla içe aktarılan cüzdanın alımını tamamlayabilirsiniz. Paket atomik yürütülür: ya tamamı başarılı olur ya da tamamı başarısız. Cüzdan bağlı değilken sayfanın altındaki işlem düğmesi **Connect** olarak görünür; “Hemen oluştur” ve bahşiş kademeleri ancak bağlandıktan sonra çıkar.

## Video rehberi

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)). Üst çubuktaki ağın **Solana Mainnet** olduğundan emin olun.
2. Oluşturan cüzdanda yeterli SOL bulunmalı: oluşturan cüzdanın “Alım miktarı” ilk alımı, platform hizmet ücreti, Jito bahşişi (bağlandıktan sonra ayarlanır), ağ ücreti ve isteğe bağlı “token sözleşmesini önceden oluştur” (0.08 SOL) için.
3. Token adı, sembolü, açıklaması ve logosu (256×256 önerilir, png / jpg / jpeg / gif).
4. “İçe aktarılan hesaplarla öncelikli token alımı”nı açacaksanız içe aktarılacak cüzdanları ve her biri için alım tutarlarını hazırlayın; özel anahtarları sohbetlerde veya belgelerde yapıştırmayın.
5. **Ücretler (sayfada o anda görünen değer geçerlidir)**: ihraç bölümünde her adres için **0.02 SOL** yazıyor ve hizmet ücretini oluşturan cüzdan ödüyor. Aynı sayfadaki kılavuz ayrıca şunu yazıyor: VIP 0.001; “lansman ve taşıma alımı” açıldığında tek fiyat 0.1 SOL olur. Kılavuzdaki “tek seferde adres üst sınırı” Pump için en fazla 16 içe aktarılan adres, LetsBonk için 12 derken formun ihraç bölümü “en fazla 12 adres desteklenir” diyor — ikisi çeliştiğinde, işlemi yaptığınız anda sayfada görünen değer geçerlidir.

## Adımlar

### 1. Pump lansman ve alım sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

Sayfa başlığı “Pump lansmanı ve alım”. Sağ üstteki **Connect** ile cüzdanı bağlayın ve ağın **Solana Mainnet** olduğunu doğrulayın. Dil değiştirici o anda Çince olarak görünür.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Pump lansman ve alım sayfası, bağlantı yokken tam sayfa"><figcaption><p>Bağlantı yokken tam sayfa: token bilgileri, token simgesi, işlev seçenekleri, diğer cüzdanların alım parametreleri, token sözleşmesi ve ihraç bölümü görünür; ihraç düğmesi Connect</p></figcaption></figure>

### 2. Token bilgilerini girip toplama para birimini seçin

“Token bilgileri”nde şunları doldurun:

* **Token adı**
* **Token sembolü**
* **Alım miktarı (SOL)**: Bu, oluşturan cüzdanın lansman işlemindeki ilk alım tutarıdır. Sayfadaki açıklama: pump’ta oluşturulan tokenların tamamı likiditeye eklenir, tokenın küçük bir bölümünü öncelikli olarak alabilirsiniz; tokenı oluşturan cüzdanda yeterli bakiye olduğundan emin olun.
* **Açıklama**
* **Toplama para birimi**: SOL veya USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Token bilgileri alanları"><figcaption><p>Token adı, sembolü ve alım miktarını doldurup toplama para birimi olarak SOL veya USDC seçin</p></figcaption></figure>

### 3. Token simgesini yükleyin

“Token simgesi” alanına logoyu sürükleyin veya tıklayarak yükleyin. Önerilen boyut 256×256 piksel; png, jpg, jpeg, gif desteklenir. Yüklenemiyorsa ağınızı değiştirmeyi deneyin.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Token simgesi yükleme alanı, boş durum"><figcaption><p>Token simgesi yükleme alanı: sürükleyin veya tıklayıp yükleyin, 256×256 önerilir</p></figcaption></figure>

### 4. İhtiyaca göre işlev seçeneklerini açın

“İşlev seçenekleri”nde şunlar açılıp kapatılabilir (varsayılan kapalı):

* **İletişim bilgileri ekle (isteğe bağlı)**
* **Kaos modu**
* **Sahip ödülleri**
* **Lansman ve taşıma alımı**

İlk kullanımda son üçünü kapalı tutup ücretleri ve ilk alım koşullarını anladıktan sonra açmanızı öneririz. “İletişim bilgileri ekle”yi açtığınızda resmi site, Telegram, Twitter gibi boş alanları doldurabilirsiniz.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="İşlev seçenekleri anahtarları kapalı"><figcaption><p>İşlev seçenekleri: iletişim bilgileri ekle, kaos modu, sahip ödülleri, lansman ve taşıma alımı</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="İletişim bilgileri açıldığında boş alanlar"><figcaption><p>“İletişim bilgileri ekle”yi açtığınızda resmi site, Telegram ve Twitter doldurulabilir (isteğe bağlı)</p></figcaption></figure>

### 5. (İsteğe bağlı) İçe aktarılan hesaplarla öncelikli token alımı

“Diğer cüzdanların alım parametreleri” bölümünde “İçe aktarılan hesaplarla öncelikli token alımı”nı açın, sayfadaki yönlendirmeyi izleyerek içe aktarılacak cüzdanları ekleyin ve her birinin alım tutarını girin. Hizmet ücretini oluşturan cüzdan öder.

{% hint style="warning" %}
İçe aktarılan özel anahtarlar yalnızca tarayıcıda yerel imzalama için kullanılır. Özel anahtarları kimseye göndermeyin, rehber ekran görüntülerinde veya sohbetlerde paylaşmayın. Her içe aktarılan cüzdanın alım tutarı bakiyenin tamamını kaplamamalı, ağ ücreti için pay bırakılmalıdır.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="İçe aktarılan hesaplarla öncelikli token alımı anahtarı kapalı"><figcaption><p>“İçe aktarılan hesaplarla öncelikli token alımı” kapalıyken parametre alanı; gerektiğinde açıp sayfadaki yönlendirmeyi izleyerek içe aktarın</p></figcaption></figure>

### 6. Ücretleri ve token sözleşmesi seçeneğini kontrol edin, bağlandıktan sonra oluşturun

“Token sözleşmesi” alanında “token sözleşmesini önceden oluştur (0.08 SOL)” seçilebilir. İhraç bölümü şunu yazar: en fazla 12 adres desteklenir, tüm hizmet ücretlerini oluşturan cüzdan öder; ücret adres başına 0.02 SOL.

Bağlantı yokken ihraç düğmesi **Connect** olur. Cüzdanı bağladıktan sonra sayfadaki “nasıl yapılır” bölümüne göre bahşiş kademesini seçin (kılavuzdaki örnek: 0.0001 / 0.0003 / 0.0008 veya özel), tüm ayarları kontrol edip “Hemen oluştur”a tıklayın ve imzayı cüzdanda onaylayın. Sonuç penceresinde sözleşme adresi vb. bilgiler görünür (bu rehber imzalanmış sonuca ait ekran görüntüsü içermez).

Aynı sayfadaki kılavuzda yazan adres üst sınırı ile formdaki “en fazla 12 adres” farklı olabilir; göndermeden önce sayfada yazan metin geçerlidir.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="İhraç bölümü ücretleri ve sayfa içi kılavuz"><figcaption><p>İhraç bölümündeki ücret açıklaması ve aynı sayfadaki “pump.fun’da toplu alım nasıl yapılır” kılavuzundaki adres üst sınırı ile hizmet ücreti açıklaması</p></figcaption></figure>

## Sonuç ve önemli notlar

* Oluşturma ve alım tek bir Jito Bundle olarak gönderilir: paket ya tümüyle başarılı olur ya da tümüyle başarısız. Kılavuza göre zincire yazılmadığında oluşturma, alım, hizmet ücreti ve bahşiş doğmaz.
* Sonuçtaki token sözleşme adresini kaydedin; Solscan veya Pump.fun üzerinde kontrol edebilirsiniz.
* Bir kez oluşturulduktan sonra vazgeçilen veya sabitlenen meta verileri (ad, sembol vb.) değiştirmek çok zordur; göndermeden önce bir kez daha kontrol edin.
* “Kaos modu”, “sahip ödülleri” ve “lansman ve taşıma alımı” ücretleri ve ilk alım koşullarını değiştirir; açmadan önce sayfadaki açıklamayı okuyun.

## Sıkça sorulan sorular (SSS)

### Q: Diğer cüzdanlar aynı anda mı alım yapıyor?

**A:** Evet. Token oluşturma, oluşturan cüzdanın ilk alımı, hizmet ücreti ve bahşiş aynı bundle’da gönderilir; içe aktarılan cüzdanların alım emirleri hemen ardından gruplanır. Sayfadaki açıklamaya göre bundle aynı anda birden fazla Jito block engine’e gönderilir.

### Q: Bir lansmanda en fazla kaç adres yer alabilir?

**A:** Formun ihraç bölümünde “en fazla 12 adres desteklenir” yazıyor. Aynı sayfadaki kılavuz Pump için en fazla 16 içe aktarılan adres, LetsBonk için 12 diyor. İşlemi yaptığınız anda sayfada görünen değer geçerlidir; gördüğünüz üst sınırı aşmayın.

### Q: Hizmet ücreti nasıl hesaplanır, kim öder?

**A:** İhraç bölümü adres başına 0.02 SOL gösterir ve bunu oluşturan cüzdan öder. Aynı sayfadaki SSS ayrıca VIP 0.001 yazıyor; “lansman ve taşıma alımı” açıldığında tek fiyat 0.1 SOL olur; sözleşmeyi önceden oluşturmak ayrıca 0.08 SOL tutar.

### Q: Oluşturma sırasındaki “Alım miktarı” nedir?

**A:** Oluşturan cüzdanın ilk alım tutarıdır. Oluşturan cüzdanın bakiyesi ilk alımı, hizmet ücretini, Jito bahşişini ve ağ ücretini karşılamalıdır.

### Q: Paket başarısız olursa ücret kesilir mi?

**A:** Sayfadaki kılavuza göre bundle atomik yürütülür: zincire yazılmadığında oluşturma, alım, hizmet ücreti ve bahşiş doğmaz.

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
