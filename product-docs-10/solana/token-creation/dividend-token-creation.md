---
description: "Token-2022 tabanlı temettü tokenı oluşturun: belirlediğiniz transfer ücreti oranı token sahiplerine oransal olarak dağıtılır."
hidden: true
---

# Solana’da temettü dağıtan token oluşturma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/createToken)** <!-- tool-cta -->

Temettü dağıtan tokenlar Token-2022 standardına dayanır: oluşturma sırasında bir transfer ücret oranı belirlersiniz; sonraki her transferde alınan ücret sistem tarafından sahiplerine oransal olarak otomatik dağıtılır ve “işlem yapmak = temettü almak” modeli doğar. Tüm süreç görsel arayüzden tamamlanır, akıllı sözleşme yazmanız gerekmez.

Yalnızca ücret toplayıp bunları kendiniz çekmek istiyorsanız [Solana SPL Token 2022 ücretli token oluşturma rehberi](token-2022-creation.md) sayfasına bakın.

## Video rehberi

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Önkoşullar

1. Bir bilgisayar veya telefon.
2. Bir Solana cüzdanı, örneğin Phantom ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Platformun hizmet ücreti 0.05 SOL’dur. Hesap kirası, ağ ücreti gibi ek kalemlerle birlikte cüzdanınızda 0.05 SOL’dan fazlası bulunmalıdır. Kesin tutar, formu göndermeden önce sayfada görünen değerdir.
4. VPN veya hızlandırıcı uygulamanızı hazırda tutun; Solana ana ağına bağlanırken bağlantınız stabil olmalıdır.

## Adımlar

### 1. Phantom cüzdanını bağlayın

Token oluşturma sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

“Cüzdanı bağla”ya tıklayın, cüzdanda bağlantıyı onaylayın ve ağ düğümü olarak **Main** (ana ağ) seçin. Aşağıdaki ekran görüntüsü test ağıyla alınmıştır; gerçek oluşturmada Main’i seçin.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>Cüzdanı bağlama ve ağ seçimi</p></figcaption></figure>

### 2. Token modunu seçin, token bilgilerini ve ücret ayarlarını girin

Önce “Token modu”ndan “Temettü”yü seçin, ardından temel token bilgilerini doldurun:

{% hint style="warning" %}
“Temettü”yü seçtiğinizde sayfa şu uyarıyı gösterir: bu token yalnızca Raydium V3 borsasında desteklenir, diğer DApp’lerde çalışmaz; lütfen dikkatli kullanın.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>Temel token bilgilerini doldurma</p></figcaption></figure>

**Token adı**: Tokenın adı (ör. GTOKEN). İngilizce, Çince veya ikisinin karışımı olabilir; en fazla 32 karakter.

**Token sembolü**: Tokenın kısa gösterimi (ör. G). En fazla 10 karakter.

**Ondalık basamak**: Tokenın ondalık basamak sayısı, varsayılan 9. Ondalık basamak toplam arzın üst sınırını belirler.

**Toplam arz**: Tokenın toplam basım miktarı. 9 basamakta 10 milyarı, 8 basamakta 100 milyarı geçemez; bu şekilde devam eder.

**Açıklama (isteğe bağlı)**: Tokenın açıklaması.

**Logo**: Tokenın profil görseli; cüzdanlarda ve benzeri yerlerde gösterilir. Görsel boyutu 2 MB’ı aşmamalıdır.

Ardından ücretle ilgili ayarları doldurun:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>Transfer ücret oranı ayarları</p></figcaption></figure>

**Transfer ücret oranı**: Her işlem veya transferde alınan ücretin yüzdesi.

**Azami ücret**: Tek bir transferde veya işlemde alınacak ücretin üst sınırı.

**Yetki cüzdanı adresi**: Tokenın tüm yetkilerini kontrol eden adres; varsayılan olarak bağlı cüzdanın adresidir.

### 3. İletişim bilgilerini ekleyin (isteğe bağlı)

Projenin sosyal bağlantılarını göstermek istiyorsanız “`İletişim bilgileri ekle`” anahtarını açın ve gereken alanları doldurun.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>İletişim bilgileri ekleme</p></figcaption></figure>

**Resmi site**: Projenin resmi site bağlantısı.

