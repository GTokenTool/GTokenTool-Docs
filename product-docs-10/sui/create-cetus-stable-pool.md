---
description: "Sui ağında Cetus likidite havuzu oluşturma: işlem çiftini, açılış fiyatını ve havuza eklenecek miktarı seçin."
---

# Sui ağında Cetus havuzu oluşturma rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/LiquidityManagement/createPool)** <!-- tool-cta -->

GTokenTool’un likidite oluşturma aracıyla Cetus üzerinde tokenınız için likidite havuzu açabilirsiniz: önce cüzdanı bağlayın, temel tokenı ve kotasyon tokenını seçin, açılış fiyatını ve havuza eklenecek miktarı girin, onayladıktan sonra cüzdanda imzalayarak havuzu oluşturup likiditeyi ekleyin.

Platform hizmet ücreti **işlem başına 1 SUI**’dir; Cetus’un resmi havuz oluşturma ücreti ve ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda **iki token** (temel token ve kotasyon tokenı) ile yeterli SUI bulundurun.
3. Cüzdandaki her iki tokenın bakiyesinin yeterli olduğunu doğrulayın, aksi halde ekleme başarısız olur.

## Adımlar

### 1. Likidite oluşturma sayfasını açın ve cüzdanı bağlayın

Likidite oluşturma: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın; Sui Wallet (Slush) kullanmanız önerilir.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Temel tokenı ve kotasyon tokenını seçin

* **Temel token**: Oluşturduğunuz veya havuza eklemek istediğiniz tokenı seçin (cüzdanı bağladıktan sonra cüzdan tokenları arasından seçilir);
* **Kotasyon tokenı**: Kotasyon tokenı açılır listesine tıklayıp SUI, USDC veya USDT seçin.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="İşlem çifti seçimi"><figcaption><p>İşlem çifti: temel token ve kotasyon tokenı</p></figcaption></figure>

### 3. Açılış fiyatını ayarlayın

**Açılış fiyatı**, 1 temel tokenın kaç kotasyon tokenına eşit olduğunu belirtir; örneğin `0.001` girerseniz 1 temel token 0.001 kotasyon tokenı olarak fiyatlandırılır.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Açılış fiyatı ayarı"><figcaption><p>Açılış fiyatı: 1 temel tokena karşılık gelen kotasyon tokenı miktarı</p></figcaption></figure>

### 4. Havuza eklenecek miktarı girin

Kotasyon tokenı miktarını girin; temel token miktarı açılış fiyatına göre otomatik hesaplanır. %20 / %50 / %80 / %100 hızlı oranlarını da kullanabilirsiniz.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Havuza eklenecek miktar"><figcaption><p>Havuza eklenecek miktar: kotasyon tokenı miktarını girin, temel token otomatik hesaplanır</p></figcaption></figure>

### 5. Oluştur’a tıklayın ve imzalayın

İşlem çiftini, açılış fiyatını, miktarları ve sayfada gösterilen **1 SUI ücret** bilgisini kontrol edin, oluştur düğmesine tıklayın ve cüzdanınızda işlemi onaylayıp havuz oluşturma ücretini ödeyin.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Oluşturma ve ücret"><figcaption><p>1 SUI ücreti kontrol edin, düğmeye tıklayıp cüzdanda imzalayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfada işlem hash’i görünüyor ve havuz Suiscan / Cetus üzerinde bulunabiliyorsa oluşturma başarılıdır.
* Açılış fiyatı havuzun başlangıç fiyatını belirler, göndermeden önce kontrol edin; havuz açıldıktan sonra fiyat havuzdaki işlemlerle oluşur.
* Her iki tokenın bakiyesi de yeterli olmalıdır; biri bile yetersizse işlem başarısız olur.
* Platform hizmet ücreti **işlem başına 1 SUI**’dir; Cetus’un resmi havuz oluşturma ücreti ve ağ ücreti (gas) ayrıca ödenir, kesin tutar için sayfadaki bilgiyi esas alın.

## Sıkça sorulan sorular

### S: Hangi tür havuz oluşturuluyor?

**C:** Bu araç Cetus üzerinde likidite havuzu oluşturur; sayfada güncel ücret ve desteklenen işlem çiftleri gösterilir.

### S: Açılış fiyatı nasıl girilir?

**C:** 1 temel tokenın kaç kotasyon tokenına eşit olduğunu yazın. Örneğin 1 temel token 0.01 USDT olarak fiyatlandırılacaksa 0.01 girin.

### S: Havuz oluşturma başarısız olursa ne yapmalıyım?

**C:** Genellikle iki tokenın bakiyesi yetersizdir, açılış fiyatı anormaldir veya ağ yoğundur; bakiyeleri tamamlayıp parametreleri kontrol ettikten sonra yeniden deneyin.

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
