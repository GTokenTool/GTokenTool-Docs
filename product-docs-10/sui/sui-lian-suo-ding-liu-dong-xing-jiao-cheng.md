---
description: "Sui ağında likidite kilitleme: LP tokenlarını kara delik adresine göndererek kalıcı olarak kilitleyin."
---

# Sui ağında likidite kilitleme rehberi

Likiditeyi kilitlemenin yolu, likidite havuzunun LP tokenlarını kara delik adresine göndermektir; böylece kimse bu tokenları sonradan geri alamaz ve topluluğa likiditenin çekilmeyeceği kanıtlanır. Bu rehberde cüzdandan doğrudan gönderme yöntemi anlatılır; işlemden önce ağın doğru olduğundan ve bakiyenin gas ödemeye yettiğinden emin olun.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını (yeni adı Slush) kurup yedeğini alın: [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanda kilitlenecek LP tokenları bulunsun (likidite eklendikten sonra alınan yeni tokenlar).
3. Cüzdanda gas için yeterli SUI bulundurun.
4. Kara delik adresini doğrulayın: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Adımlar

### 1. Cüzdanı açın ve gönderme ekranına girin

Cüzdanı açın, `send` düğmesine tıklayın ve likidite ekledikten sonra aldığınız LP tokenını bulun.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Göndereceğiniz LP tokenını seçin

Kilitlemek istediğiniz LP tokenını seçin ve `Next Step` düğmesine tıklayın.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Kara delik adresini girin

Alıcı adres alanına kara delik adresini (önkoşullar bölümünde) girin ve `Next Step` düğmesine tıklayın.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Miktarı seçin ve onaylayın

Göndereceğiniz miktarı (yani kilitlenecek likidite oranını) seçin, `confirm` düğmesine tıklayın ve cüzdanda işlemi onaylayın.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Dikkat: Bu işlem geri alınamaz.** Kara delik adresine gönderilen LP tokenları sonsuza dek geri alınamaz.
{% endhint %}

## Sonuç ve önemli notlar

* İşlem onaylandığında LP tokenları kara delik adresine geçer ve likidite kalıcı olarak kilitlenir.
* Kilitleme **geri alınamaz**; imzalamadan önce tokenı ve miktarı doğrulayın.
* Kara delik adresi tamamen sıfırlardan oluşur ve hiçbir özel anahtar bu adresi kontrol edemez; adresi doğru girdiğinizden emin olun.
* Kilitleme yalnızca LP tokenlarının sahipliğini etkiler, havuzun işlem işlevini değiştirmez.

## Sıkça sorulan sorular

### S: Kilitledikten sonra kilidi açabilir miyim?

**C:** Hayır. Kara delik adresinin özel anahtarı yoktur, gönderilen tokenlar sonsuza dek geri alınamaz.

### S: Kilitlenecek oranı nasıl kontrol ederim?

**C:** Gönderilen miktarla belirlenir; tüm LP tokenlarını gönderirseniz %100 kilitlenir, bir kısmını gönderirseniz o oran kadar kilitlenir.

### S: Kilitlemeden sonra havuzda işlem yapılabilir mi?

**C:** Evet. Kilitleme yalnızca LP tokenlarının geri alınmasını kısıtlar, havuzdaki normal takas işlemlerini etkilemez.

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
