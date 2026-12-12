---
description: "Sui ağında toplu toplama: birden fazla cüzdandaki varlıkları tek adreste birleştirin."
---

# Sui ağında toplu toplama rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/batchTool/batchTransfer/manyToOne)** <!-- tool-cta -->

GTokenTool toplu dağıtım aracının **çoktan bire** modu, **birden fazla cüzdanda** bulunan varlıkları **tek bir hedef adreste** toplamak için kullanılır. Kaynak cüzdanların özel anahtarlarını içe aktarıp toplama adresini girmeniz yeterlidir; farklı cüzdanlara dağılmış SUI veya tokenları toplu olarak geri alabilirsiniz.

Platform hizmet ücreti **kaynak cüzdan başına 0.1 SUI**’dir; ağ ücreti (gas) ayrıca ödenir. Her kaynak cüzdanda en az 0.102 SUI bulunmalıdır (0.1 hizmet ücreti + 0.002 gas payı); bu bakiyenin altındaki cüzdanlar atlanır.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Toplanacak cüzdanların özel anahtarları (her satırda bir tane).
3. Toplama alıcı adresi (tüm kaynak cüzdanların varlıkları buraya gönderilir).
4. Her kaynak cüzdanda gas ve hizmet ücreti için bir miktar SUI bırakın.

## Adımlar

### 1. Çoktan bire sayfasını açın

Toplu toplama: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın; sağdaki **Bu modül** alanından diğer modlardan da bu sayfaya geçebilirsiniz.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Tokenı seçin ve toplama alıcı adresini girin

* **Token**: Toplanacak SUI’yi veya belirli tokenı seçin;
* **Toplama alıcı adresi**: Tüm cüzdanlardan toplanan tokenlar buraya gönderilir;
* **Cüzdan başına toplama miktarı**: Boş bırakılırsa tamamı toplanır; boş bırakıldığında native SUI’den önce gas düşülür.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Toplama ayarları"><figcaption><p>Toplama ayarları: token, alıcı adres, cüzdan başına miktar</p></figcaption></figure>

### 3. Hizmet ücretini kontrol edin

Hizmet ücreti kaynak cüzdan başına alınır (0.1 SUI / cüzdan) ve o cüzdanın toplama işlemiyle birlikte ödenir. Sayfada tahmini toplam hizmet ücreti gösterilir; bakiyesi yetersiz olan, atlanan veya başarısız olan cüzdanlardan ücret alınmaz.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Hizmet ücreti"><figcaption><p>Hizmet ücreti: kaynak cüzdan başına 0.1 SUI</p></figcaption></figure>

### 4. Kaynak cüzdanları içe aktarın

**Kaynak cüzdanları içe aktar** alanına her satıra bir özel anahtar yapıştırın veya dosya yükleyin; `suiprivkey…`, Base64 ve Hex biçimleri desteklenir. Özel anahtarlar yalnızca yerel bellekte imzalama için kullanılır, yüklenmez ve tarayıcı depolamasına yazılmaz.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Kaynak cüzdanları içe aktarma"><figcaption><p>Kaynak cüzdanları içe aktar: özel anahtarlar yalnızca yerel imzalama için</p></figcaption></figure>

### 5. Toplamayı başlatın

**Toplamayı başlat**’a tıklayın; işlemler parti parti yerel olarak imzalanıp gönderilir. Sayfada tanınan cüzdan sayısı ve yürütme sonuçları görünür.

## Sonuç ve önemli notlar

* Toplama başarılı olduğunda alıcı adresin bakiyesi artar ve ilgili işlemler Suiscan’da bulunabilir.
* Hizmet ücreti **kaynak cüzdan başına 0.1 SUI**’dir; her kaynak cüzdanda en az 0.102 SUI bulunmalıdır, bu bakiyenin altındaki cüzdanlar atlanır.
* Native SUI toplanırken gerçek gas simüle edilip tam olarak düşülür; amaç kaynak cüzdan bakiyesini sıfıra indirmektir.
* Ücret yalnızca toplama işlemi başarıyla başlatılan cüzdanlardan alınır; bakiyesi yetersiz olan, atlanan veya başarısız olan cüzdanlardan ücret alınmaz.
* Özel anahtarlar yalnızca yerel olarak kullanılır; yine de bu iş için ayırdığınız geçici cüzdanlar kullanmanız ve toplu işlemden önce küçük tutarlarla deneme yapmanız önerilir.

## Sıkça sorulan sorular

### S: Toplama sonrası kaynak cüzdan bakiyesi sıfır olur mu?

**C:** Native SUI toplanırken gas simüle edilip tam olarak düşülür; hedef kaynak cüzdan bakiyesini sıfıra indirmektir.

### S: Bazı cüzdanlar neden atlanıyor?

**C:** Kaynak cüzdan bakiyesi 0.102 SUI’nin (hizmet ücreti + gas payı) altındaysa o cüzdan atlanır; bakiyeyi tamamlayıp yeniden deneyin.

### S: Özel anahtarlar yükleniyor mu?

**C:** Hayır. Özel anahtarlar yalnızca bu sayfanın belleğinde yerel imzalama için kullanılır, yüklenmez ve tarayıcı depolamasına yazılmaz.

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
