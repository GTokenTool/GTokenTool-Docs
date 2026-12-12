---
description: "Kod yazmadan, transfer ücreti olan Token-2022 tokenı oluşturun; ücret oranını, üst sınırı ve çekim adresini kendiniz belirleyin."
---

# Solana SPL Token 2022 ücretli token oluşturma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/createToken)** <!-- tool-cta -->

Token-2022, Solana’nın yeni nesil token standardıdır. Normal SPL tokenlardan farklı olarak sözleşme düzeyinde “transfer ücreti” tanımlanabilir: her token transferinde belirlediğiniz oranda bir ücret otomatik kesilir, bu ücret daha sonra çekim adresi tarafından tahsil edilir ve proje temettüsü, geri alım veya pazarlama gibi amaçlarla kullanılabilir. GTokenTool bu ayarları görsel bir forma dönüştürür; kod yazmanız gerekmez.

Yalnızca ücretsiz, sıradan bir token istiyorsanız [Solana’da tek tıkla token oluşturma rehberi](token-creation.md) sayfasına bakın; ücretlerin nasıl çekileceğini ise [Solana SPL Token 2022 transfer ücretlerini çekme rehberi](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md) anlatıyor.

## Video rehberi

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Önkoşullar

1. Bir bilgisayar veya telefon.
2. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Platformun hizmet ücreti 0.05 SOL’dur. Hesap kirası, ağ ücreti gibi ek kalemlerle birlikte cüzdanınızda 0.05 SOL’dan fazlası bulunmalıdır; yaklaşık 0.07 SOL gerekebilir. Kesin tutar, formu göndermeden önce sayfada görünen değerdir.
4. VPN veya hızlandırıcı uygulamanızı hazırda tutun; bağlantınızın kesintisiz olması gerekir.

## Adımlar

### 1. Phantom cüzdanını bağlayın

Token oluşturma sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

“Cüzdanı bağla”ya tıklayın, cüzdanda bağlantıyı onaylayın ve ağ düğümü olarak **Main** (ana ağ) seçin. Aşağıdaki ekran görüntüsü test ağıyla alınmıştır; gerçek oluşturmada Main’i seçin.

<figure><img src="../../.gitbook/assets/en-soltokb-create-picker.png" alt=""><figcaption><p>Cüzdan seçimi ve ana ağa bağlanma</p></figcaption></figure>

### 2. Token modunu seçin, token bilgilerini ve ücret ayarlarını girin

Önce “Token modu”ndan “Ücretli token”ı seçin, ardından temel token bilgilerini doldurun:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-details.png" alt=""><figcaption><p>Token bilgilerini doldurma</p></figcaption></figure>

**Token adı**: Tokenın adı (ör. GTOKENTOOL). İngilizce, Çince veya ikisinin karışımı olabilir; en fazla 32 karakter.

**Token sembolü**: Tokenın kısa gösterimi (ör. GTOKEN). En fazla 10 karakter.

**Ondalık basamak**: Tokenın ondalık basamak sayısı, varsayılan 9. Ondalık basamak toplam arzın üst sınırını belirler.

**Toplam arz**: Tokenın toplam basım miktarı. 9 basamakta 10 milyarı, 8 basamakta 100 milyarı geçemez; bu şekilde devam eder.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Parametre referansı</p></figcaption></figure>

**Açıklama (isteğe bağlı)**: Tokenın açıklaması.

**Logo**: Tokenın profil görseli; cüzdanlarda ve benzeri yerlerde gösterilir. Görsel boyutu 2 MB’ı aşmamalıdır.

Ardından ücretle ilgili ayarları doldurun:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-rate.png" alt=""><figcaption><p>Transfer ücret oranı ayarları</p></figcaption></figure>

**Transfer ücret oranı**: Her işlem veya transferde alınan ücretin yüzdesi.

**Azami ücret**: Tek bir transferde veya işlemde alınacak ücretin üst sınırı. Boş bırakılırsa varsayılan olarak arz değeri kullanılır.

**Sahiplik adresi**: Tokenın tüm yetkilerini kontrol eden adres; varsayılan olarak bağlı cüzdanın adresidir.

**Çekim cüzdanı adresi**: Tokenın ürettiği ücretleri çekme hakkına sahip adres; varsayılan olarak bağlı cüzdanın adresidir.

### 3. İletişim bilgilerini ekleyin (isteğe bağlı)

Projenin sosyal bağlantılarını göstermek istiyorsanız “`İletişim bilgileri ekle`” anahtarını açın ve gereken alanları doldurun.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>İletişim bilgileri ekleme</p></figcaption></figure>

**Resmi site**: Projenin resmi site bağlantısı.

