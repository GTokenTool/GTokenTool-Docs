---
description: "NFT temettüsü + LP temettüsü token: işlem vergisi hem NFT sahiplerine hem LP’lere dağıtılır; BSC dağıtım ücreti 0.05 BNB."
---

# NFT temettüsü + LP temettüsü token

**[Aracı aç](https://www.gtokentool.com/tr/tokenfactory?chainId=56)** <!-- tool-cta -->

NFT temettüsü + LP temettüsü token, alım satım işlem ücretini aynı anda iki gruba dağıtır: belirlediğiniz NFT koleksiyonunu elinde tutan adresler ve havuza likidite eklemiş LP’ler. NFT topluluğu zaten olan ve NFT’yi tokena bağlamak isteyen projeler için uygundur.

## Video rehberi

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

NFT sözleşmesi yalnızca platform tarafından çıkarılmış, yakılamaz bir koleksiyon olabilir; başka bir ERC-721 kullanmak kartların taranmamasına veya temettünün dağıtılamamasına yol açabilir.

## Önkoşullar

1. Bir EVM cüzdanı: MetaMask veya hedef ağı destekleyen herhangi bir tarayıcı cüzdanı. Kurulum adımları için [MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Ücret: BSC’de NFT temettüsü + LP temettüsü tokenın platform dağıtım ücreti **0.05 BNB**’dir; diğer ağlarda oluşturma sayfasında gösterilen tutar geçerlidir. Zincir üstü gas ayrıca ödenir.
3. Token bilgileri: ad, sembol, ondalık basamak (varsayılan 18) ve toplam arz. Ondalık basamak ve toplam arz zincire yazıldıktan sonra değiştirilemez.
4. NFT sözleşme adresi: yalnızca platform tarafından çıkarılan, yakılamaz NFT koleksiyonları desteklenir.
5. Temettü ayarları: her NFT’nin her temettüde alacağı tutar (temettü tokenı cinsinden, varsayılan 0.005), minimum havuz ekleme tutarı, borsa/yönlendirici, taban havuz tokenı ve temettü tokenı.

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

Token çıkarma sayfasını [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56) açın, üst kısımdaki ağ menüsünden ağı seçin, sağ üstteki «Cüzdanı bağla»ya tıklayıp **Injected** seçeneğini (MetaMask gibi tarayıcı eklentisi cüzdanları) seçin.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Ağı üst kısımdaki ağ menüsünden seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. NFT temettüsü + LP temettüsünü seçin ve temel bilgileri girin

«Token türünü seç» bölümünde **NFT temettüsü + LP temettüsü** seçeneğine tıklayın, token adını, sembolünü, ondalık basamağını, toplam arzı ve pazarlama cüzdanı adresini doldurun.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>NFT temettüsü + LP temettüsünü seçin ve temel bilgileri doldurun</p></figcaption></figure>

### 3. NFT, işlem çifti ve temettü ayarlarını girin

Sırasıyla şunları doldurun:

* **NFT sözleşme adresi**: yalnızca platform tarafından çıkarılan, yakılamaz NFT koleksiyonları desteklenir.
* **Her NFT için her temettü tutarı**: temettü tokenı cinsinden, varsayılan 0.005; alım satım veya normal transfer sırasında temettü yönlendiricisinin bakiyesi kontrol edilir ve dağıtım otomatik yapılır.
* **Minimum havuz ekleme tutarı**: işlem çifti tokenından Pair’e gerçekte aktarılan miktara göre girilir; bu tutarın altındaki havuz ekleme işlemleri geri alınır.
* **Borsa/yönlendirici, taban havuz tokenı, temettü tokenı**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>NFT sözleşmesini, temettü tutarını ve işlem çiftini doldurun</p></figcaption></figure>

### 4. Ücreti kontrol edin ve dağıtın

«Bu dağıtımın platform hizmet ücreti»nin **0.05 BNB** olduğunu doğrulayın; cüzdanın ağ ücreti ayrıca hesaplanır. «Token oluştur»a tıklayın, cüzdanınızda ağı, platform ücretini ve gas’ı kontrol edip işlemi onaylayın ve zincire yazılmasını bekleyin.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Platform ücretini kontrol edip «Token oluştur»a tıklayın</p></figcaption></figure>

### 5. Dağıtım tamamlandıktan sonra

Sayfa sözleşme adresini ve «Token yönetimi» girişini gösterir. Tokenın alınıp satılabilmesi için ayrıca havuz oluşturma aracından likidite eklemeniz gerekir; NFT ve LP temettüsü ancak işlem hacmi oluştuktan sonra başlar.

## Sonuç ve önemli notlar

* NFT sözleşmesi platform tarafından çıkarılmış, yakılamaz bir koleksiyon olmalıdır; aksi halde tarama atlanabilir veya temettü dağıtılamayabilir.
* NFT temettüsü ve LP temettüsü aynı anda dağıtılır; iki kısmın oranları işlem ücreti ayarlarında yapılandırılır.
* Temettü alım satım işlem ücretlerinden gelir; hacim düşükken temettü çok az olur.
* Varsayılan olarak vergi yalnızca DEX alım satımında kesilir; transfer işlem ücretini açarsanız cüzdanlar arası transferlerden de kesilir.

## Sıkça sorulan sorular

### S: Kendi NFT sözleşmemi kullanabilir miyim?

**C:** Önerilmez. Yalnızca platform tarafından çıkarılan, yakılamaz NFT koleksiyonları desteklenir; başka bir ERC-721 kullanmak kartların taranmamasına veya temettünün düzgün dağıtılamamasına yol açabilir.

### S: NFT temettüsü nasıl dağıtılıyor?

**C:** Alım satım veya normal transfer sırasında temettü yönlendiricisinin bakiyesi kontrol edilir ve her NFT için belirlenen tutar NFT sahiplerine otomatik olarak gönderilir.

### S: NFT ve LP temettü oranlarını ayarlayabilir miyim?

**C:** «Alım/satım işlem ücreti ayarları»nda NFT temettüsü ve LP temettüsü oranlarını ayrı ayrı yapılandırırsınız.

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

