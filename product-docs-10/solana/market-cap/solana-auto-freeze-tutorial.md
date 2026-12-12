---
description: "Token alım emirlerini kendi kurallarınıza göre izler; Telegram uyarısı gönderir veya dondurmayı otomatik yürütür."
---

# Solana otomatik dondurma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/autoFreeze)** <!-- tool-cta -->

Otomatik dondurma, seçtiğiniz Solana tokenini izler ve kurallara uyan pozisyon hesaplarını işleme alır; dilerseniz önce Telegram üzerinden uyarı gönderip siz onayladıktan sonra işlem yapılmasını sağlayabilirsiniz. Tek bir cüzdanın tüm token kuyruğunu izlemesini ya da cüzdanlarla tokenlerin sırayla eşleşmesini sağlayabilirsiniz. Başlattıktan sonra sayfayı açık tutun.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. İzlenecek token adresi.
3. Dondurmayı yürütecek cüzdan; "Dondurma işlem cüzdanı" bölümünden içe aktarılmalıdır. Özel anahtarınızı kimseye göndermeyin; sohbetlerde veya ekran görüntülerinde de göstermeyin.
4. İzleme cüzdanında yeterli SOL ve token, ayrıca az miktarda USDC bulundurun. Sayfadaki "Açıklama" bölümü şunu belirtir: şu anda Raydium CLMM USDC likidite havuzlarının eklenmesi ve izlenmesi destekleniyor.
5. Telegram uyarısı almak istiyorsanız önce [Otomatik dondurma bildirimlerini ayarlama rehberi](set-up-auto-freeze-broadcasts-tutorial.md) ile grup ID’sini hazırlayın. Bu sayfadaki "Telegram bildirimi" varsayılan olarak kapalıdır, elle açmanız gerekir.
6. Sayfada ücret %5 olarak gösterilir; Solana ağ ücreti ve öncelik ücreti ayrıca alınır.

## Adımlar

### 1. Otomatik dondurma sayfasını açın ve cüzdanı bağlayın

Otomatik dondurma sayfasını açın: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Sağ üst köşedeki **Connect** düğmesine tıklayarak cüzdanı bağlayın ve ağın **Solana Mainnet** olduğunu doğrulayın.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Otomatik dondurma sayfası, sağ üstte Connect ve Solana Mainnet"><figcaption><p>Otomatik dondurma sayfasını açın, cüzdanı bağlayın ve ağın Solana Mainnet olduğunu doğrulayın</p></figcaption></figure>

### 2. İzleme modunu seçin

"İzleme ayarları" bölümünde modu seçin. Sayfa varsayılan olarak "Birden çoğa izleme"yi seçili tutar ve şunu açıklar: tek bir cüzdan seçmeniz yeterlidir, o cüzdan seçilen tüm tokenleri izler. "Çoktan çoğa izleme" ise cüzdanların tokenlerle eşleşmesidir; 1. cüzdan 1. tokeni izler ve bu şekilde devam eder. Tüm tokenler aynı imza cüzdanını kullanacaksa "birden çoğa", her token için ayrı bir cüzdan gerekiyorsa "çoktan çoğa"yı seçin.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="İzleme ayarları: birden çoğa izleme, otomatik dondurma, otomatik izlemeye alma, gelişmiş ayarlar"><figcaption><p>Varsayılan "birden çoğa izleme". Otomatik dondurma ve otomatik izlemeye alma varsayılan olarak kapalı</p></figcaption></figure>

### 3. Gerektiğinde "Otomatik dondurma" ve "Otomatik izlemeye alma"yı açın

"Otomatik dondurma" varsayılan olarak kapalıdır; açıklaması şöyledir: varsayılan olarak TG botu üzerinden yarı otomatik dondurma yapılır.

"Otomatik izlemeye alma" varsayılan olarak kapalıdır; açıklaması şöyledir: otomatik piyasa yapıcılıkla birlikte kullanılması gerekir; açıldığında token bilgileri otomatik olarak eşitlenir ve izlemeye alınır, elle çalıştırmaya gerek kalmaz. Kullanmadan önce token listesini temizlemeniz önerilir. Birlikte çalışan otomatik piyasa yapıcılığı kullanmıyorsanız bu seçeneği kapalı tutun.

Otomatik dondurma ile Telegram bildirimi iki ayrı anahtardır; yalnızca birini veya ikisini birlikte açabilirsiniz.

### 4. Gerektiğinde "Gelişmiş ayarlar"ı açın (isteğe bağlı)

"Gelişmiş ayarlar" isteğe bağlı olarak işaretlenmiştir ve varsayılan olarak kapalıdır. Açtığınızda bildirimleri, tetikleme koşullarını ve beyaz listeyi ayarlayabilirsiniz.

