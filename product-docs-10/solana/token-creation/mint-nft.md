---
description: "Solana’da NFT oluşturun: NFT modunu seçin, görseli yükleyin, ad ve açıklamayı girin, yetkileri belirleyin."
---

# Solana’da NFT oluşturma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/createToken)** <!-- tool-cta -->

GTokenTool’un NFT oluşturma özelliği Solana’da NFT (değiştirilemez token) basmak için kullanılır: görseli yükleyin, adı, sembolü ve açıklamayı girin; onayladığınızda zincir üstünde benzersiz bir dijital koleksiyon parçası oluşur. Araç Metaplex’in resmi standardına uygundur; protokol ayrıntılarını bilmeniz veya kod yazmanız gerekmez.

Dijital sanatçıların eser yayınlaması, proje ekiplerinin NFT bilet veya üyelik kartı hazırlaması ve sıradan kullanıcıların kendi zincir üstü hatıra eşyalarını basması için uygundur. Arayüzü adım adım ekran görüntüleriyle takip etmek istiyorsanız [Solana’da nasıl NFT oluşturulur](solana-mint-nft.md) sayfasına bakabilirsiniz.

## Video rehberi

{% embed url="https://youtu.be/6ZC8B5t1Qb8?si=qwP-sdUb3izH-Psy" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Platformun hizmet ücreti 0.05 SOL’dur. Hesap kirası, ağ ücreti gibi ek kalemlerle birlikte cüzdanınızda 0.05 SOL’dan fazlası bulunmalıdır; yaklaşık 0.07 SOL gerekebilir. Kesin tutar, formu göndermeden önce sayfada görünen değerdir.
3. VPN veya hızlandırıcı uygulamanızı hazırda tutun; bağlantınızın kesintisiz olması gerekir.
4. NFT görseli (logo olarak yüklenecek) ve ilgili bilgiler.
5. Telefondan işlem yapacaksanız Phantom veya OKX Web3 cüzdanını kullanın, TP cüzdanını kullanmayın: TP cüzdanı logo yükleyemiyor.

## Adımlar

### 1. Phantom cüzdanını bağlayın

Token oluşturma sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

“Cüzdanı bağla”ya tıklayın, cüzdanda bağlantıyı onaylayın ve ağ düğümü olarak **Main** (ana ağ) seçin. Aşağıdaki ekran görüntüsü test ağıyla alınmıştır; gerçek oluşturmada Main’i seçin.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Cüzdanı bağlama ve ana ağ seçimi</p></figcaption></figure>

### 2. NFT modunu seçin, NFT bilgilerini girin

“Token modu”ndan “NFT”yi seçin; sayfa NFT alanlarına geçer. NFT görselini yükledikten sonra aşağıdaki bilgileri doldurun:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>NFT modunu seçme</p></figcaption></figure>

**NFT adı**: NFT’nin adı, en fazla 32 karakter.

**NFT sembolü**: NFT’nin kısa gösterimi, en fazla 10 karakter.

**NFT açıklaması**: Bu NFT’nin tanıtımı.

### 3. İletişim bilgilerini ekleyin (isteğe bağlı)

Projenin sosyal bağlantılarını göstermek istiyorsanız “`İletişim bilgileri ekle`” anahtarını açın ve gereken alanları doldurun.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>İletişim bilgileri ekleme</p></figcaption></figure>

**Resmi site**: Projenin resmi site bağlantısı.

**Telegram**: Telegram bağlantısı.

**Twitter**: Twitter (X) bağlantısı.

**Discord**: Discord bağlantısı.

### 4. Gelişmiş seçenekleri ayarlayın (isteğe bağlı)

Gelişmiş seçenekleri açtığınızda oluşturma sırasında aşağıdaki yetkilerden vazgeçip vazgeçmeyeceğinize karar verebilirsiniz:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Yetki ayarları</p></figcaption></figure>

* **Güncelleme yetkisinden vazgeçme**: Vazgeçtikten sonra NFT’nin meta verileri (ad, sembol, görsel vb.) artık değiştirilemez.
* **Dondurma yetkisinden vazgeçme**: Vazgeçtikten sonra token sahiplerinin cüzdanlarındaki tokenlar dondurulamaz.
* **Mint yetkisinden vazgeçme**: Vazgeçtikten sonra daha fazla arz basılamaz.

### 5. “Confirm”e tıklayıp NFT’yi oluşturun

Tüm bilgileri kontrol edip “`Confirm`” düğmesine tıklayın. Cüzdanda işlem onayı açılır; cüzdanda “`Confirm`”e tıklayarak ücreti ödeyin, oluşturma tamamlanır.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>

### 6. NFT bilgilerini görüntüleyin

Oluşturma başarılı olduğunda sayfa NFT’nin token sözleşme adresini gösterir; kopyalamak için tıklayabilirsiniz.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Sözleşme adresinin gösterimi</p></figcaption></figure>

Ardından “`Tokenları yönet`” bölümüne girip NFT listesinde yeni oluşturduğunuz NFT’yi bulabilir ve sonraki işlemleri oradan yönetebilirsiniz; sayfanın üstündeki arama kutusuna sözleşme adresini yazarak da doğrudan bulabilirsiniz. Adresi Solana blok gezgininde [https://solscan.io](https://solscan.io) aratarak da bilgilere bakabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Blok gezgininde token bilgileri</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfada sözleşme adresinin görünmesi ve NFT’nin “Tokenları yönet” bölümündeki NFT listesinde ya da Solscan’de bulunması, oluşturmanın tamamlandığı anlamına gelir.
* Yetkilerden vazgeçtikten sonra geri dönüş yoktur; oluşturmadan önce iyice düşünün.

## Sıkça sorulan sorular (SSS)

### Q: Solana’da NFT oluşturmak için sözleşmenin açık kaynak olması gerekir mi?

**A:** Hayır. Solana’daki tokenlar resmi olarak yayınlanmış sözleşmeyle oluşturulan hesaplardır; tüm SPL tokenları aynı sözleşmeyi kullanır.

### Q: Oluşturduktan sonra cüzdan neden bilinmeyen token gösteriyor veya görseli göstermiyor?

**A:** Phantom cüzdanının bilgileri bazen gecikir; logo ve adın görünmesi biraz zaman alabilir. Önce sözleşme adresini Solana blok gezgininde aratıp kontrol edebilirsiniz.

### Q: Görsel yüklemek ücretli mi?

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