**Telegram**: Telegram bağlantısı.

**Twitter**: Twitter (X) bağlantısı.

**Discord**: Discord bağlantısı.

### 4. Gelişmiş ayarlar (isteğe bağlı)

{% hint style="warning" %}
Aşağıdaki gelişmiş özellikleri bilmiyorsanız hiçbir alanı doldurmayın veya değiştirmeyin; varsayılan değerlerde bırakın.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>Gelişmiş ayarlar</p></figcaption></figure>

**Yetki devri**: Token yetkilerini başka bir adrese devreder; o adres istediği miktarda token yakabilir veya transfer edebilir.

**Faiz oranı % (0.00 - 100)**: Tokena, tahvil gibi reel dünya varlıklarını taklit eden bir faiz oranı tanımlar; token elde tutulduğu sürece faiz kazanılır. Önce transfer ücret oranı ayarlanmalıdır.

**Transfer edilemez (soulbound token)**: Varsayılan olarak kapalıdır. Açıldığında token başka adreslere devredilemez; genellikle başarı sertifikası türü projelerde kullanılır.

### 5. Gelişmiş seçenekler: vanity sözleşme ve yetki ayarları (isteğe bağlı)

**Vanity sözleşme**: Token sözleşme adresinin görünümünü özelleştirmek istiyorsanız vanity sözleşme özelliğiyle bir adres üretip tokenı bu adresle oluşturabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>Vanity sözleşme üretimi</p></figcaption></figure>

**Yetki ayarları**: Oluşturma sırasında aşağıdaki yetkilerden vazgeçip vazgeçmeyeceğinize karar verirsiniz:

* **Güncelleme yetkisinden vazgeçme**: Vazgeçtikten sonra token meta verileri (ad, sembol, logo vb.) artık değiştirilemez.
* **Dondurma yetkisinden vazgeçme**: Vazgeçtikten sonra token sahiplerinin cüzdanlarındaki tokenlar dondurulamaz.
* **Mint yetkisinden vazgeçme**: Vazgeçtikten sonra yeni token basılamaz ve toplam arz sabitlenir. Mint yetkisinden vazgeçmek genellikle yatırımcıların güvenini artırır.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>Yetki ayarları</p></figcaption></figure>

### 6. “Confirm”e tıklayıp tokenı oluşturun

Tüm bilgileri kontrol edip “`Confirm`” düğmesine tıklayın. Cüzdanda işlem onayı açılır; cüzdanda “`Confirm`”e tıklayarak ücreti ödeyin, oluşturma tamamlanır.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>

### 7. Tokenı görüntüleyin

Oluşturma başarılı olduğunda sayfada önce “çekim cüzdanı adresi” penceresi, ardından token adresi görünür.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Çekim cüzdanının özel anahtarının gösterimi</p></figcaption></figure>

{% hint style="danger" %}
“Çekim cüzdanı adresi” penceresinde çekim cüzdanının özel anahtarı gösterilir ve yalnızca bir kez görünür. Kopyalayıp güvenle saklayın, kimseye göndermeyin; kaydettikten sonra pencereyi kapatmak için “Onayla”ya tıklayın.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Token sözleşme adresinin gösterimi</p></figcaption></figure>

Ardından “`Tokenları yönet`” bölümüne girip temettü tokenları listesinde yeni oluşturduğunuz tokenı bulabilir ve sonraki işlemleri oradan yönetebilirsiniz; sayfanın üstündeki arama kutusuna token adresini yazarak da doğrudan bulabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Token listesi</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Token arama sonucu</p></figcaption></figure>

Token adresini Solana blok gezgininde [https://solscan.io](https://solscan.io) aratarak da bilgilere bakabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Blok gezgininde token bilgileri</p></figcaption></figure>

## Sonuç ve önemli notlar

* Pencerede token adresinin görünmesi ve tokenın “Tokenları yönet” bölümündeki temettü tokenları listesinde ya da Solscan’de bulunması, oluşturmanın tamamlandığı anlamına gelir.
* Çekim cüzdanının özel anahtarı yalnızca bir kez gösterilir; pencereyi kapatmadan önce saklayın.
* Temettü dağıtan tokenlar yalnızca Raydium V3 borsasında desteklenir, diğer DApp’lerde çalışmaz.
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
