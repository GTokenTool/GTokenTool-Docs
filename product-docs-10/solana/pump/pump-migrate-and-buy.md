---
description: "pump.fun birleşik eğrisinde önce alım yapın, ardından PumpSwap’a taşıyın ve yeni havuzdan aynı Jito Bundle içinde alıma devam edin."
---

# Pump taşıma ve alım rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/pumpMigrationAndBuy)** <!-- tool-cta -->

“Pump taşıma ve alım”, tamamlanmış pump.fun birleşik eğrisinde önce alım yapar, ardından PumpSwap’a taşımayı tetikler ve aynı Jito Bundle içinde yeni havuzdan alıma devam eder. İç piyasa ve dış piyasa iki ayrı cüzdan tablosudur. Sarı uyarı adres üst sınırını ve ödemeyi yapan tarafı yazıyor. Bağlantı yokken ana işlem **Connect**’tir; “simülasyon sonucu” ve “toplu alım” düğmeleri görünmez (bu metinler sarı şeritte ve kılavuzda geçer). Sayfanın altında ücret **0.005 SOL** (birim fiyat); kılavuz hizmet ücretinin tüm cüzdan sayısına göre hesaplandığını ve ilk dış piyasa cüzdanı tarafından tek seferde ödendiğini yazıyor. Boş formda DEX / PumpFun seçicisi yoktur.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Birleşik eğride olan ve taşınmaya hazır tokenın sözleşme adresi.
3. İç piyasa ve dış piyasa alım cüzdanları ile her birinin alım tutarı; ilk dış piyasa cüzdanı Jito bahşişini ve hizmet ücretini ödeyebilmeli ve taşımayı imzalayarak başlatabilmelidir.
4. **Ücretler ve üst sınırlar**:
   * Sarı şerit metni: iç piyasada en fazla **12** cüzdan; dış piyasa üst sınırı iç piyasa sayısına göre azalır (iç piyasa 1–4 / 5–8 / 9–12 cüzdanken sırasıyla **6 / 4 / 2**). Jito bahşişi ve **cüzdan başına 0.005 SOL** hizmet ücreti **ilk dış piyasa cüzdanı** tarafından ödenir; her cüzdan yine kendi alım tutarını ve ağ ücretini hazırlamalıdır.
   * Kılavuz metni: hizmet ücreti **0.005 SOL × toplam cüzdan sayısı (iç + dış piyasa, VIP 0.001)**; ilk dış piyasa cüzdanı tarafından taşıma işleminde tek seferde ödenir; sayfanın altındaki Fee birim fiyatı gösterir.
   * Bahşiş kademeleri **0.0001 / 0.0003 / 0.0008** SOL.

## Adımlar

### 1. Pump taşıma ve alım sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

Sayfa başlığı “Pump taşıma ve alım”. Bağlantı yokken **Connect** görünür.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Taşıma ve alım, bağlantı yokken tam sayfa"><figcaption><p>Bağlantı yokken tam sayfa: alınacak token, iç/dış piyasa cüzdanları, hızlandırma bahşişi ve sarı şerit açıklaması; ana işlem Connect</p></figcaption></figure>

### 2. Alınacak tokenı girin

“01 Alınacak token” bölümünde token adresini girin. Bu sayfanın boş formunda DEX / PumpFun seçicisi yoktur (araç Pump’a yöneliktir).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Alınacak token boş giriş"><figcaption><p>Taşınıp alınacak tokenı girin; DEX açılır listesi yok</p></figcaption></figure>

### 3. İç piyasa alım cüzdanlarını yapılandırın

“02 İç piyasa alım cüzdanı ayarları”nda “Cüzdanı içe aktar”a tıklayın ve alım miktarını girin. Boş durum: henüz içe aktarılmış cüzdan yok, eklemek için “Cüzdanı içe aktar”a tıklayın. Yenileme, tümünü sil, transfer ve topla da kullanılabilir.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="İç piyasa alım cüzdanı boş tablosu"><figcaption><p>İç piyasa cüzdan listesi boşken cüzdanları içe aktarıp alım miktarını girin; üst sınır için sarı şeride bakın</p></figcaption></figure>

### 4. Dış piyasa alım cüzdanlarını yapılandırın