**Telegram bildirimi:** Bu sayfada varsayılan olarak kapalıdır. Açtığınızda "Grup ID" alanı görünür; alanın ipucu metni "Telegram grup ID’nizi girin" şeklindedir. Grup ID’sini alma ve bildirim botunu davet etme yöntemi için [Otomatik dondurma bildirimlerini ayarlama rehberi](set-up-auto-freeze-broadcasts-tutorial.md) sayfasına bakın.

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Açılmış Telegram bildirimi ve grup ID alanı"><figcaption><p>Bu sayfada Telegram bildirimi varsayılan olarak kapalıdır; açtıktan sonra "Grup ID" alanını doldurun</p></figcaption></figure>

**Tetikleme koşulları:** Varsayılan olarak hepsi tetiklenir. "Alım emri büyüklüğüne göre filtrele" varsayılan olarak kapalıdır. Açtığınızda "SOL alım miktarı ≥" ve "TOKEN alım miktarı ≥" alanları görünür; ipucu metni "Bu koşulu ayarlamak istemiyorsanız boş bırakın" şeklindedir. Burada USDC alanı yoktur.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Alım emri büyüklüğüne göre filtrele: SOL alım miktarı ve TOKEN alım miktarı"><figcaption><p>"Alım emri büyüklüğüne göre filtrele"yi açtıktan sonra SOL veya TOKEN alım miktarına göre koşul belirleyin</p></figcaption></figure>

**Dondurma beyaz listesi:** Eklenen beyaz liste adresleri dondurulmaz. Açtığınızda "Her satıra bir cüzdan adresi" kuralına göre doldurun.

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Dondurma beyaz listesi, ipucu metni her satıra bir cüzdan adresi"><figcaption><p>Dondurma beyaz listesi: her satıra bir cüzdan adresi</p></figcaption></figure>

**DEX seçimi / likidite havuzu rotası:** Varsayılan değer PumpFun Swap’tır; açılır menüdeki seçenekler şu anda Raydium CLMM ve PumpFun Swap’tır. Öte yandan sayfadaki "Açıklama" şunu yazar: "Şu anda Raydium CLMM USDC likidite havuzlarının eklenmesi ve izlenmesi destekleniyor; izleme cüzdanında yeterli SOL ve token ile az miktarda USDC olduğundan emin olun." Ayrıca: "Token eklemek isterseniz önce izlemeyi kapatın. Kapatma başarısız olursa sayfayı yenileyin." Açılır menüde PumpFun Swap var, açıklamada ise şu anda yalnızca Raydium CLMM yazıyor. Gerçekte izlemek istediğiniz havuzu esas alın, sayfada ilgili DEX’i seçin ve "Açıklama"daki uyarılara dikkat edin.

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="DEX seçimi açılır menüsü: Raydium CLMM ve PumpFun Swap"><figcaption><p>DEX seçimi şu anda Raydium CLMM ve PumpFun Swap; varsayılan PumpFun Swap</p></figcaption></figure>

### 5. Token kuyruğuna yeni token ekleyin

"Token kuyruğu" bölümünde "Token ekle", "Seçilenleri sil", "Seçilenleri çalıştır" ve "Seçilenleri durdur" düğmeleri bulunur. Tablo sütunları: token adresi, yakalanan alım emirleri, durum. Kuyruk boşken şu mesaj görünür: kuyrukta henüz token yok, önce ekleyin veya toplu içe aktarın; lütfen token adresini her satıra bir adet olacak şekilde girin.

"Token ekle" veya "+ Token ekle" düğmesine tıkladığınızda açılan "Token izleme ekle" penceresi takip satış sayfasıyla aynıdır: token adresini her satıra bir adet girin, altta tekrarlar çıkarıldıktan sonraki adres sayısı gösterilir, "Temizle" veya "Tamam" kullanılabilir.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Token izleme ekleme penceresi"><figcaption><p>Token kuyruğuna token ekleyin, her satıra bir adres</p></figcaption></figure>

Token eklemek isterseniz önce izlemeyi kapatın. Kapatma başarısız olursa sayfayı yenileyin.

### 6. Dondurma işlem cüzdanını içe aktarın

"Dondurma işlem cüzdanı" bölümünde "Cüzdan içe aktar"a tıklayın. "Cüzdanları yenile", "Tümünü sil", ayrıca "Transfer" ve "Toplama" seçeneklerini de kullanabilirsiniz. Tablo sütunları: #, adres, SOL bakiyesi, temel token, işlem. Boş durumda şu mesaj görünür: henüz cüzdan içe aktarılmadı, eklemek için "Cüzdan içe aktar"a tıklayın. Sayfadaki açıklama: "İhtiyacınıza göre içe aktarın, aynı cüzdanı birden fazla kez içe aktarabilirsiniz."

