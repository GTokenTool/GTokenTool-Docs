---
description: "Seçtiğiniz tokenin alım emirlerini izler ve önceden belirlenen kurallara göre otomatik satış yapar."
---

# Solana takip satış botu rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/followUpSell)** <!-- tool-cta -->

Takip satış botu, seçtiğiniz Solana tokeninin alım emirlerini izler ve satış kurallarına göre satış yapar. Tek bir cüzdanın seçilen tüm tokenleri izlemesini sağlayabilir ya da cüzdanlarla tokenleri sırayla bire bir eşleştirebilirsiniz. Başlattıktan sonra sayfayı açık tutun.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. İzlenecek token adresi. Bu sayfadaki "Satış kuralları" bölümünde likidite havuzu rotası RAYDIUM CLMM (şu anda destekleniyor), temel token ise USDC’dir.
3. Satışı yürütecek cüzdan. "İşlem cüzdanı" bölümünden içe aktarılır. Sayfada "yerel oturum · özel anahtarlar saklanmaz" yazıyor. Özel anahtarınızı kimseye göndermeyin; sohbetlerde veya ekran görüntülerinde de göstermeyin.
4. İşlem cüzdanında yeterli SOL (ağ ücreti ve öncelik ücreti için), satılacak tokenler ve az miktarda USDC bulundurun.
5. Satış sonuçlarını Telegram’a göndermek istiyorsanız önce [Takip satışı bildirimlerini ayarlama rehberi](set-up-follow-up-selling-broadcasts-tutorial.md) ile grup ID’sini hazırlayın.
6. Sayfada satış işlem ücreti %5 olarak gösterilir.

## Adımlar

### 1. Takip satış botu sayfasını açın ve cüzdanı bağlayın

Takip satış botu sayfasını açın: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Sağ üst köşedeki **Connect** düğmesine tıklayarak cüzdanı bağlayın ve ağın **Solana Mainnet** olduğunu doğrulayın.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Takip satış botu sayfası, sağ üstte Connect ve Solana Mainnet"><figcaption><p>Takip satış botu sayfasını açın, cüzdanı bağlayın ve ağın Solana Mainnet olduğunu doğrulayın</p></figcaption></figure>

### 2. İzleme modunu seçin ve token ekleyin

"İzlenen tokenler" bölümünde modu seçin. Sayfa varsayılan olarak "Çoktan çoğa izleme"yi seçili tutar: cüzdanlar tokenlerle eşleşir, 1. cüzdan 1. tokeni izler ve bu şekilde devam eder. "Birden çoğa izleme" ise tek bir cüzdan seçmeniz yeterli olur ve o cüzdan seçilen tüm tokenleri izler.

Henüz token yoksa liste şu mesajı gösterir: "Henüz token yok. Bir token adresi ekleyerek ilk izleme görevini oluşturun."

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="İzlenen tokenler: birden çoğa ve çoktan çoğa izleme, liste boş"><figcaption><p>"Birden çoğa izleme" veya "Çoktan çoğa izleme"yi seçin, ardından token ekleyin</p></figcaption></figure>

"+ Token ekle" düğmesine tıklayın ve "Token izleme ekle" penceresinde "Lütfen token adresini girin, her satıra bir adet" kuralına göre doldurun. Pencerenin altında tekrarlar çıkarıldıktan sonraki adres sayısı görünür. "Temizle" ile silip yeniden doldurabilir veya "Tamam" ile ekleyebilirsiniz.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Token izleme ekleme penceresi"><figcaption><p>Token adresini her satıra bir adet olacak şekilde girin, onaylayınca eklenir</p></figcaption></figure>

### 3. Satış kurallarını ayarlayın

"Satış kuralları" bölümünde likidite havuzu rotası şu anda RAYDIUM CLMM’dir ve "şu anda destekleniyor" etiketi vardır; temel token USDC’dir.

