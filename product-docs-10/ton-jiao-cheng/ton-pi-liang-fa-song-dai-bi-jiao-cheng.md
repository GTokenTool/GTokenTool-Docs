---
description: "TON’da toplu transferin eksiksiz adımları"
---

# TON toplu token gönderimi rehberi

**[Aracı aç](https://ton.gtokentool.com/send)** <!-- tool-cta -->

Toplu gönderim aracıyla tek seferde birden fazla adrese TON ana parası veya Jetton tokenı gönderirsiniz. Token adresini girin, alıcı listesini yapıştırın veya yükleyin, önizlemeyi kontrol edip her partiyi cüzdanda imzalayın. Parti başına en fazla 100 adres, platform hizmet ücreti 0.02 TON/adres, zincir üstü gas ayrıca ödenir.

## Video rehberi

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Önkoşullar

1. Tonkeeper cüzdanı ([Tonkeeper cüzdan kurulumu rehberi](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. TON gönderirken transfer tutarını ve gas’ı hazırlayın; Jetton gönderirken sayfadaki ipuçlarına göre gas ayırın, kullanılmayan kısım otomatik iade edilir.
3. Alıcı listesi: adres ve tutar olmak üzere iki sütun; doğrudan yapıştırma, CSV, TXT ve XLSX desteklenir, "Şablonu indir"e de tıklayabilirsiniz.
4. Parti başına en fazla 100 adres, platform hizmet ücreti 0.02 TON/adres.
5. Varsayılan olarak TON ana ağı kullanılır; test ağı için adresin sonuna `?testnet` ekleyin.

## Adımlar

### 1. Cüzdanı bağlayın

Toplu gönderim sayfasını açın [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), sağ üstteki "Cüzdanı bağla"ya tıklayın, Tonkeeper’ı seçip bağlantıyı onaylayın.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Sağ üstteki "Cüzdanı bağla" düğmesine tıklayın</p></figcaption></figure>

### 2. Gönderim türünü seçin

* **TON ana parası** göndermek için: Token adresini boş bırakın.
* **Diğer tokenları (Jetton)** göndermek için: Tokenın ana sözleşme adresini girin; sayfa adı, kısaltmayı ve ondalığı otomatik okur.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Token adresi boş bırakılırsa TON ana parası gönderilir</p></figcaption></figure>

### 3. Alıcı adreslerini girin

Üç yöntemden birini kullanabilirsiniz:

* **Doğrudan yapıştırma:** Her satıra bir adres; virgül veya boşlukla ayırma da desteklenir.
* **Liste yükleme:** CSV / TXT / XLSX desteklenir; "adres, tutar" olmak üzere iki sütun, "Şablonu indir"e tıklayabilirsiniz.
* **Önce adres, sonra tutar:** Adres sayısı fazlaysa önce yalnızca adresleri girin, ardından sağdaki "Tek tutar" ile hepsini tek seferde tamamlayın.

Parti başına en fazla 100 adres; fazlası otomatik olarak partilere bölünür.

### 4. Tutarları girin

Adresler ve tutarlar satır satır eşleşmeli, sayıları aynı olmalıdır:

* **Tek tutar:** Partinin tamamına aynı değeri gönderir; girdikten sonra "Tümüne uygula"ya tıklayın.
* **Aralıkta rastgele:** En küçük ve en büyük değeri girin, her adres için rastgele tutar üretilir.

İki sütunun üstünde geçerli satır sayısı gösterilir; biçimi hatalı adresler ve tutarı boş satırlar kırmızı işaretlenir, düzeltip devam edin.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Adresler ve tutarlar satır satır eşleşir; altta eşleşme önizlemesi görünür</p></figcaption></figure>

### 5. Önizlemeyi kontrol edin ve gönderin

"Eşleşme önizlemesi" adresi, tutarı ve durumu satır satır listeler. İmzalamadan önce şunları kontrol edin:

* Geçerli adres sayısı ve toplam tutar doğru mu;
* Hizmet ücreti adres sayısıyla uyuşuyor mu (0.02 TON/adres).

Onayladıktan sonra "Gönder"e tıklayın ve cüzdanda partileri tek tek onaylayın:

* TON gönderimi: Parti başına tek onay, doğrudan gönderilir.
* Jetton gönderimi: Parti başına iki onay; önce toplu sözleşmeye bu partinin kotasını kullanma yetkisi verilir, sonra dağıtım başlatılır.

Toplu sözleşme gas ayırır; kullanılmayan kısım otomatik iade edilir.

### 6. Ücretler

* **Platform hizmet ücreti:** 0.02 TON/adres.
* **Zincir üstü gas:** Cüzdan onay ekranında görünen tutar geçerlidir.
* **Örnek:** 100 adres = 2 TON hizmet ücreti (gas hariç); otomatik olarak tek partide gönderilir.

## Sonuç ve önemli notlar

* Her parti cüzdanda onaylandıktan sonra sayfa sonuçları parti bazında gösterir; TON blok gezgininde işlem hash’i veya alıcı adresiyle kontrol edebilirsiniz.
* 100 adresi aşan listeler otomatik partilere bölünür ve her parti için bir onay istenir; Jetton gönderiminde parti başına yetki ve gönderim olmak üzere iki onay gerekir.
* Hizmet ücreti gerçek adres sayısına göre hesaplanır, adres başına 0.02 TON’dur; toplu sözleşmenin ayırdığı kullanılmayan gas otomatik iade edilir.
* Adresler ve tutarlar satır satır eşleşmelidir; sayısı uyuşmayan veya biçimi hatalı satırlar kırmızı işaretlenir, bunları düzeltmeden göndermeyin.

## Sıkça sorulan sorular

### S: TON ve Jetton toplu gönderiminin akışı aynı mı?

**C:** Liste ve önizleme aynıdır, ancak Jetton’da önce toplu sözleşmeye bu partinin kotasını kullanma yetkisi verilir, sonra dağıtım başlatılır; bu yüzden parti başına iki onay gerekir. TON doğrudan gönderilir, tek onay yeterlidir.

### S: Liste 100 adresi geçerse ne olur?

**C:** Araç listeyi otomatik olarak 100 adreslik partilere böler ve her parti için imza ister. Hizmet ücreti gerçek adres sayısına göre hesaplanır, adres başına 0.02 TON’dur.

### S: Cüzdanda görünen tutar neden hizmet ücretinden yüksek?

**C:** Cüzdan onay tutarına zincir üstü gas ve toplu sözleşmenin ihtiyaç duyduğu rezerv bakiye de dahildir. Platform hizmet ücreti bunun yalnızca bir parçasıdır; kullanılmayan gas genellikle otomatik iade edilir.

### S: Jetton gönderiminde neden iki onay gerekiyor?

**C:** İlkinde toplu sözleşmeye bu partinin token kotasını kullanma yetkisi verilir, ikincisinde tokenlar listeye göre adreslere dağıtılır. Gönderim ancak iki onaydan sonra tamamlanır.

## GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bakın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu bildirimi önceden haber vermeksizin, herhangi bir zamanda ve herhangi bir gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir dijital varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Dijital varlıkların fiyatları yüksek dalgalanma gösterir; dijital varlık alıp satmak ciddi risk taşır. **Dikkatli yatırım yapın.**
