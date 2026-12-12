---
description: "Sahiplere temettü veren token: işlem vergisi temettü tokenına çevrilip sahiplik payına göre dağıtılır; BSC dağıtım ücreti 0.05 BNB."
---

# Sahiplere temettü veren token

**[Aracı aç](https://www.gtokentool.com/tr/tokenfactory?chainId=56)** <!-- tool-cta -->

Sahiplere temettü veren token, alım satım işlem ücretinin bir kısmını belirlediğiniz temettü tokenına çevirir ve minimum elde tutma şartını karşılayan sahiplere sahiplik ağırlıklarına göre dağıtır. Ne kadar çok token tutarsanız ve ne kadar uzun süre tutarsanız o kadar fazla pay alırsınız.

## Video rehberi

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Temettü gerçek işlemlerden gelir; ne kadar temettü dağıtılacağını işlem hacmi belirler. Sözleşmenin mantığı standart tokendan karmaşıktır ve işlem gas’ı yüksektir.

## Önkoşullar

1. Bir EVM cüzdanı: MetaMask veya hedef ağı destekleyen herhangi bir tarayıcı cüzdanı. Kurulum adımları için [MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Ücret: BSC’de sahiplere temettü veren tokenın platform dağıtım ücreti **0.05 BNB**’dir; diğer ağlarda oluşturma sayfasında gösterilen tutar geçerlidir. Zincir üstü gas ayrıca ödenir.
3. Token bilgileri: ad, sembol, ondalık basamak (varsayılan 18) ve toplam arz. Ondalık basamak ve toplam arz zincire yazıldıktan sonra değiştirilemez.
4. Pazarlama cüzdanı: pazarlama işlem ücretlerini alacak adres; «Geçerli cüzdanı kullan» ile hızlıca doldurabilirsiniz.
5. Temettü ayarları: borsa/yönlendirici, taban havuz tokenı ve temettü tokenı. Taban havuz tokenı ve temettü tokenı için standart, vergisiz ERC-20 kullanın.

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

Token çıkarma sayfasını [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56) açın, üst kısımdaki ağ menüsünden ağı seçin, sağ üstteki «Cüzdanı bağla»ya tıklayıp **Injected** seçeneğini (MetaMask gibi tarayıcı eklentisi cüzdanları) seçin.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Ağı üst kısımdaki ağ menüsünden seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. Sahiplere temettüyü seçin ve temel bilgileri girin

«Token türünü seç» bölümünde **Sahiplere temettü** seçeneğine tıklayın, token adını, sembolünü, ondalık basamağını, toplam arzı ve pazarlama cüzdanı adresini doldurun.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Sahiplere temettüyü seçin ve temel bilgileri doldurun</p></figcaption></figure>

### 3. İşlem çiftini ve temettü ayarlarını girin

«İşlem çifti ve temettü» bölümünde borsa/yönlendiriciyi, taban havuz tokenını ve temettü tokenını seçin. Temettü tokenı, sahiplere dağıtılacak tokendır; örneğin BNB veya bir stabil coin.

«Özellik seçenekleri» içinde «Alım/satım işlem ücreti ayarları»nı açıp alım/satım vergisini ve temettü oranını belirleyin; temettü eşiği gibi ayrıntıları açılan ayarlarda doldurursunuz. Temettü türü tokenlarda işlem ücreti açıldığında alım ve satım temettü ücretleri aynı anda 0 olamaz, aksi halde temettü oluşmaz.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Temettü tokenını seçin ve işlem ücretlerini ayarlayın</p></figcaption></figure>

### 4. Ücreti kontrol edin ve dağıtın

«Bu dağıtımın platform hizmet ücreti»nin **0.05 BNB** olduğunu doğrulayın; cüzdanın ağ ücreti ayrıca hesaplanır. «Token oluştur»a tıklayın, cüzdanınızda ağı, platform ücretini ve gas’ı kontrol edip işlemi onaylayın ve zincire yazılmasını bekleyin.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Platform ücretini kontrol edip «Token oluştur»a tıklayın</p></figcaption></figure>

### 5. Dağıtım tamamlandıktan sonra

Sayfa sözleşme adresini ve «Token yönetimi» girişini gösterir. Tokenın alınıp satılabilmesi için ayrıca havuz oluşturma aracından likidite eklemeniz gerekir; temettü ancak işlem hacmi oluştuktan sonra başlar.

## Sonuç ve önemli notlar

* Temettü sahiplik ağırlığına göre dağıtılır; minimum elde tutma şartını karşılamayan adresler pay alamaz.
* Temettü alım satım işlem ücretlerinden gelir; hacim düşükken temettü çok az olur.
* Dağıtılamayan veya takası başarısız olan işlem ücretleri pazarlama cüzdanına geri döner.
* Varsayılan olarak vergi yalnızca DEX alım satımında kesilir; transfer işlem ücretini açarsanız cüzdanlar arası transferlerden de kesilir.
* Temettü türü sözleşmelerin gas’ı yüksektir; gas’ı pahalı zincirlerde sık işlem için uygun değildir.

## Sıkça sorulan sorular

### S: Temettü almak için ne yapmam gerekiyor?

**C:** Tokenı elinizde tutun ve sayfada ayarlanan minimum elde tutma şartını karşılayın; işlemlerden ücret oluştuktan sonra sahiplik ağırlığınıza göre otomatik dağıtılır.

### S: Temettü tokenını değiştirebilir miyim?

**C:** Temettü tokenı dağıtım sırasında seçilir; dağıtımdan sonra sözleşmede ve konsolda değiştirilebilir olarak gösterilen kalemler geçerlidir.

### S: Neden temettü gelmiyor?

**C:** Önce tokenın gerçek işlem hacmi olduğunu, temettü işlem ücretinin 0’a ayarlanmadığını ve elinizdeki miktarın eşiği karşıladığını kontrol edin.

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