"Alım emri büyüklüğüne göre filtrele" ve "Pozisyonu kapatıp takip satışına geç" seçenekleri isteğe göre açılabilir. "Alım emri büyüklüğüne göre filtrele" açıldığında "En az USDC tutarı" ve "En az token miktarı" alanlarını doldurabilirsiniz; boş bırakmak sınırlama olmadığı anlamına gelir. "Pozisyonu kapatıp takip satışına geç" açıldığında "USDC eşiği" girilebilir: belirlenen eşiğe ulaşıldığında önce tüm pozisyon bir kez satılır, ardından sonraki alım emirleri izlenmeye devam eder. Filtre açık değilken yakalanan her alım emri izlenir.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Satış kuralları: RAYDIUM CLMM, temel token USDC"><figcaption><p>Satış kuralları: likidite havuzu rotası RAYDIUM CLMM, temel token USDC</p></figcaption></figure>

### 4. Telegram bildirimini ayarlayın (isteğe bağlı)

"Bildirimler ve altyapı" isteğe bağlıdır; doldurmasanız da izleme normal çalışır. Takip satış sayfasında "Telegram bildirimi" varsayılan olarak açıktır. "Grup ID" alanına Telegram grup ID’nizi girin; alanın ipucu metni "Telegram grup ID’nizi girin" şeklindedir. Grup ID’sini alma ve bildirim botunu davet etme yöntemi için [Takip satışı bildirimlerini ayarlama rehberi](set-up-follow-up-selling-broadcasts-tutorial.md) sayfasına bakın.

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram bildirimi ve grup ID"><figcaption><p>Takip satış sayfasında Telegram bildirimi varsayılan olarak açıktır; "Grup ID" alanını doldurun</p></figcaption></figure>

### 5. İşlem cüzdanını içe aktarın

"İşlem cüzdanı" bölümünde "Cüzdan içe aktar" düğmesine tıklayın. "Cüzdanları yenile", "Tümünü sil", ayrıca "Transfer" ve "Toplama" seçeneklerini de kullanabilirsiniz. Tablo sütunları: #, adres, SOL bakiyesi, USDC bakiyesi, işlem. Boş durumda şu mesaj görünür: henüz cüzdan içe aktarılmadı, eklemek için "Cüzdan içe aktar"a tıklayın. Sayfada şu açıklama yer alır: "İhtiyacınıza göre içe aktarın, aynı cüzdanı birden fazla kez içe aktarabilirsiniz."

Her kullanımdan önce güncel bakiyeleri görmek için "Cüzdanları yenile"ye tıklamanız önerilir. Özel anahtarları rehberlerde veya sohbetlerde yapıştırmayın.

Birden çoğa modunda bir cüzdan seçilen tüm tokenleri izler. Çoktan çoğa modunda 1. cüzdan 1. tokeni izler; sayfanın sıkça sorulan sorular bölümü işaretlenen cüzdan sayısının seçilen token sayısıyla aynı olmasını şart koşar, kullanım açıklamasında ise işaretlenen sayının seçilen token sayısını aşamayacağı belirtilir.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="İşlem cüzdanı boş durumu"><figcaption><p>İşlem cüzdanını içe aktarın. İçe aktarılmadığında liste boştur</p></figcaption></figure>

### 6. Başlatma öncesi kontrolü doğrulayın ve "İzlenmeyen tokenleri başlat"a tıklayın

"İzlemeyi başlat" bölümünde "Başlatma öncesi kontrol"ü inceleyin. Hazır değilken sırasıyla şu uyarılar görünür: tokenler için "en az bir tane seçin", cüzdan eşleşmesi için "lütfen cüzdan içe aktarın", satış kuralları tarafında ise "yakalanan her alım emri" yazar. Kontrol geçtikten sonra "İzlenmeyen tokenleri başlat"a tıklayın. Durdurmak istediğinizde "Seçilenleri durdur"a tıklayın.

