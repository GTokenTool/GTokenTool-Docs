---
description: "Piyasa değeri botu: kendi toplu cüzdanlarınızla hacim üretin, alın, satın, düşükten alıp yüksekten satın; birden fazla EVM ağını destekler"
---

# Piyasa değeri botu

**[Aracı aç](https://www.gtokentool.com/tr/bot/robot?chainId=56)** <!-- tool-cta -->

Piyasa değeri botu, oluşturduğunuz veya içe aktardığınız bir grup cüzdanla kendi tokenınızı alıp satar: işlem hacmi ve holder hareketliliği kiralanmış cüzdanlardan değil, sizin kontrol ettiğiniz cüzdanlardan gelir. Stratejiler arasında alım, satım, hacim üretme ve düşükten alıp yüksekten satma (sandviç saldırısına karşı hacim üretme dahil) yer alır. Tutar aralığı, aralık süresi ve kayma (slippage) ayarlanabilir; her işlem çalıştırma günlüğüne yazılır.

## Video rehberi

{% embed url="https://youtu.be/wogKatGN3Ls" %}

Bot kendi tarayıcı sekmenizde çalışır, sunucuya yüklenmez. Ağ, sayfanın üst kısmındaki ağ menüsünü takip eder; ana sitenin desteklediği tüm EVM ağlarında kullanılabilir.

## Önkoşullar

1. Bir tarayıcı cüzdanı: MetaMask veya herhangi bir EVM cüzdanı, sayfanın ana cüzdanını bağlamak için. Kurulum adımları: [MetaMask kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Çalıştırma cüzdanları: «Bot cüzdanları» bölümünde tek seferde bir grup oluşturun veya mevcut özel anahtarları içe aktarın. Özel anahtarlar yalnızca bu cihazdaki tarayıcıda saklanır, kilit açma yöntemi ayarlanabilir. Her cüzdana ayrı ayrı bakiye yükleyin: tek alım tutarı + biraz gas.
3. Ücret: işlem başına hizmet ücreti ağa göre değişir (BSC’de işlem başına 0.0001 BNB, Ethereum’da işlem başına 0.00003 ETH; sayfada gösterilen değer geçerlidir). Piyasa değeri aboneliği açıldıktan sonra platformun ortak düğümlerini kullanırken işlem başına ücret alınmaz. **Piyasa değeri aboneliği yalnızca BNB Chain’de açılabilir**, açıldıktan sonra diğer ağlarda da geçerlidir.
4. Tokenın havuzu açılmış olmalı: sözleşme adresini girdiğinizde panel hacim üretilebilecek havuzları otomatik listeler (havuz türü, fiyatlandırma coini, ücret kademesi).

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

[Piyasa değeri botu](https://www.gtokentool.com/bot/robot?chainId=56) sayfasını açın, üstteki ağ menüsünden ağı seçin, sağ üstteki «Cüzdanı bağla»ya tıklayın ve **Injected** seçeneğini seçin (MetaMask gibi tarayıcı eklentisi cüzdanları).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. Token adresini girip havuzu seçin

«1 · İşlem varlığı» bölümüne token sözleşme adresini yapıştırın; panel işlem yapılabilecek havuzları otomatik okur. Düğüm varsayılan olarak platform düğümüdür (aboneler ortak düğümü ücretsiz kullanır). Havuz için «Likiditeye göre otomatik» veya «Elle belirle» seçilebilir.

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Token adresini girin, düğümü ve havuzu seçin</p></figcaption></figure>

### 3. Stratejiyi seçin ve parametreleri ayarlayın

«2 · Çalıştırma stratejisi» bölümünde bir strateji seçin: alım, satım, hacim üretme, düşükten alıp yüksekten satma veya sandviç saldırısına karşı hacim üretme. Ardından işlem başına tutar aralığını, partiler arası bekleme süresini ve kaymayı ayarlayın; «Gelişmiş ayarlar» bölümünde hedef fiyat ve cüzdan dağılımı yapılandırılabilir.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Stratejiyi seçin, tutar, aralık ve kaymayı ayarlayın</p></figcaption></figure>

### 4. Cüzdanları hazırlayın ve çalıştırmaya başlayın

«3 · Çalıştırma» bölümünde «Cüzdanları yönet»e tıklayıp çalıştırma cüzdanlarını oluşturun veya içe aktarın. Önce «Cüzdan hazırlığı»nı yapın (her cüzdana gas ve alım tutarı ekleyin), sonra «Önceden onayla»ya tıklayın.

Çalıştırma biçimi olarak «Güvenli» veya «Hızlı»yı seçin ve tur başına cüzdan sayısını belirleyin. İlk çalıştırmada tur başına 1 cüzdan ve küçük tutarla deneme yapmanız, günlükteki işlemlerin ve hata nedenlerinin normal olduğunu doğruladıktan sonra artırmanız önerilir.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Bot cüzdanları: toplu cüzdan oluşturun veya içe aktarın</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Çalıştırma biçimini ve tur başına cüzdan sayısını ayarlayıp başlatın</p></figcaption></figure>

### 5. Çalıştırma kayıtlarını görün ve durdurun

Çalıştırma günlüğü her tur ve her işlem için satır gösterir; işlem hash’ine tıklayıp blok gezgininde açabilirsiniz. Sayfa değiştirmek botu durdurmaz; yalnızca sayfayı kapatmak veya yenilemek durdurur. Durdurduktan sonra aynı sayfada tokenları ve yerel coini tek bir adreste toplayın.

## Sonuç ve önemli notlar

* Her turdaki «al + sat» işleminin sabit maliyeti şudur: alım vergisi + satım vergisi + havuz işlem ücreti × 2 + fiyat etkisi × 2 + gas × 2. Vergisiz havuzda bu oran yaklaşık %0.6–%1; %5/%5 vergili bir tokenda tek gidiş-dönüş %10’u aşar.
* Çok hızlı hacim üretmek sandviç botlarının hedefi olmayı kolaylaştırır; önce tur başına 1 cüzdanla çalışıp aralığı makul ölçüde uzatmanız önerilir.
* Özel anahtarlar yalnızca bu cihazdaki tarayıcıda durur; dışa aktardığınız dosyayı kendiniz koruyun, eline geçen kişi içindeki tokenları alabilir.
* Bot sekmeyle birlikte çalışır; sayfayı kapatmak veya yenilemek sürmekte olan görevi durdurur.
* Piyasa değeri aboneliği yalnızca BNB Chain’de açılabilir; açıldıktan sonra diğer ağlardaki bot da ortak düğümleri kullanır ve işlem başına ücret ödemez.

## Sıkça sorulan sorular (SSS)

### S: Kullanmak için abonelik şart mı?

**C:** Abonelik olmadan da çalışır, ancak kota daha düşük ve işlem başına hizmet ücreti daha yüksektir; abonelikle ortak düğümlerde işlem başına ücret alınmaz. Abonelik yalnızca BNB Chain’de açılır ve açıldıktan sonra tüm ağlarda geçerlidir.

### S: Cüzdan özel anahtarları nerede saklanıyor?

**C:** Oluşturduğunuz cüzdanlar tarayıcınızda saklanır, sayfa yenilense de kaybolmaz ve istediğiniz zaman dışa aktarabilirsiniz; kilit açma yöntemi ayarlayıp şifreli saklayabilirsiniz.

### S: Hangi ağlar destekleniyor?

**C:** Üstteki ağ menüsünü takip eder; ana sitenin desteklediği EVM ağlarının tamamı (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood vb.) kullanılabilir.

### S: Neden sandviç saldırısına uğruyorum?

**C:** Sandviç saldırısı, birinin alım emrinizi görüp sizin önünüze ve arkanıza birer işlem koyarak fiyat farkını almasıdır. «Sandviç saldırısına karşı hacim üretme» stratejisini seçebilir veya aralığı uzatıp tur başına cüzdan sayısını azaltabilirsiniz.

### S: Hacim üretmenin maliyeti ne kadar?

**C:** Tur başına alım-satımın sabit maliyeti yukarıdaki «Sonuç ve önemli notlar» bölümünde yazıyor; hacim üretmenin amacı kâr etmek değil, kaçınılmaz kaybı en aza indirmektir.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**

