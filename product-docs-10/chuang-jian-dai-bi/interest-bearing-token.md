---
description: "Bileşik faizli token: elde tutulan bakiye günlük faiz oranıyla bileşik olarak büyür; BSC dağıtım ücreti 0.05 BNB."
---

# Bileşik faizli token

**[Aracı aç](https://www.gtokentool.com/tr/tokenfactory?chainId=56)** <!-- tool-cta -->

Bileşik faizli token, belirlenen süre boyunca elde tutulan bakiyenin günlük faiz oranıyla sürekli bileşiklenmesini sağlar: bakiye zamanla kendiliğinden büyür, süre dolduğunda artış durur ve son değer korunur, anaparaya geri dönmez.

## Video rehberi

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

Uzun vadeli elde tutmayı açıkça teşvik etmek isteyen projeler için uygundur. Faiz parametrelerini dağıtım sırasında ayarlayabilir, istemiyorsanız kapalı bırakıp sonradan token konsolundan ekleyebilirsiniz; faiz başladıktan sonra parametreler kilitlenir.

## Önkoşullar

1. Bir EVM cüzdanı: MetaMask veya hedef ağı destekleyen herhangi bir tarayıcı cüzdanı. Kurulum adımları için [MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Ücret: BSC’de bileşik faizli tokenın platform dağıtım ücreti **0.05 BNB**’dir; diğer ağlarda oluşturma sayfasında gösterilen tutar geçerlidir. Zincir üstü gas ayrıca ödenir.
3. Token bilgileri: ad, sembol, ondalık basamak (varsayılan 18) ve toplam arz. Ondalık basamak ve toplam arz zincire yazıldıktan sonra değiştirilemez.
4. Pazarlama cüzdanı: pazarlama işlem ücretlerini alacak adres; «Geçerli cüzdanı kullan» ile hızlıca doldurabilirsiniz.
5. Faiz parametreleri: günlük faiz oranı, başlangıç zamanı ve geçerli gün sayısı; açılmazsa dağıtımdan sonra faiz oluşmaz.

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

Token çıkarma sayfasını [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56) açın, üst kısımdaki ağ menüsünden ağı seçin, sağ üstteki «Cüzdanı bağla»ya tıklayıp **Injected** seçeneğini (MetaMask gibi tarayıcı eklentisi cüzdanları) seçin.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Ağı üst kısımdaki ağ menüsünden seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. Bileşik faizi seçin ve temel bilgileri girin

«Token türünü seç» bölümünde **Bileşik faizli token** seçeneğine tıklayın, token adını, sembolünü, ondalık basamağını, toplam arzı ve pazarlama cüzdanı adresini doldurun.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Bileşik faizi seçin ve temel bilgileri doldurun</p></figcaption></figure>

### 3. Faizi ve işlem ücretlerini ayarlayın

«Özellik seçenekleri» içinde «Faiz ayarları»nı açın: günlük bileşik faiz oranını, başlangıç zamanını ve geçerli gün sayısını girin; süre dolduğunda bakiye artışı durur ve son değer korunur.

Ardından ihtiyacınıza göre alım/satım vergisini ve pazarlama geri dönüşü gibi parametreleri ayarlayın. Faiz türü tokenlarda işlem mantığı daha karmaşık olduğundan gas da standart tokendan yüksek olur.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Faiz parametrelerini ve işlem ücretlerini ayarlayın</p></figcaption></figure>

### 4. Ücreti kontrol edin ve dağıtın

«Bu dağıtımın platform hizmet ücreti»nin **0.05 BNB** olduğunu doğrulayın; cüzdanın ağ ücreti ayrıca hesaplanır. «Token oluştur»a tıklayın, cüzdanınızda ağı, platform ücretini ve gas’ı kontrol edip işlemi onaylayın ve zincire yazılmasını bekleyin.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Platform ücretini kontrol edip «Token oluştur»a tıklayın</p></figcaption></figure>

### 5. Dağıtım tamamlandıktan sonra

Sayfa sözleşme adresini ve «Token yönetimi» girişini gösterir. Tokenın alınıp satılabilmesi için ayrıca havuz oluşturma aracından likidite eklemeniz gerekir.

## Sonuç ve önemli notlar

* Faiz başlamadan önce parametreleri değiştirebilirsiniz; faiz başladığı anda kilitlenir ve artık değiştirilemez.
* Faizi kapatmak yalnızca getiri üretimini durdurur, sonrasında yeniden açabilirsiniz.
* Süre dolduğunda bakiye artışı durur ve son değer korunur, anaparaya geri dönmez.
* Dağıtım sırasında faizi açmazsanız sonradan token konsolundan ekleyebilirsiniz.
* Faiz türü sözleşmelerin gas’ı yüksektir; gas’ı pahalı zincirlerde sık işlem için uygun değildir.

## Sıkça sorulan sorular

### S: Faiz başladıktan sonra oranı değiştirebilir miyim?

**C:** Hayır. Faiz başlamadan önce değiştirebilirsiniz, başladıktan sonra parametreler kilitlenir.

### S: Faizi kapatırsam ne olur?

**C:** Yalnızca getiri üretimi durur, bakiye mevcut değerinde kalır ve sonrasında faizi yeniden açabilirsiniz.

### S: Süre dolunca ne oluyor?

**C:** Artış durur, bakiye son değerinde kalır ve anaparaya geri dönmez.

### S: Çıkardıktan hemen sonra alım satım yapılabilir mi?

**C:** Hayır. Önce havuz oluşturma aracından likidite eklemeniz gerekir; ancak o zaman token alınıp satılabilir.

## GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda ve herhangi bir gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**