Token ve cüzdan hazırlığı tamamlanmadan "İzlenmeyen tokenleri başlat" kullanılamaz.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Başlatma öncesi kontrol, izlenmeyen tokenleri başlat, seçilenleri durdur"><figcaption><p>Başlatma öncesi kontrolü doğruladıktan sonra "İzlenmeyen tokenleri başlat"a tıklayın</p></figcaption></figure>

### 7. Sayfayı açık tutun ve işlem günlüğünü izleyin

Başlattıktan sonra sayfayı açık tutun. Olay olmadığında işlem günlüğü şunu gösterir: "Henüz olay yok. İzlemeyi başlattıktan sonra yakalanan alım emirleri, satış sonuçları ve işlem bağlantıları burada görünür." Kayıtları temizlemek için "Günlüğü temizle"yi kullanabilirsiniz. Günlüğün altında "Satış işlem ücreti · %5" ve "Yerel oturum · özel anahtarlar saklanmaz" yazar.

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Boş işlem günlüğü, altta satış işlem ücreti %5"><figcaption><p>İşlem günlüğü. Altta satış işlem ücreti %5 ile yerel oturum ve özel anahtarların saklanmadığı bilgisi görünür</p></figcaption></figure>

Telegram bildirimini ayarladıysanız gruba satışla ilgili mesajlar da gelir. Aşağıdaki görsel yalnızca mesaj biçimini karşılaştırmak içindir, bu işlemin sonucu değildir.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram satış mesajı örneği"><figcaption><p>Telegram bildirim biçimi örneği (bu işlemin sonucu değildir)</p></figcaption></figure>

## Sonuç ve önemli notlar

* Her satış gerçek bir zincir üstü işlemdir. Başlatmadan önce izleme modunu, satış kurallarını, eşikleri ve cüzdan eşleşmelerini doğrulayın.
* Çalışma sırasında sayfayı açık tutmanız gerekir; aksi halde izleme kesilebilir.
* Satış işlem ücreti %5’tir.
* Birden çoğa ve çoktan çoğa modlarında cüzdan eşleşmesi farklıdır; cüzdan içe aktarmadan veya işaretlemeden önce hangi modda olduğunuzu doğrulayın.

## Sıkça sorulan sorular

### S: Takip satış botunun ücreti nedir?

**C:** Sayfada %5 hizmet ücreti gösterilir (satış işlem ücreti %5).

### S: Takip satış botu hangi cüzdanları kullanır?

**C:** Birden çoğa modunda bir cüzdan seçilen tüm tokenleri izler; çoktan çoğa modunda 1. cüzdan 1. tokeni izler ve işaretlenen cüzdan sayısı seçilen token sayısıyla aynı olmalıdır.

### S: Takip satış botu otomatik satış yapar mı?

**C:** Evet. Mevcut satış kuralı tetiklendiğinde bot satışı otomatik yürütür. Her satış gerçek bir zincir üstü işlemdir; bu yüzden başlatmadan önce tetikleme koşullarını, eşikleri ve cüzdan eşleşmelerini doğrulayın.

### S: Şu anda hangi havuzlar destekleniyor?

**C:** Mevcut "Satış kuralları" bölümünde likidite havuzu rotası RAYDIUM CLMM (şu anda destekleniyor), temel token ise USDC’dir.

### S: Telegram bildirimi nasıl ayarlanır?

**C:** [Takip satışı bildirimlerini ayarlama rehberi](set-up-follow-up-selling-broadcasts-tutorial.md) sayfasına bakın. Bu sayfada "Telegram bildirimi"ni açıp grup ID’sini girmeniz yeterli.

### S: Platform özel anahtarlarımı saklıyor mu?

**C:** Sayfada "yerel oturum · özel anahtarlar saklanmaz" yazıyor. İşlemi yalnızca resmi sayfadaki "Cüzdan içe aktar" ile yapın ve özel anahtarınızı kimseye göndermeyin.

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
