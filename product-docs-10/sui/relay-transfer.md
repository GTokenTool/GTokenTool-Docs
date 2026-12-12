---
description: "Sui ağında aktarmalı transfer: çok kademeli yeni cüzdanlarla zincir üstü para akışını gizleyin."
---

# Sui ağında aktarmalı transfer rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/batchTool/batchTransfer/relay)** <!-- tool-cta -->

GTokenTool toplu dağıtım aracının **aktarmalı transfer** modu, **çok kademeli yeni cüzdanlar** üzerinden SUI’yi kaynak cüzdandan kademe kademe nihai alıcı adrese aktarır; böylece nihai adres ile kaynak adres doğrudan ilişkilendirilmez. Aktarma yalnızca SUI için geçerlidir ve aktarma sayısı 1–500 atlama arasında ayarlanabilir.

Hizmet ücreti aktarma adresi sayısına ve atlama sayısına göre hesaplanır (sayfadaki örnek: her 100 aktarma adresi için yaklaşık 10 SUI); her atlama için ayrıca ağ ücreti (gas) payı gerekir. Hesabınıza ulaşan tutar girdiğiniz tutardan düşük olur; sayfadaki tahmin geçerlidir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Kaynak cüzdan (bağlı) veya kaynak cüzdanın özel anahtarı.
3. Yeterli SUI: tutar + hizmet ücreti + her atlama için gas.
4. Nihai alıcı adres.

## Adımlar

### 1. Aktarmalı transfer sayfasını açın

Aktarmalı transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın; sağdaki **Bu modül** alanından da bu sayfaya geçebilirsiniz. Sayfa **oluştur → gözden geçir → aktar** olmak üzere üç adımda ilerler.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Kaynağı ve tokenı seçin

* **Kaynak**: **Cüzdan** (bağlı cüzdan) veya **Özel anahtar** seçeneğini belirleyin;
* **Token**: Aktarma yalnızca SUI için desteklenir.

### 3. Tutarı ve aktarma sayısını girin

* **Tutar**: İlk aktarma cüzdanına girecek miktar;
* **Aktarma sayısı**: 10 / 50 / 100 / 200 / 500 seçenekleri veya özel değer (1–500). Sayı arttıkça süre ve gas maliyeti de artar.

### 4. Nihai alıcı adresi girin ve tahmini görün

Nihai alıcı adresi (kalan SUI’nin gönderileceği son adres) girin; sayfada tahminler görünür:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Aktarma ayarları ve tahmin"><figcaption><p>Aktarma ayarları: kaynak, tutar, sayı, alıcı adres ve tahmin</p></figcaption></figure>

* **Hizmet ücreti**: Aktarma adresi ve atlama sayısına göre hesaplanır;
* **Gas kesintisi**: Zincirdeki gerçek gas’a göre;
* **Ulaşacak maksimum tutar**: Her aktarmada gerçek gas düşüldükten sonra kalan tutar.

### 5. Aktarma adreslerini oluşturun ve kademeli olarak aktarın

**Aktarma adreslerini oluştur**’a tıklayın; tarayıcı kademeli aktarma cüzdanlarını yerel olarak oluşturur. Transfer başlamadan önce aktarma cüzdanlarının özel anahtarlarını dışa aktarıp güvenli bir yerde saklayın; ardından sayfadaki yönlendirmelerle her adımı imzalayarak aktarmayı tamamlayın.

## Sonuç ve önemli notlar

* Her aktarma adımında gerçek gas düşülür ve hesaba ulaşan tutar girdiğiniz tutardan düşük olur; atlama sayısı arttıkça gas da artar.
* Aktarma cüzdanları yerel olarak oluşturulur; başlamadan önce özel anahtarlarını mutlaka dışa aktarıp saklayın, aksi halde geri alınamaz.
* Hizmet ücreti aktarma adresi sayısı ve atlama sayısına göre hesaplanır (sayfadaki örnek: her 100 aktarma adresi için yaklaşık 10 SUI); sayfadaki tahmin geçerlidir.
* Yalnızca SUI desteklenir; kaynak cüzdan bakiyesi yetersizse işlem yarıda başarısız olabilir.

## Sıkça sorulan sorular

### S: Aktarma nasıl ücretlendiriliyor?

**C:** Aktarma adresi sayısı ve atlama sayısına göre (her 100 aktarma adresi için yaklaşık 10 SUI); her atlama için ayrıca ağ ücreti (gas) payı gerekir. Hesaba ulaşan tutar girdiğiniz tutardan düşük olur.

### S: Aktarma cüzdanlarının özel anahtarlarını saklamam gerekiyor mu?

**C:** Evet. Aktarma cüzdanları tarayıcıda yerel olarak oluşturulur; başlamadan önce özel anahtarlarını dışa aktarıp güvenli bir yerde saklayın.

### S: Aktarma sayısı değiştirilebilir mi?

**C:** Evet, 1–500 atlama desteklenir; sayı arttıkça süre ve gas maliyeti artar.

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
