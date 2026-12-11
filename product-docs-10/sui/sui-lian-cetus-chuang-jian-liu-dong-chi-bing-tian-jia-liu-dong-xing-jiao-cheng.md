---
description: "Sui ağında Cetus’ta havuz oluşturma: CLMM havuzu açın ve başlangıç likiditesini ekleyin."
---

# Sui ağında Cetus’ta havuz oluşturma ve likidite ekleme rehberi

Cetus, Sui ekosistemindeki büyük merkeziyetsiz borsalardan (DEX) biridir ve Uniswap V3’e benzer bir mekanizma kullanır; temel protokolü CLMM’dir (konsantre likidite piyasa yapıcı). Bu rehberde Cetus üzerinde likidite havuzu oluşturma ve başlangıç likiditesini ekleme süreci baştan sona anlatılır.

Not: Cetus’ta AMM havuzu oluşturulamaz, yalnızca CLMM havuzu oluşturulabilir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını (yeni adı Slush) kurup yedeğini alın: [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda gas için yeterli SUI bulundurun.
3. İşlem çiftini oluşturacak iki tokenı hazırlayın ve başlangıç likiditesini eklemeye yetecek bakiyeniz olduğunu doğrulayın.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Adımlar

### 1. Cüzdanı bağlayın

Cetus resmi sitesini açın: [https://app.cetus.zone/](https://app.cetus.zone/) ve sağ üstteki **Cüzdan bağla** düğmesine tıklayın.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Kullandığınız cüzdan uygulamasını seçin:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Bağlantı kurulduğunda sağ üstte cüzdan adresi görünür. Sol üstteki **Earn** → **Pools** yolunu izleyin veya doğrudan [https://app.cetus.zone/pools](https://app.cetus.zone/pools) adresini açın:

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Havuz oluşturma sayfasına gidin

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. İşlem çiftini seçin

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

İşlem çiftini düzenleyin: değiştirmek istediğiniz tokena tıklayarak başka bir token seçebilir, token adresini girerek arama yapabilirsiniz. Örnekte SUI ve GToken (kendi oluşturduğunuz token) seçilmiştir.

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Seçimi tamamladıktan sonra continue düğmesine tıklayarak sonraki adıma geçin:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Yatırılacak tutarı belirleyin ve tokenları havuza aktarın

Yatırılacak tutarı belirleyin; bu tokenlar havuz oluşturulduğunda havuza aktarılır:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Oluştur’a tıklayın:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Az önce belirlediğiniz havuz bilgilerini kontrol edin, doğruysa düğmeye tıklayın:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

Tıkladığınızda cüzdan işlem onayı penceresi açılır:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

İşlemi onayladığınızda havuz oluşturma ve likidite ekleme tamamlanır:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Yeni oluşturulan havuzu sorgulayın

İlk adımdaki sayfaya dönün, token adresini girip **Tüm havuzlar**’a tıklayın. Cetus arayüzünde yeni havuzun görünmesi genellikle yaklaşık 3 dakika sürer:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Az önce oluşturduğunuz havuzun bilgilerini sorgulayabilirsiniz:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Sonuç ve önemli notlar

* İşlemi onayladığınızda havuz oluşturulur ve likidite işlem onayı sırasında eklenir.
* Cetus yalnızca CLMM havuzu oluşturur; AMM havuzu gerekiyorsa başka platformları kullanın.
* Yeni oluşturulan havuzun arayüzde görünmesi yaklaşık 3 dakika gecikebilir, bu normaldir.
* Bu akış üçüncü taraf Cetus platformunda gerçekleşir; gas ve havuz oluşturma kuralları için Cetus sayfasındaki bilgiler geçerlidir.

## Sıkça sorulan sorular

### S: Neden AMM havuzu oluşturamıyorum?

**C:** Cetus yalnızca CLMM konsantre likidite havuzlarını destekler, geleneksel AMM havuzlarını desteklemez; AMM havuzu gerekiyorsa AMM destekleyen bir platform kullanın.

### S: Havuzu oluşturdum ama arayüzde görünmüyor?

**C:** Cetus arayüzünde yaklaşık 3 dakikalık bir gecikme vardır; biraz bekleyip token adresini yeniden arayın.

### S: Yatırılan tutar hemen havuza girer mi?

**C:** Evet. Oluşturma işlemi onaylandığında belirlediğiniz tutardaki tokenlar da havuza aktarılır.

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
