---
description: "Solana çoktan çoğa transfer: birden çok gönderen cüzdan, satır satır eşleşen birden çok alıcı adrese gönderir."
---

# Solana çoktan çoğa transfer rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/batchTool/batchTransfer/ManyToManyTransfer)** <!-- tool-cta -->

GTokenTool’un çoktan çoğa transfer aracı, **birden çok gönderen cüzdandan birden çok alıcı adrese** hedefli toplu transfer içindir: N. satırdaki gönderen özel anahtarı, N. satırdaki alıcı adresle eşleşir. Her çiftin işlemini o çiftin gönderen cüzdanı imzalar ve ücretini kendisi öder; bu yüzden çok hesap arasında bakiye aktarmak için uygundur. Ayrıca [toplu transfer](transfer-token.md) (birden çoğa) ile birlikte kullanabilir, sonra gerekirse [toplu toplama](batch-collection.md) yapabilirsiniz.

Platformun hizmet ücreti **0.001 SOL / çift**’tir ve **o çiftin gönderen cüzdanı** tarafından ödenir (ağ ücreti ayrıca).

## Video rehberi

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Önkoşullar

1. Sayfaya bağlanmak için bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) (sayfa bunu gerektiriyorsa).
2. Her **gönderen adresin özel anahtarı** ve bire bir eşleşen **alıcı adresler** (satır sırası aynı olmalı: N. satır özel anahtar → N. satır alıcı adres).
3. Her gönderen cüzdanda yeterli SOL: **0.001 SOL** hizmet ücretini, ağ ücretini ve gönderilecek varlığı karşılamalı.
4. Ağ olarak **Mainnet (Main)** seçilmelidir. Ekran görüntülerinde “Connect” görünse de cüzdan bağlı olmayabilir; gerçek işlemde ana ağı seçin.
5. İçe aktarılan özel anahtarlar yalnızca tarayıcıda imzalama için kullanılır, sunucuya gönderilmez. Yine de yalnızca bu iş için ayırdığınız düşük bakiyeli bir cüzdan kullanın ve adres çubuğunda resmi site olduğunu doğrulayın.

## Adımlar

Sayfa üç adıma ayrılmıştır: **Hazırlık → Onay → Gönderim**. Aşağıdaki 1. adım yeni platformdan alınan ekran görüntüsüyle desteklenmiştir; 2. ve 3. adımların arayüzü için yeni görüntü alınmadı, açıklamalar güncel sayfa metnine göre yazıldı. İşlem sırasında bağlayıcı olan, çevrimiçi formdur.

### 1. Sayfayı açın ve “Hazırlık” adımını tamamlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

Sağ üstten **Solana Mainnet** seçin. “Hazırlık” bölümünde şunları girin:

* **Token adresi**: gönderilecek tokenın Mint adresi; **boş bırakırsanız SOL gönderilir**
* **Gönderen adres (özel anahtar)**: her satıra bir özel anahtar; dosya yükleyebilir veya temizleyip yeniden yazabilirsiniz
* **Alıcı adres**: her satıra bir açık adres, soldaki özel anahtarlarla satır satır eşleşecek şekilde

Satır sayılarının eşit ve adreslerin doğru olduğunu kontrol ettikten sonra “İleri”ye tıklayın. Sayfanın altında ücretin yaklaşık **0.001 SOL** olduğu (çift başına) belirtilir.

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Çoktan çoğa transfer hazırlık adımı"><figcaption><p>Çoktan çoğa transfer · 1. adım: hazırlık</p></figcaption></figure>

### 2. “Onay”: miktar ve aralık ayarları

“Onay” adımına geçtiğinizde sayfa token bilgisini, adres çifti sayısını ve tahmini ücreti özetler. Burada şunları ayarlarsınız:

**Transfer miktarı (biri seçilmeli):**

* **Sabit miktar**: her çifte aynı miktar gönderilir
* **Tüm bakiye**: tokenın (veya SOL’un) kullanılabilir bakiyesinin tamamı gönderilir
* **Sabit miktar bırak**: belirtilen miktar kalır, geri kalanı gönderilir
* **Rastgele aralık**: minimum ile maksimum arasında rastgele miktar
* **Özel miktar**: her çift için ayrı ayrı miktar girilir

**Zaman aralığı (isteğe bağlı):**

* **Aralık yok**: işlemler mümkün olduğunca eşzamanlı gönderilir
* **Sabit aralık / rastgele aralık**: işlemler aralıklarla **sırayla** gönderilir, kısa sürede yoğun istek oluşması azalır

Bakiyeleri yenileyip her gönderen cüzdanda yeterli varlık olduğunu doğruladıktan sonra gönderim düğmesiyle bir sonraki adıma geçin.

{% hint style="warning" %}
Zincir üstü transferler geri alınamaz. Yanlış alıcı adresi varlıkların kaybolmasına yol açar; göndermeden önce her satırı tek tek kontrol edin.
{% endhint %}

### 3. “Gönderim” ve sonuçları görüntüleme

İşlemleri “Gönderim” adımında çalıştırın. Adres çifti sayısı arttıkça süre uzar; işlem sürerken sayfayı yenilemeyin. Bittiğinde her işlemin durumunu ve hash’ini görebilir, [Solscan](https://solscan.io) üzerinde kontrol edebilirsiniz.

{% hint style="info" %}
Özel anahtarlar yalnızca yerelde imzalama için kullanılır; platform bunları toplamaz veya yüklemez. Resmi ekip sizden hiçbir zaman özel anahtar istemez. Düşük bakiyeli, yalnızca bu işe ayrılmış bir cüzdan kullanın ve özel anahtarı kopyalarken ortamın güvenli olduğundan emin olun.
{% endhint %}

## Sonuç ve önemli notlar

* Durum başarılıysa ve hash blok gezgininde görünüyorsa, o çift zincire işlenmiştir.
* Ücret **0.001 SOL / çift** olup ilgili gönderen cüzdan tarafından ödenir; gönderen cüzdanlardan birinin SOL’u yetmezse o çift başarısız olabilir.
* Aralık yoksa işlemler eşzamanlı, aralık ayarlanmışsa sıralı gönderilir. Arayüzdeki tam metinler sayfada geçerlidir (2. ve 3. adımlar için bu rehberde yeni ekran görüntüsü yok).

## Sıkça sorulan sorular

### S: Gönderen özel anahtarlar ile alıcı adresler nasıl eşleşir?

**C:** Satır sırasına göre: N. satırdaki özel anahtar N. satırdaki alıcı adrese gönderir. İki listedeki satır sayısı eşit olmalıdır.

### S: Her çifte farklı miktar verebilir miyim?

**C:** Evet. “Özel miktar”ı seçin veya “Rastgele aralık” ile farklı miktarlar üretin.

### S: Özel anahtarlar güvende mi?

**C:** Özel anahtarlar yalnızca tarayıcıda imzalama için kullanılır ve sunucuda saklanmaz. Yine de yalnızca bu işe ayrılmış düşük bakiyeli bir cüzdan kullanın ve resmi siteye girdiğinizi doğrulayın.

## GTokenTool ile bağlantıda kalın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, dilediği gerekçeyle tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
