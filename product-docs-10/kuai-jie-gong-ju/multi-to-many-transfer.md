---
description: "Her gönderim cüzdanı bir alıcı adrese karşılık gelir; çiftler halinde yerel imza ve tek tek gönderimle çalışan EVM toplu transfer aracı."
---

# Çoktan çoğa transfer

**[Aracı aç](https://www.gtokentool.com/tr/sendertoken/many-to?chainId=56-many?chainId=56)** <!-- tool-cta -->

Çoktan çoğa transfer, bir cüzdanın tokenları listenin tamamına göndermesi değil, «1. gönderim cüzdanı 1. adrese, 2. cüzdan 2. adrese» şeklinde satır satır eşleştirme yapmasıdır. Her çifti kaynak cüzdanın kendisi imzalar; tutarları tek tip belirleyebilir veya her çift için ayrı tutar ve gönderim temposu ayarlayabilirsiniz. Birden fazla cüzdandaki bakiyeyi bir listeye göre dağıtmak için uygundur.

## Önkoşullar

1. Çoktan çoğa transfer sayfası: [https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56-many?chainId=56).
2. Gönderim cüzdanlarının özel anahtarları, her satıra bir tane. Her cüzdanda «transfer tutarı + hizmet ücreti + ağ ücreti» için yeterli bakiye bırakın.
3. Alıcı adresler, her satıra bir tane; satır sayısı özel anahtar sayısıyla aynı olmalıdır: 1. satırdaki özel anahtar 1. satırdaki adrese karşılık gelir.
4. Token gönderecekseniz ERC-20 / BEP-20 sözleşme adresini hazırlayın; token adresi boş bırakılırsa o anki zincirin ana coin’i gönderilir.
5. Bu araç tarayıcı cüzdanı bağlantısı istemez; imzalama için girdiğiniz özel anahtarlar kullanılır.
6. Hizmet ücreti «cüzdan çifti» başına alınır; BNB Chain’de sayfa cüzdan çifti başına 0.0005 BNB gösterir. Ağ değiştirdiğinizde ücret o zincirin ana coini üzerinden hesaplanır; sayfanın altındaki ücret satırı geçerlidir.

## Adımlar

### 1. Gönderim özel anahtarlarını ve alıcı adresleri girin

Sayfayı açın ve sağ üstteki ağın BNB Chain olduğunu doğrulayın (`?chainId=56` ile de doğrudan girebilirsiniz). Token adresi boşsa BNB gönderilir; sözleşme adresi girerseniz ilgili token gönderilir.

Soldaki «Gönderim adresi (özel anahtar)» alanına her satıra bir özel anahtar, sağdaki «Alıcı adres» alanına her satıra bir adres girin; iki taraf satır satır eşleşir. Cüzdan sayısı fazlaysa «Eşleştirme dosyası yükle» düğmesine tıklayın; CSV’de her satır bir «özel anahtar, alıcı adres» çiftidir, tutar isteğe bağlıdır. Biçimi bilmiyorsanız «Şablonu indir» düğmesini kullanın.

Giriş alanından çıktığınızda yinelenen kayıtlar otomatik temizlenir; altında «Gönderim cüzdanı: N / Alıcı adres: N» gösterilir, iki sayı eşit olduğunda sonraki adıma geçebilirsiniz.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Özel anahtarları ve alıcı adresleri satır satır girdikten sonra «İleri» düğmesine tıklayın (görselde özel anahtarlar maskelenmiştir)</p></figcaption></figure>

### 2. Tutar modunu ve gönderim aralığını seçin

«İleri» düğmesine tıklayarak «Onay» sayfasına geçin. Üstteki dört sayı size önce toplu bir özet verir: varlık, çift sayısı, toplam transfer ve tahmini ağ ücreti.

* **Transfer tutarı**: Sabit tutar, tüm bakiye, sabit bakiye bırak, aralıkta rastgele, satır satır özel. «Tüm bakiye» seçildiğinde yerel coinden önce hizmet ücreti ve ağ ücreti düşülür, kalan gönderilir; «Satır satır özel» seçildiğinde aşağıdaki tablonun «Miktar» sütununu satır satır doldurursunuz.
* **Gönderim aralığı**: Aralık yok, sabit aralık, rastgele aralık. Aralık yoksa her partide en fazla 5 kaynak cüzdan eşzamanlı çalışır; aralık ayarlanırsa bir işlem onaylandıktan sonra sonraki gönderilir.

Tablo her çifti «gönderim cüzdanı / bakiye / alıcı adres / miktar» olarak listeler; bakiyesi transfer, hizmet ücreti ve ağ ücretini karşılamayan çiftlerde miktar kırmızı işaretlenir ve altında nedeni belirtilir. «Bakiye» yanındaki yenile simgesine tıklayarak bakiyeyi yeniden okuyabilirsiniz.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Onay sayfası: tutar modu, gönderim aralığı ve çift bazlı kontrol tablosu</p></figcaption></figure>

### 3. Hizmet ücretini kontrol edin ve gönderin

Sayfanın altında o anki zincirin hizmet ücreti yazar; örneğin BNB Chain’de «Ücret: cüzdan çifti başına 0.0005 BNB» şeklindedir, 3 çift için 0.0015 BNB olur. Doğruladıktan sonra «İşlemi gönder» düğmesine tıklayın.

Gönderim sırasında kaynak cüzdanın özel anahtarı yerel olarak imzalar ve doğrudan yayınlar; tarayıcı cüzdanında tek tek onay vermeniz gerekmez. İşlem sırasında «Durdur» düğmesine tıklayabilirsiniz, yalnızca sonraki çiftleri durdurur; başarısız çiftleri ayrı ayrı yeniden deneyebilir ve sonucu mutabakat için CSV olarak dışa aktarabilirsiniz.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>Cüzdan çifti başına hizmet ücreti sayfanın altında yazar; göndermeden önce bir kez daha kontrol edin</p></figcaption></figure>

## Sonuç ve önemli notlar

* Her çift önce varlığı alıcıya aktarır, sonra ayrı bir hizmet ücreti işlemi öder (o zincirde hizmet ücreti 0 ise yalnızca transfer işlemi olur); iki işlemin ağ ücretini de kaynak cüzdan karşılar.
* Hizmet ücreti ödenemediğinde tokenlar çoktan gönderilmiş olur. Sonuç tablosu «hizmet ücreti gönderilemedi» olarak ayrıca işaretler; yalnızca o işlemi tamamlamanız yeterlidir, çiftin tamamını yeniden göndermeyin.
* Aynı gönderim cüzdanı birden fazla kez yer alamaz, eşzamanlı çalışmada nonce çakışır. Bir cüzdandan birden fazla adrese göndermek istiyorsanız normal toplu gönderimi kullanın.
* ERC-20 gönderirken onay (approve) gerekmez; tokenı kaynak cüzdan doğrudan alıcıya aktarır.
* Özel anahtarlar yalnızca o anki sekmenin belleğinde, yerel imza için tutulur; sunucuya yüklenmez ve form taslağına yazılmaz.
* Yerel coinde «Tüm bakiye» seçildiğinde hizmet ücreti ve ağ ücreti için pay bırakılır, cüzdan işlem gönderemeyecek kadar boşaltılmaz.

## Sıkça sorulan sorular

### S: Normal toplu gönderimden farkı ne?

**C:** Normal toplu gönderimde tek cüzdan birçok adrese gönderir; çoktan çoğa transferde her gönderim cüzdanı yalnızca kendi alıcı adresine karşılık gelir, her transferin kaynak adresi farklıdır.

### S: Özel anahtarlar yükleniyor veya kaydediliyor mu?

**C:** Hayır. Özel anahtarlar yalnızca o anki sekmenin belleğinde, yerel imza için bulunur; sunucuya yüklenmez ve form taslağına kaydedilmez.

### S: USDT gibi tokenları göndermek için önce onay gerekir mi?

**C:** Gerekmez. Tokenı kaynak cüzdan doğrudan alıcıya aktarır, onay istenmez; her kaynak cüzdanda o zincirin ana coininden hizmet ücreti ve ağ ücretini karşılayacak kadar bakiye bulunması yeterlidir.

### S: Ortadaki bir çiftin başarısız olması diğer cüzdanları etkiler mi?

**C:** Etkilemez. Diğer çiftler gönderilmeye devam eder; sonuç tablosu başarılı, başarısız ve işlenmemiş olarak ayrı ayrı gösterilir. Yeniden denemeye tıkladığınızda yalnızca tamamlanmayan çiftler gönderilir, başarılı olanlar tekrar gönderilmez.

### S: Hizmet ücreti nasıl hesaplanır?

**C:** Çift başına alınır, adres sayısına göre toplu indirim uygulanmaz: BNB Chain’de cüzdan çifti başına 0.0005 BNB’dir; ayrıca her çiftin iki işleminin ağ ücretini kaynak cüzdan kendi öder.

### S: Hangi zincirler destekleniyor?

**C:** Sayfanın sağ üstündeki ağ menüsünde geçiş yapabildiğiniz tüm EVM zincirleri kullanılabilir: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer vb. Her zincirin hizmet ücreti o zincirin ana coini üzerinden hesaplanır; ağ değiştirdikten sonra sayfanın altındaki ücret satırı geçerlidir.

## GTokenTool ile bağlantı kurun

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**