**Telegram**: Telegram bağlantısı.

**Twitter**: Twitter (X) bağlantısı.

**Discord**: Discord bağlantısı.

### 4. Gelişmiş ayarlar (isteğe bağlı)

{% hint style="warning" %}
Aşağıdaki gelişmiş özellikleri bilmiyorsanız hiçbir alanı doldurmayın veya değiştirmeyin; varsayılan değerlerde bırakın.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltokb-fee-advanced.png" alt=""><figcaption><p>Gelişmiş ayarlar</p></figcaption></figure>

**Yetki devri**: Token yetkilerini başka bir adrese devreder; o adres istediği miktarda token yakabilir veya transfer edebilir.

**Faiz oranı % (0.00 - 100)**: Tokena, tahvil gibi reel dünya varlıklarını taklit eden bir faiz oranı tanımlar; token elde tutulduğu sürece faiz kazanılır. Önce transfer ücret oranı ayarlanmalıdır.

**Transfer edilemez (soulbound token)**: Varsayılan olarak kapalıdır. Açıldığında token başka adreslere devredilemez; genellikle başarı sertifikası türü projelerde kullanılır.

### 5. Gelişmiş seçenekler: vanity sözleşme ve yetki ayarları (isteğe bağlı)

**Vanity sözleşme**: Token sözleşme adresinin görünümünü özelleştirmek istiyorsanız vanity sözleşme özelliğiyle bir adres üretip tokenı bu adresle oluşturabilirsiniz.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Vanity sözleşme üretimi</p></figcaption></figure>

**Yetki ayarları**: Oluşturma sırasında aşağıdaki yetkilerden vazgeçip vazgeçmeyeceğinize karar verirsiniz:

* **Güncelleme yetkisinden vazgeçme**: Vazgeçtikten sonra token meta verileri (ad, sembol, logo vb.) artık değiştirilemez.
* **Dondurma yetkisinden vazgeçme**: Vazgeçtikten sonra token sahiplerinin cüzdanlarındaki tokenlar dondurulamaz.
* **Mint yetkisinden vazgeçme**: Vazgeçtikten sonra yeni token basılamaz ve toplam arz sabitlenir. Mint yetkisinden vazgeçmek genellikle yatırımcıların güvenini artırır.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Yetki ayarları</p></figcaption></figure>

### 6. “Onayla”ya tıklayıp tokenı oluşturun

Tüm bilgileri kontrol edip “`Onayla`” düğmesine tıklayın. Cüzdanda işlem onayı açılır; cüzdanda “`Confirm`”e tıklayarak ücreti ödeyin, oluşturma tamamlanır.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>

### 7. Tokenı görüntüleyin

Oluşturma başarılı olduğunda sayfada bir pencere açılır; token adresi ve işlem hash’i gösterilir. Bunları kopyalayıp saklayın.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Sözleşme adresi ve hash gösterimi</p></figcaption></figure>

Adresi Solana blok gezgininde [https://solscan.io](https://solscan.io) aratarak da token bilgilerine bakabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Blok gezgininde token bilgileri</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfada token adresinin görünmesi ve tokenın Solscan’de bulunması, oluşturmanın tamamlandığı anlamına gelir.
* Transferlerden doğan ücretler kendiliğinden hesabınıza geçmez; çekim cüzdanı adresinden tahsil edilmesi gerekir. Yöntem için [Solana SPL Token 2022 transfer ücretlerini çekme rehberi](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md) sayfasına bakın.
* Güncelleme, dondurma ve mint yetkilerinden vazgeçtikten sonra geri dönüş yoktur; oluşturmadan önce iyice düşünün.
* Anlamadığınız bir nokta olursa resmi Telegram grubumuza katılın: [https://t.me/gtokentool](https://t.me/gtokentool)

## Sıkça sorulan sorular (SSS)

### Q: Solana’da token çıkarmak için sözleşmenin açık kaynak olması gerekir mi?

**A:** Hayır. Solana’daki tokenlar resmi olarak yayınlanmış sözleşmeyle oluşturulan hesaplardır; tüm SPL tokenları aynı sözleşmeyi kullanır.

### Q: Token oluşturduktan sonra cüzdan neden bilinmeyen token gösteriyor veya logoyu göstermiyor?

**A:** Phantom cüzdanının bilgileri bazen gecikir; logo ve token adının görünmesi biraz zaman alabilir. Bu arada token adresini Solana blok gezgininde aratıp kontrol edebilirsiniz.

### Q: Logo yüklemek ücretli mi?

**A:** Hayır. Platform depolama için IPFS kullanır, yükleme ücretsizdir.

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
