---
description: "Pazarlama geri dönüşlü token: işlem vergisi otomatik olarak pazarlama cüzdanına gider ve likiditeye geri döner; BSC dağıtım ücreti 0.05 BNB."
---

# Pazarlama geri dönüşlü token

**[Aracı aç](https://www.gtokentool.com/tr/tokenfactory?chainId=56)** <!-- tool-cta -->

Pazarlama geri dönüşlü token, alım satım işlemlerinden işlem ücreti alır; bu ücret otomatik olarak pazarlama cüzdanına gider, likidite havuzuna geri döner veya tercihe göre yakılır. Pazarlama bütçesi gerçek işlemlerle kendiliğinden birikir, her seferinde elle para toplamayı gerektirmez; uzun vadeli tanıtım bütçesine ihtiyaç duyan projeler için uygundur.

## Video rehberi

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Alım ve satım vergisi ayrı ayrı ayarlanabilir; geri dönen kısım havuza eklenmeye devam eder, böylece likidite işlem hacmiyle birlikte derinleşir.

## Önkoşullar

1. Bir EVM cüzdanı: MetaMask veya hedef ağı destekleyen herhangi bir tarayıcı cüzdanı. Kurulum adımları için [MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Ücret: BSC’de pazarlama geri dönüşlü tokenın platform dağıtım ücreti **0.05 BNB**’dir; diğer ağlarda oluşturma sayfasında gösterilen tutar geçerlidir. Zincir üstü gas ayrıca ödenir.
3. Token bilgileri: ad, sembol, ondalık basamak (varsayılan 18) ve toplam arz. Ondalık basamak ve toplam arz zincire yazıldıktan sonra değiştirilemez.
4. Pazarlama cüzdanı: pazarlama işlem ücretlerini alacak adres; «Geçerli cüzdanı kullan» ile hızlıca doldurabilirsiniz.
5. İşlem çifti: borsa/yönlendirici ve taban havuz tokenı; standart, vergisiz ERC-20 kullanmanız önerilir.

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

Token çıkarma sayfasını [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56) açın, üst kısımdaki ağ menüsünden ağı seçin, sağ üstteki «Cüzdanı bağla»ya tıklayıp **Injected** seçeneğini (MetaMask gibi tarayıcı eklentisi cüzdanları) seçin.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Ağı üst kısımdaki ağ menüsünden seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. Pazarlama geri dönüşlü tokenı seçin ve temel bilgileri girin

«Token türünü seç» bölümünde **Pazarlama geri dönüşlü token** seçeneğine tıklayın, token adını, sembolünü, ondalık basamağını, toplam arzı ve pazarlama cüzdanı adresini doldurun.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Pazarlama geri dönüşlü tokenı seçin ve temel bilgileri doldurun</p></figcaption></figure>

### 3. İşlem çiftini ve özellik seçeneklerini girin

«İşlem çifti ve temettü» bölümünde borsa/yönlendiriciyi ve taban havuz tokenını seçin; örneğin PancakeSwap V2 + BNB. Geri dönüş işlem ücreti otomatik olarak bu havuza eklenir.

«Özellik seçenekleri»ni ihtiyacınıza göre açın: açılış ayarları, alım/satım işlem ücreti ayarları (pazarlama/geri dönüş/yakma oranları), bot engelleme, token sahibi adresi ekleme, alım limiti, transfer işlem ücreti, referans iadeleri. «Alım/satım işlem ücreti ayarları» açılmazsa alım satım vergisi alınmaz ve alım limiti gibi yukarıdaki seçenekler de devreye girmez.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>İşlem çiftini seçin, işlem ücretlerini ve özellikleri ihtiyaca göre yapılandırın</p></figcaption></figure>

### 4. Ücreti kontrol edin ve dağıtın

«Bu dağıtımın platform hizmet ücreti»nin **0.05 BNB** olduğunu doğrulayın; cüzdanın ağ ücreti ayrıca hesaplanır. «Token oluştur»a tıklayın, cüzdanınızda ağı, platform ücretini ve gas’ı kontrol edip işlemi onaylayın ve zincire yazılmasını bekleyin.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Platform ücretini kontrol edip «Token oluştur»a tıklayın</p></figcaption></figure>

### 5. Dağıtım tamamlandıktan sonra

Sayfa sözleşme adresini ve «Token yönetimi» girişini gösterir. Tokenın alınıp satılabilmesi için ayrıca havuz oluşturma aracından likidite eklemeniz gerekir.

## Sonuç ve önemli notlar

* Satış işlem ücreti pazarlama cüzdanına gider, geri dönüş kısmı otomatik olarak likiditeye eklenir; yakma oranını işlem ücreti ayarlarında siz belirlersiniz.
* Alım ve satım vergisi farklı olabilir; oranları alım/satım işlem ücreti ayarlarında ayrı ayrı girersiniz.
* Varsayılan olarak vergi yalnızca DEX alım satımında kesilir; transfer işlem ücretini açarsanız cüzdanlar arası transferlerden de kesilir.
* Dağıtımdan sonra hangi parametrelerin değiştirilebildiği token konsolunda gösterilenlerle sınırlıdır.

## Sıkça sorulan sorular

### S: Pazarlama işlem ücreti nasıl paylaştırılıyor?

**C:** «Alım/satım işlem ücreti ayarları»nda pazarlama, geri dönüş ve yakma oranlarını ayrı ayrı belirlersiniz; pazarlama kısmı pazarlama cüzdanına, geri dönüş kısmı taban havuza, yakma kısmı kara delik adresine gider.

### S: Alım satım işlem ücretini açmazsam ne olur?

**C:** Alım/satım vergisi alınmaz ve pazarlama geri dönüşü oluşmaz; tek işlem alım limiti gibi ayarlar da devreye girmez.

### S: Transferden vergi kesilir mi?

**C:** Varsayılan olarak vergi yalnızca DEX alım satımında kesilir; «Transfer işlem ücreti»ni açarsanız cüzdanlar arası transferlerden de kesilir.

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