“03 Dış piyasa alım cüzdanı ayarları”nda aynı şekilde cüzdanları içe aktarın ve alım miktarını girin. İlk dış piyasa cüzdanı hizmet ücretini ve Jito bahşişini ödeyecek, taşımayı imzalayarak başlatacaktır.

{% hint style="warning" %}
İlk dış piyasa cüzdanında yeterli SOL olduğundan emin olun. Özel anahtarları yalnızca resmi sayfada içe aktarın, başkalarına göndermeyin.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Dış piyasa alım cüzdanı boş tablo"><figcaption><p>Dış piyasa cüzdan listesi; ilk dış piyasa cüzdanı hizmet ücretini ve bahşişi üstlenip taşımayı başlatır</p></figcaption></figure>

### 5. Sarı şeridi okuyun, bahşişi ayarlayın

“04 Hızlandırma bahşişi”nde kademe seçin. Sarı açıklamayı eksiksiz okuyun (alıntı ana noktalar): iç piyasa alımı, taşıma ve dış piyasa alımı aynı Jito Bundle’a imzalanır ve bu sırayla yürütülür; paket ya birlikte zincire yazılır ya da birlikte başarısız olur; iç piyasada en fazla 12; dış piyasada iç piyasa sayısına göre 6/4/2; Jito bahşişi ve cüzdan başına 0.005 SOL hizmet ücreti ilk dış piyasa cüzdanı tarafından ödenir; “simülasyon sonucu” yalnızca paketin tamamını simüle eder, işlemi yayınlamaz.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Hızlandırma bahşişi ve sarı açıklama"><figcaption><p>Bahşiş kademeleri ile sarı renkli adres üst sınırı ve ödeyen taraf açıklaması</p></figcaption></figure>

### 6. Bağlandıktan sonra simüle edin ve toplu alım yapın

Bağlantı yokken formun ana işlemi tıklanmamış **Connect**’tir; “simülasyon sonucu” veya “toplu alım” görünmez. Kılavuzun “nasıl yapılır” bölümü şunu yazıyor: önce “simülasyon sonucu”na tıklayıp mainnet’te paketin tamamını simüle edin (yayınlanmaz), doğruladıktan sonra “toplu alım”a tıklayın. Cüzdanı bağladıktan sonra ekranda gerçekten görünen düğmelere göre ilerleyin ve cüzdanda onaylayın. Alttaki ücret **0.005 SOL** (birim fiyat) olarak görünür.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Bağlantı yokken Connect ve ücret"><figcaption><p>Bağlantı yokken yalnızca Connect ve 0.005 SOL ücret görünür; simülasyon/toplu alım düğmeleri bağlandıktan sonra sayfada göründüğü şekilde kullanılır</p></figcaption></figure>

## Sonuç ve önemli notlar

* İç piyasa alımı → taşıma → dış piyasa alımı aynı Bundle’da yürütülür; ya hepsi olur ya hiçbiri.
* Adres üst sınırı ve ödeyen taraf için sarı şerit geçerlidir; alttaki Fee birim fiyattır, toplamı kılavuzdaki formülle tahmin edin.
* Bağlantı yokken “simülasyon sonucu” ve “toplu alım” düğmeleri görünmez.
* Bu rehber imzalanmış veya gönderilmiş sonuçları göstermez.

## Sıkça sorulan sorular (SSS)

### Q: İç ve dış piyasada en fazla kaç cüzdan olabilir?

**A:** Sarı şerit: iç piyasada en fazla 12; dış piyasada iç piyasa 1–4 / 5–8 / 9–12 iken sırasıyla 6 / 4 / 2.

### Q: Hizmet ücretini kim öder, nasıl hesaplanır?

**A:** Sarı şerit: Jito bahşişi ve cüzdan başına 0.005 SOL hizmet ücreti ilk dış piyasa cüzdanı tarafından ödenir. Kılavuz: 0.005 SOL × toplam cüzdan sayısı (iç + dış, VIP 0.001), taşıma işleminde tek seferde ödenir; alttaki Fee birim fiyattır.

### Q: Neden “simülasyon sonucu”nu göremiyorum?

**A:** Cüzdan bağlı değilken form yalnızca Connect gösterir. Simülasyon ve toplu alım metinleri sarı şeritte ve kılavuzda geçer; bağlandıktan sonra sayfadaki gerçek düğmelere göre ilerleyin.

### Q: DEX seçimi var mı?

**A:** Boş formda DEX / PumpFun seçicisi yoktur.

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
