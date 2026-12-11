---
description: "Sui ağında Cetus’ta likidite ekleme ve çıkarma: mevcut havuzdaki pozisyonunuzu artırın veya azaltın."
---

# Sui ağında Cetus’ta likidite ekleme ve çıkarma rehberi

Bu rehberde Cetus’taki mevcut bir likidite havuzuna likidite ekleme ve havuzdan likidite çıkarma işlemleri anlatılır. İşleme başlamadan önce cüzdanın doğru ağa bağlı olduğundan ve bakiyenin gas ödemeye yettiğinden emin olun.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını (yeni adı Slush) kurup yedeğini alın: [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanı ana ağa geçirin ve gas için yeterli SUI bulundurun.
3. Likidite eklemek istediğiniz tokenları hazırlayın veya havuzda zaten bir pozisyonunuz olsun.

## Adımlar

### 1. Havuzu görüntüleyin

[https://app.cetus.zone/pools](https://app.cetus.zone/pools) adresini açın:

{% embed url="https://app.cetus.zone/pools" %}

İlgili token adresini girin ve **Tüm havuzlar**’a tıklayın:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Oluşturulan havuz bilgilerini sorgulayabilirsiniz; havuz ayrıntı sayfasına gitmek için ilgili satıra tıklayın:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. Likidite ekleyin

Genellikle varsayılan kayma (slippage) değerini kullanmanız yeterlidir. Eklemek istediğiniz likidite tutarını seçin, likidite ekle düğmesine tıklayın ve açılan cüzdan penceresinde işlemi onaylayarak eklemeyi tamamlayın.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. Likiditeyi çıkarın

Genellikle varsayılan kayma değerini kullanmanız yeterlidir; belirli bir miktar (geri almak istediğiniz token miktarı) girebilir veya yüzdeye göre çıkarma yapabilirsiniz.

Seçimi tamamladıktan sonra alttaki düğmeye tıklayın ve cüzdanda işlemi onaylayarak çıkarma işlemini tamamlayın.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## Sonuç ve önemli notlar

* Cüzdanda işlem onaylandığında ekleme veya çıkarma anında zincire yazılır; pozisyon değişimini Cetus havuz sayfasında görebilirsiniz.
* Cüzdanın ağının havuzun ağıyla aynı olduğundan ve bakiyenin gas ödemeye yettiğinden emin olun.
* Bu akış üçüncü taraf Cetus platformunda gerçekleşir; kayma, ücret kademesi ve kurallar için Cetus sayfasındaki bilgiler geçerlidir.
* Likiditeyi çıkarmadan önce miktarı ve yüzdeyi kontrol edin; zincir üstü işlem onaylandıktan sonra geri alınamaz.

## Sıkça sorulan sorular

### S: Likidite ekleme başarısız olursa ne yapmalıyım?

**C:** Genellikle bakiye yetersizdir, ağlar uyuşmuyordur veya kayma çok düşük ayarlanmıştır; bakiyeyi tamamlayın, ağı değiştirin ya da kaymayı biraz yükseltip yeniden deneyin.

### S: Likiditenin yalnızca bir kısmını çıkarabilir miyim?

**C:** Evet. Belirli bir miktara veya yüzdeye göre çıkarma desteklenir.

### S: Gelen token miktarı neden beklediğimden farklı?

**C:** Havuz fiyatı ve kaymadan etkilenir; gerçek sonuç zincir üstü işlem sonucuna göre belirlenir.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarını görüntüle](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna git](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu herhangi bir zamanda, herhangi bir nedenle, tamamen kendi takdirine bağlı olarak ve önceden bildirimde bulunmaksızın değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya promosyon için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
