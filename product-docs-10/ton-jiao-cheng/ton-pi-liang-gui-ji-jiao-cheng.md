---
description: "Birden fazla TON cüzdanındaki TON veya Jetton’ı tek bir adreste toplayın."
---

# TON toplu toplama rehberi

**[Aracı aç](https://ton.gtokentool.com/collection)** <!-- tool-cta -->

Toplu toplama aracı, birden fazla cüzdandaki TON veya Jetton’ı aynı alıcı adresine aktarmak için kullanılır: kaynak cüzdanların kurtarma ifadelerini veya özel anahtarlarını yapıştırırsınız, toplama hedefini ve tutarı belirlersiniz, araç her cüzdanda yerel olarak imzalayıp gönderir. Yan cüzdanlardaki bakiyeyi ana cüzdanda toplamak için uygundur.

Tek sayfada en fazla **200** cüzdan işlenir; başarıyla toplanan her cüzdan için **0.02 TON** platform hizmet ücreti alınır, ağ ücreti bütçesi cüzdan başına yaklaşık **0.001 TON**'dur. Özel anahtarlar yalnızca geçerli sayfanın belleğinde yerel imza için kullanılır, yüklenmez.

## Önkoşullar

1. Varlıkları alacak bir TON adresi.
2. Kaynak cüzdanların kurtarma ifadeleri veya özel anahtarları, her satıra bir tane; yalnızca toplama için ayrılmış geçici cüzdanlar kullanmanız, ana cüzdanın özel anahtarını yapıştırmamanız önerilir.
3. Her kaynak cüzdanda ağ ücretini ödeyecek biraz TON bırakın; TON toplarken araç otomatik olarak az miktarda gas ayırır.
4. Jetton toplarken tokenın ana sözleşme adresini hazırlayın; TON toplarken bu alanı boş bırakın.

## Adımlar

### 1. Toplu toplama sayfasını açın

Sayfayı açın: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

Toplu toplama ana cüzdanı bağlamanızı gerektirmez: Varlıklar aşağıda yapıştırdığınız cüzdanlardan gelir, hedef adres ayrıca girilir.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Toplama ayarları"><figcaption><p>Toplama ayarları girişi</p></figcaption></figure>

### 2. Toplama hedefini ayarlayın

* **Token sözleşme adresi**: Boş bırakılırsa TON toplanır; Jetton ana sözleşme adresi girilirse o token toplanır.
* **Toplama adresi**: Varlıkları alacak adresi girin; seçilen tüm kaynak cüzdanlar bu adrese aktarır.
* **Cüzdan başına tutar**: Boş bırakılırsa ilgili varlığın **tüm bakiyesi** toplanır; sabit bir tutar da girebilirsiniz.
* **Toplanacak varlık**: Sayfa, seçimin TON mu yoksa bir Jetton mı olduğunu ve tahmini hizmet ücretini gösterir.

TON toplarken platform hizmet ücreti ve ağ gas’ı kaynak cüzdanlardan düşülür; tamamı toplanırken son işlem kalan bakiyeyi de alır, bu nedenle kaynak cüzdanların son bakiyesi 0 olur.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Toplama hedefini ayarlama"><figcaption><p>Kırmızı kutu: toplama adresini girin</p></figcaption></figure>

### 3. Kaynak cüzdanları içe aktarın

"Kaynak cüzdanları içe aktar" alanına kurtarma ifadelerini veya özel anahtarları her satıra bir tane olacak şekilde yapıştırın. Anahtarlar yalnızca geçerli sayfanın belleğinde tutulur, yerel imza için kullanılır; yüklenmez, diske yazılmaz, hiçbir sunucuya gönderilmez.

İçe aktarmadan sonra sayfa "N cüzdan tanındı" ve "N cüzdanda çalıştırılabilir" bilgisini gösterir, ayrıca adresleri, cüzdan sürümlerini ve bakiyeleri tek tek listeler. Ekran görüntüsünde yalnızca tanıma sonucu ve cüzdan listesi alınmıştır, kurtarma ifadeleri gösterilmez.

Yeni oluşturulmuş cüzdanlar "etkin değil" olarak görünebilir: İlk toplamada cüzdan otomatik olarak dağıtılır ve etkinleştirilir; cüzdanda ilk dağıtım ve gas için yeterli TON bulunmalıdır, sayfa minimum bakiyeyi bildirir.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Kaynak cüzdanları içe aktarma"><figcaption><p>Kırmızı kutu: tanınan / çalıştırılabilir sayısı; altta cüzdan listesi</p></figcaption></figure>

### 4. Ücretleri kontrol edin ve toplamayı başlatın

* **Hizmet ücreti**: Başarıyla toplanan cüzdan başına 0.02 TON;
* **Ağ ücreti bütçesi**: Cüzdan başına yaklaşık 0.001 TON;
* Hizmet ücreti yalnızca başarıyla toplanan cüzdanlar için alınır; hatalı adreslerden ücret kesilmez.

Hedef adresi, çalıştırılabilir cüzdan sayısını ve toplam hizmet ücretini kontrol ettikten sonra "Toplamayı başlat"a tıklayın. Araç cüzdanları tek tek imzalayıp gönderir; işlem bittiğinde sayfa her cüzdanın sonucunu gösterir.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Toplamayı başlatma"><figcaption><p>Kırmızı kutu: yukarıdaki ücretleri kontrol edip "Toplamayı başlat"a tıklayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfa başarı gösteriyorsa ve hedef adresin bakiyesi artmışsa o cüzdanın toplaması tamamlanmıştır.
* Tek sayfada en fazla 200 cüzdan işlenir; fazlası için partiler halinde çalışın.
* Başarıyla toplanan her cüzdan için 0.02 TON hizmet ücreti alınır, ağ gas’ı ayrıca hesaplanır; başarısız cüzdanlardan hizmet ücreti alınmaz.
* TON’un tamamı toplandığında kaynak cüzdanın bakiyesi 0 olur; biraz gas bırakmak istiyorsanız "Cüzdan başına tutar" alanına sabit bir değer girin.
* Özel anahtarlar yalnızca yerel olarak kullanılır, ancak yine de toplama için ayrılmış geçici cüzdanlarla çalışmanız ve önce az sayıda cüzdanla denemeniz önerilir.

## Sıkça sorulan sorular

### S: Özel anahtarlar yükleniyor mu?

**C:** Hayır. Anahtarlar yalnızca geçerli sayfanın belleğinde tutulur ve yerel imza için kullanılır; yüklenmez, diske yazılmaz, sunucuya gönderilmez.

### S: Bazı cüzdanlar neden toplanamıyor?

**C:** Yaygın nedenler: bakiyenin hizmet ücreti ve gas’ı karşılamaması, adres veya anahtar biçiminin hatalı olması, ağ tıkanıklığı. Önce hatalı adresleri düzeltin, sonra yeniden çalıştırın.

### S: 0.02 TON ne için ödeniyor?

**C:** Başarıyla toplanan her cüzdan için alınan platform hizmet ücretidir; ağ gas’ı ayrıca hesaplanır. Başarısız cüzdanlardan hizmet ücreti alınmaz.

### S: Kaynak cüzdanda biraz bakiye bırakabilir miyim?

**C:** Evet. "Cüzdan başına tutar" alanına sabit bir değer girin; araç yalnızca bu tutarı aktarır, kalan bakiye kaynak cüzdanda kalır.

### S: Jetton toplarken TON da aktarılır mı?

**C:** TON varlıkları aktarılmaz, ancak her kaynak cüzdanda ağ gas’ını ödeyecek TON bulunması gerekir.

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