Birden çoğa modunda seçilen tüm tokenler tek bir imza cüzdanını paylaşır. Çoktan çoğa modunda 1. cüzdan 1. tokeni izler ve işaretlenen cüzdan sayısı seçilen token sayısını aşamaz; bir tokeni kaldırdığınızda sınırı aşan cüzdanların işareti otomatik olarak kaldırılır.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Dondurma işlem cüzdanı boş durumu"><figcaption><p>Dondurma işlem cüzdanını içe aktarın. İçe aktarılmadığında liste boştur</p></figcaption></figure>

### 7. "Seçilenleri çalıştır"a tıklayın ve sayfayı açık tutun

Önce izlenecek tokenleri ve ilgili cüzdanları işaretleyin, izleme kurallarını doğruladıktan sonra "Seçilenleri çalıştır"a tıklayın. Durdurmak istediğinizde "Seçilenleri durdur"a tıklayın. Çalışma sırasında sayfayı açık tutun.

Olay olmadığında işlem günlüğü, başlattıktan sonra yakalanan alım emirlerini ve sonuçları görüntüleyebileceğinizi belirtir. Kayıtları temizlemek için "Günlüğü temizle"yi kullanabilirsiniz. Günlüğün altında "Ücret: %5" yazar.

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Token kuyruğu ve işlem günlüğü, ücret %5"><figcaption><p>Token kuyruğunda "Seçilenleri çalıştır"a tıklayın ve sonuçları işlem günlüğünde inceleyin. Altta ücret %5 olarak görünür</p></figcaption></figure>

Telegram bildirimini açtıysanız gruba uyarılar da gelir. Aşağıdaki görsel yalnızca mesaj biçimini karşılaştırmak içindir, bu işlemin sonucu değildir.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram otomatik dondurma uyarısı örneği"><figcaption><p>Telegram uyarı biçimi örneği (bu işlemin sonucu değildir)</p></figcaption></figure>

## Sonuç ve önemli notlar

* Çalışma sırasında sayfayı açık tutmanız gerekir; aksi halde izleme kesilebilir.
* Otomatik dondurma ile Telegram bildirimi birbirinden bağımsızdır; yalnızca birini veya ikisini birlikte açabilirsiniz.
* Sayfada ücret %5 olarak gösterilir; Solana ağ ücreti ve öncelik ücreti ayrıca alınır.
* "DEX seçimi" şu anda PumpFun Swap ve Raydium CLMM içeriyor, ancak "Açıklama" şu anda yalnızca Raydium CLMM USDC likidite havuzundan söz ediyor. İki yeri birlikte okuyun, izleyeceğiniz havuza göre seçim yapın ve "Açıklama"daki bakiye hazırlığı uyarılarını göz ardı etmeyin.
* Token eklemek isterseniz önce izlemeyi kapatın; kapatma başarısız olursa sayfayı yenileyin.

## Sıkça sorulan sorular

### S: Otomatik dondurmanın ücreti nedir?

**C:** Sayfada %5 hizmet ücreti gösterilir. Solana ağ ücreti ve öncelik ücreti ayrıca alınır.

### S: Otomatik dondurma hangi havuzları destekliyor?

**C:** "DEX seçimi / likidite havuzu rotası" açılır menüsündeki seçenekler şu anda Raydium CLMM ve PumpFun Swap’tır; varsayılan PumpFun Swap’tır. Sayfadaki "Açıklama" ayrıca şunu yazar: şu anda Raydium CLMM USDC likidite havuzlarının eklenmesi ve izlenmesi destekleniyor. Bu iki yeri birlikte inceleyin.

### S: Telegram uyarısı nasıl ayarlanır?

**C:** [Otomatik dondurma bildirimlerini ayarlama rehberi](set-up-auto-freeze-broadcasts-tutorial.md) sayfasına bakın. Bu sayfada "Gelişmiş ayarlar"ı açın, "Telegram bildirimi"ni etkinleştirin ve grup ID’sini girin. Otomatik dondurma ile Telegram bildirimi iki ayrı anahtardır.

### S: Birden çoğa ile çoktan çoğa arasındaki fark nedir?

**C:** Birden çoğa modunda tek bir imza cüzdanı seçilen tüm tokenleri izler; çoktan çoğa modunda 1. cüzdan 1. tokeni izler ve işaretlenen cüzdan sayısı seçilen token sayısını aşamaz.

### S: Çoktan çoğa modunda token sayısından fazla cüzdan işaretleyebilir miyim?

**C:** Hayır. Cüzdan işaretleri seçilen token sayısına göre değişir; bir tokeni kaldırdığınızda sınırı aşan cüzdanların işareti otomatik olarak kaldırılır.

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
