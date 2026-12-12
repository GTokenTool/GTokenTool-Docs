---
description: "Kod yazmadan Solana’da tek tıkla SPL token oluşturun; vanity sözleşme adresi üretme desteğiyle."
---

# Solana’da tek tıkla token oluşturma rehberi (vanity adres üretilebilir)

**[Aracı aç](https://sol.gtokentool.com/tr/Token/createToken)** <!-- tool-cta -->

GTokenTool’un tek tıkla token oluşturma aracı, SPL token oluşturmayı görsel bir forma dönüştürür: adı, sembolü, ondalık basamağı ve arzı girip logoyu yükleyin; onayladığınızda tokenınız Solana’da yayınlanır, kod yazmanız gerekmez. Araç ayrıca “vanity” sözleşme adresi üretmenize ve oluşturma sırasında güncelleme, dondurma ve mint yetkilerinden vazgeçip vazgeçmeyeceğinizi seçmenize olanak tanır.

Bu sayfa standart SPL tokenını ele alır. Transfer ücreti olan bir token istiyorsanız [Solana SPL Token 2022 ücretli token oluşturma rehberi](token-2022-creation.md) sayfasına bakın.

## Video rehberi

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Platformun hizmet ücreti 0.05 SOL’dur. Hesap kirası, ağ ücreti gibi ek kalemlerle birlikte cüzdanınızda 0.05 SOL’dan fazlası bulunmalıdır; yaklaşık 0.07 SOL veya daha fazlası gerekebilir. Kesin tutar, formu göndermeden önce sayfada görünen değerdir.
3. VPN veya hızlandırıcı uygulamanızı hazırda tutun; bağlantınızın kesintisiz olması gerekir.
4. Token logosu ve ilgili bilgiler (ad, sembol, arz, açıklama, sosyal bağlantılar vb.).
5. Telefondan token çıkaracaksanız Phantom veya OKX Web3 cüzdanını kullanın, TP cüzdanını kullanmayın: TP cüzdanı logo yükleyemiyor.

## Adımlar

### 1. Phantom cüzdanını bağlayın

Token oluşturma sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

“Cüzdanı bağla”ya tıklayın, cüzdanda bağlantıyı onaylayın ve ağ düğümü olarak **Main** (ana ağ) seçin. Bağlantı kurulduğunda sağ üstte cüzdan adresiniz görünür. Aşağıdaki ekran görüntüsü test ağıyla alınmıştır; gerçek işlemde Main’i seçin.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Cüzdanı bağlama</p></figcaption></figure>

### 2. Token modunu seçin, token bilgilerini girip logoyu yükleyin

Önce “Token modu”ndan modu seçin (bu sayfada standart SPL token oluşturuyoruz, “Standart token”ı seçin), ardından token bilgilerini aşağıdaki gibi doldurun:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Token bilgilerini doldurma</p></figcaption></figure>

**Token adı**: Tokenın adı (ör. GTokenTool). İngilizce, Çince veya ikisinin karışımı olabilir; en fazla 32 karakter.

**Token sembolü**: Tokenın kısa gösterimi, yani sembolü (ör. GTT). En fazla 10 karakter.

**Ondalık basamak**: Tokenın en küçük biriminin kaç basamağa kadar bölünebileceğini belirler. SPL tokenlarda üst sınır 9’dur; yaygın ayarlar 6 (kullanım amaçlı tokenlar) ve 9’dur (yüksek hassasiyetli uygulamalar), 0 ise genellikle NFT’ler için kullanılır. Aşağıdaki tabloyu örnek alabilirsiniz:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Ondalık basamak referansı</p></figcaption></figure>

**Toplam arz**: Tokenın toplam basım miktarı. Üst sınır ondalık basamağa bağlıdır: 9 basamakta 10 milyarı, 8 basamakta 100 milyarı geçemez; bu şekilde devam eder.

**Açıklama (isteğe bağlı)**: Tokenın açıklaması.

**Logo**: Tokenın profil görseli; cüzdanlarda ve benzeri yerlerde gösterilir. Görsel boyutu 2 MB’ı aşmamalıdır.

### 3. İletişim bilgilerini ekleyin (isteğe bağlı)

Projenin sosyal bağlantılarını göstermek istiyorsanız “`İletişim bilgileri ekle`” anahtarını açın ve gereken alanları doldurun; kullanmadığınız alanları boş bırakabilirsiniz.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>İletişim bilgileri ekleme</p></figcaption></figure>

**Resmi site**: Projenin resmi site bağlantısı.

**Telegram**: Telegram bağlantısı.

**Twitter**: Twitter (X) bağlantısı.

**Discord**: Discord bağlantısı.

### 4. Gelişmiş ayarlar (isteğe bağlı)

**Vanity sözleşme**: Token sözleşme adresinin görünümünü özelleştirmek istiyorsanız vanity sözleşme özelliğiyle bir adres üretip tokenı bu adresle oluşturabilirsiniz.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Vanity sözleşme üretimi</p></figcaption></figure>

**Yetki ayarları**: Burada oluşturma sırasında tokenın güncelleme, dondurma ve mint yetkilerinden vazgeçip vazgeçmeyeceğinize, ayrıca tokenın başka bir adrese basılıp basılmayacağına karar verirsiniz.

* **Güncelleme yetkisinden vazgeçme**: Vazgeçtikten sonra token meta verileri (ad, sembol, logo vb.) artık değiştirilemez.
* **Dondurma yetkisinden vazgeçme**: Vazgeçtikten sonra token sahiplerinin cüzdanlarındaki tokenlar dondurulamaz.
* **Mint yetkisinden vazgeçme**: Vazgeçtikten sonra yeni token basılamaz ve toplam arz sabitlenir. Mint yetkisinden vazgeçmek genellikle yatırımcıların güvenini artırır.
* **Belirtilen adrese basma**: Token, oluşturma cüzdanı yerine girdiğiniz adrese basılır.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Gelişmiş ayarlar</p></figcaption></figure>

{% hint style="warning" %}
Yetkilerden vazgeçme geri alınamaz. Sonradan Raydium’da likidite eklemeyi planlıyorsanız dondurma ve mint (ek basım) yetkilerinden vazgeçmeniz gerekir; güncelleme yetkisi size kalmıştır, vazgeçerseniz meta verileri bir daha değiştiremezsiniz.
{% endhint %}

### 5. “Confirm”e tıklayıp tokenı oluşturun

Tüm bilgileri kontrol edip “`Confirm`” düğmesine tıklayın. Cüzdanda işlem onayı açılır; cüzdanda “`Confirm`”e tıklayarak ücreti ödeyin, oluşturma tamamlanır.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>

### 6. Token bilgilerini görüntüleyin

Oluşturma başarılı olduğunda sayfada bir pencere açılır ve token adresi gösterilir; adresi kopyalayıp saklayın. Adresi Solana blok gezgininde [https://solscan.io](https://solscan.io) aratarak da token bilgilerine bakabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Blok gezgininde token bilgileri</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfada token adresinin görünmesi ve tokenın Solscan’de bulunması, oluşturmanın tamamlandığı anlamına gelir. Ardından isterseniz likidite havuzu oluşturabilirsiniz; token o zaman işlem görmeye başlar.
* Cüzdanda bir süre “bilinmeyen token” olarak görünmesi veya logonun gösterilmemesi normaldir; genellikle cüzdan bilgilerinin gecikmeli güncellenmesinden kaynaklanır. Ayrıntılar için aşağıdaki SSS bölümüne bakın.
* Güncelleme, dondurma ve mint yetkilerinden vazgeçtikten sonra geri dönüş yoktur. Hâlâ token basmanız gerekiyorsa oluşturma sırasında mint yetkisini elinizde tutun.

## Sıkça sorulan sorular (SSS)

### Q: Solana’da token çıkarmak için sözleşmenin açık kaynak olması gerekir mi?

**A:** Hayır. Solana’daki tokenlar resmi olarak yayınlanmış sözleşmeyle oluşturulan hesaplardır; tüm SPL tokenları aynı sözleşmeyi kullanır.

### Q: Token oluşturduktan sonra cüzdan neden bilinmeyen token gösteriyor veya logoyu göstermiyor?

**A:** Phantom cüzdanının bilgileri bazen gecikir; logo ve token adının görünmesi biraz zaman alabilir. Bu arada token adresini Solana blok gezgininde aratıp kontrol edebilirsiniz.

### Q: Hangi durumlarda yetkilerden vazgeçmek gerekir?

**A:** Raydium’da likidite ekleyecek tokenlarda dondurma ve mint (ek basım) yetkilerinden vazgeçilmelidir. Meta veri güncelleme yetkisinden vazgeçip vazgeçmemek size bağlıdır; vazgeçerseniz meta verileri artık değiştiremezsiniz.

### Q: Logo yüklemek ücretli mi?

**A:** Hayır. Platform depolama için IPFS kullanır, yükleme ücretsizdir.

### Q: Token logosu görünmüyorsa ne yapmalıyım?

**A:** Token, cüzdanın görüntüleme koşullarını karşılamıyor olabilir. Kullanıcıların logoyu görebilmesi için tokenın CoinGecko veya Birdeye.so’da listelenmesi gerekir. Phantom, verimlilik ve kaynak kullanımı nedeniyle her tokenın logosunu göstermez; bu özellikle yeni tokenlar ile TVL’si veya piyasa değeri düşük tokenlar için geçerlidir.

### Q: Token sembolü nedir?

**A:** Token sembolü tokenın kısa kimliğidir; genellikle SOL veya USDC gibi birkaç büyük harften oluşur ve oluşturma sayfasındaki “Token sembolü” alanına karşılık gelir.

### Q: Ondalık basamak nedir, nasıl girilir?

**A:** Ondalık basamak, tokenın bölünebileceği en küçük birimi tanımlar. SPL tokenlarda üst sınır 9’dur; yaygın ayarlar 6 (kullanım amaçlı tokenlar) ve 9’dur (yüksek hassasiyetli uygulamalar), 0 ise genellikle NFT’lerde kullanılır.

### Q: Meta veri güncelleme yetkisinden neden vazgeçilir?

**A:** Vazgeçildiğinde tokenın temel özellikleri (ad, sembol, görsel vb.) artık değiştirilemez. Bu genellikle projenin şeffaflığını güçlendirmek ve proje ekibinin token bilgilerini bir daha değiştirmeyeceğini göstermek için yapılır.

### Q: Dondurma yetkisinden vazgeçmek ne demek?

**A:** Dondurma yetkisinden vazgeçildiğinde oluşturucu artık hiçbir sahibin tokenını donduramaz veya dondurmayı kaldıramaz; kullanıcıların tokena güveni de artar.

### Q: Mint yetkisinden vazgeçmek ne demek?

**A:** Mint yetkisinden vazgeçildiğinde token arzı tamamlandıktan sonra yeni basım yapılamaz; arz sabitlenir ve enflasyonun önüne geçilir.

### Q: Oluşturduğum tokenın güvenliğini nasıl sağlarım?

**A:** GTokenTool’un token oluşturma aracı Solana ağının standart güvenlik uygulamalarını izler. Token güvenliğinin anahtarı özel anahtarınızı korumak ve güvenmediğiniz üçüncü taraflarla paylaşmamaktır.

### Q: Token oluşturmak ne kadar sürer?

**A:** Genellikle birkaç dakika. Tüm bilgileri girip ücreti ödedikten sonra token neredeyse anında Solana ağında geçerli olur.

### Q: Solana SPL tokenında ek basım yapılabilir mi?

**A:** Evet, oluşturma sırasında mint yetkisini elinizde tuttuysanız yapılabilir. Bu yetkiden vazgeçtiyseniz artık basım yapamazsınız.

### Q: Ağ ücreti (gas) yetmezse ne yapmalıyım?

**A:** Platformun hizmet ücreti 0.05 SOL’dur. Token ve ilgili hesapların oluşturulması için ayrıca hesap kirası, ağ ücreti gibi ek kalemler ödenir; toplam yaklaşık 0.13 SOL’u bulabilir. Cüzdan bakiyenizin yeterli olduğundan emin olun. Bu sabit bir toplam değildir; kesin tutar formu göndermeden önce sayfada görünen değerdir.

### Q: Token transfer edilemiyorsa ne yapmalıyım?

**A:** Alıcı tarafın önce ilişkili Token Account’u (token hesabı) oluşturması gerekir (bu hesap `spl-token create-account` ile oluşturulabilir).

### Q: Yanlışlıkla yetkilerden vazgeçtim, ne yapabilirim?

**A:** Yetkilerden vazgeçme geri alınamaz. Örneğin mint yetkisini (mint authority) yanlışlıkla iptal ettiyseniz artık token basamazsınız; bu yüzden işlem öncesinde planınızı netleştirin.

### Q: CoinMarketCap gibi platformlarda simge ve bilgileri göstermek için ne yapmak gerekir?

**A:** Token meta verilerini Metaplex üzerinden yüklemeniz gerekir.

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
