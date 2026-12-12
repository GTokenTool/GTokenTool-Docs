---
description: "Tarayıcıda yerel olarak toplu TON V4R2 cüzdan adresi ve özel anahtar üretin, ardından Excel’e aktarın."
---

# TON toplu cüzdan oluşturma rehberi

**[Aracı aç](https://ton.gtokentool.com/send?tab=2)** <!-- tool-cta -->

Toplu cüzdan oluşturma aracı, tek seferde birden fazla TON cüzdan adresi ve özel anahtarı üretmek için kullanılır: sayıyı girip "Cüzdan oluştur"a tıklarsınız, anahtar çifti tarayıcıda yerel olarak üretilir, ilerleme canlı gösterilir, istediğiniz an durdurabilirsiniz ve sonucu Excel olarak topluca aktarabilirsiniz. Toplu gönderim veya toplu toplama öncesinde yan cüzdan hazırlamak için uygundur.

Üretim sayısının 500 gibi bir üst sınırı yoktur; yeniden üretim, mevcut tabloyu yeni bir partiyle değiştirir, üzerine ekleme yapmaz. Yeni cüzdanların başlangıç bakiyesi 0 TON’dur; işlem başlatabilmek için önce TON aktarmanız gerekir.

## Önkoşullar

1. Özel anahtarın çevrimiçi ortamda açığa çıkma riskini azaltmak için önce ağ bağlantısını kesip sonra cüzdan üretmeniz önerilir.
2. Üretilecek sayıyı belirleyin; katı bir üst sınır yoktur, önce küçük bir partiyle denemeniz önerilir; birkaç bin cüzdanı birden fazla turda üretip her turu ayrı ayrı aktarabilirsiniz.
3. Çevrimdışı bir saklama yeri hazırlayın (USB bellek, çevrimdışı bilgisayar vb.); aktarılan Excel dosyası düz metindir.
4. Şunu unutmayın: Aktarılan dosya cüzdanın kontrolü demektir; dosyayı ele geçiren kişi bu adreslerdeki varlıkları kullanabilir.

## Adımlar

### 1. Toplu cüzdan oluşturma sayfasını açın

Sayfayı açın: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

Sayfa cüzdan bağlamanızı gerektirmez; sayıyı girip üretmeye başlarsınız.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Cüzdan oluşturucu"><figcaption><p>Cüzdan oluşturucu girişi</p></figcaption></figure>

### 2. Üretim sayısını girin

"Sayı gir" alanına üretilecek cüzdan sayısını yazın. 500 sınırı yoktur; sayı büyüdükçe üretim süresi uzar.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Üretim sayısını girin"><figcaption><p>Sayıyı giriş alanına yazın (kırmızı kutu)</p></figcaption></figure>

### 3. Cüzdan oluştur’a tıklayın

"Cüzdan oluştur"a tıkladıktan sonra sayfa "Oluşturuluyor x / toplam" bilgisini ve ilerleme çubuğunu gösterir; tablo her 25 cüzdanda bir güncellenir. Üretim sırasında istediğiniz an "Durdur"a tıklayabilirsiniz; o ana kadar üretilen cüzdanlar korunur.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Üretim ilerlemesi"><figcaption><p>Kırmızı kutu: ilerleme ve "Durdur" düğmesi; altta üretilen cüzdanlar</p></figcaption></figure>

Üretim tamamlandığında tablo her cüzdanın adresini ve özel anahtarını (kurtarma ifadesi) listeler; sıradaki adım Excel’e aktarmaktır.

### 4. Excel’e aktarın ve çevrimdışı saklayın

"Excel’e aktar"a tıklayın ve o anda üretilmiş cüzdanların tamamını aktarın. Aktarılan dosya adresleri ve özel anahtarları içerir, düz metin niteliğinde hassas bilgidir; çevrimdışı bir yerde saklayın, bulut sürücüde, sohbet geçmişinde veya herkese açık depoda tutmayın.

Yeni bir parti üretmeyi düşünüyorsanız önce mevcut partiyi aktarın; yeni parti tabloyu değiştirir, üzerine ekleme yapmaz.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Excel’e aktarma"><figcaption><p>Kırmızı kutu: üretim bitince "Excel’e aktar"a tıklayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Tabloda adresler ve özel anahtarlar görünüyor ve Excel’e aktarılabiliyorsa üretim tamamlanmıştır.
* Sayının katı bir üst sınırı yoktur; yeniden üretim mevcut tabloyu değiştirir, üzerine ekleme yapmaz. Sayı büyükse birden fazla turda ilerleyin ve her turda önce Excel’e aktarın.
* Özel anahtar yalnızca yerel olarak üretilir ve saklanır, sayfa sunucuya yükleme yapmaz; yine de ağ bağlantısını keserek üretmeniz ve aktarılan dosyayı çevrimdışı bir cihazda tutmanız önerilir.
* Yeni cüzdanlarda TON ve zincir üstü hesap yoktur; işlem göndermek veya varlık toplamak için önce TON aktarmanız gerekir.

## Sıkça sorulan sorular

### S: Üretilen cüzdanlar gerçekten bana mı ait?

**C:** Evet. Özel anahtar tarayıcıda yerel olarak üretilir; özel anahtarı elinde tutan cüzdanı kontrol eder. Platform özel anahtarınızı saklamaz.

### S: Aktarılan dosya kaybolursa geri alınabilir mi?

**C:** Hayır. Aktarılan dosya bu cüzdanları geri yüklemenin tek kanıtıdır; kaybolduğunda geri alınamaz, çevrimdışı yedek alın.

### S: Tek seferde kaç cüzdan üretilebilir?

**C:** 500 gibi bir üst sınır yoktur; gerçekte kaç cüzdan üretilebileceği tarayıcıya ve cihaza bağlıdır. Önce küçük bir partiyle denemeniz önerilir; birkaç bin cüzdanı birden fazla turda üretip her turu ayrı ayrı Excel’e aktarabilirsiniz.

### S: Yeni cüzdanlarda bakiye var mı?

**C:** Hayır. Yeni cüzdanlar 0 TON ile başlar; işlem başlatabilmek için önce başka bir cüzdandan TON aktarmanız gerekir.

### S: Özel anahtarlar sunucuya yükleniyor mu?

**C:** Hayır. Üretim tarayıcıda yerel olarak tamamlanır, özel anahtar yüklenmez; ancak aktarılan dosya düz metindir, güvenli şekilde saklamak size bağlıdır.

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
