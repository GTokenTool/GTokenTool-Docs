---
description: "Havuz ekleme (LP temettüsü) token: işlem vergisi LP ağırlığına göre likidite sağlayıcılara dağıtılır; BSC dağıtım ücreti 0.05 BNB."
---

# Havuz ekleme (LP temettülü token)

**[Aracı aç](https://www.gtokentool.com/tr/tokenfactory?chainId=56)** <!-- tool-cta -->

Havuz ekleme (LP temettüsü) token, alım satım işlem ücretinin bir kısmını LP ağırlığına göre gerçek likidite sağlayıcılara dağıtır: havuza likidite eklemiş ve LP elinde tutan adresler paylarına göre temettü alır. Havuzu derinleştirmek, kaymayı azaltmak ve uzun vadeli piyasa yapıcılığını teşvik etmek isteyen projeler için bu tür uygundur.

## Video rehberi

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Temettü yalnızca LP’lere gittiği için önce likidite olması gerekir; sayfadaki «Minimum havuz ekleme tutarı» eşiğin altındaki havuz ekleme işlemlerini engeller.

## Önkoşullar

1. Bir EVM cüzdanı: MetaMask veya hedef ağı destekleyen herhangi bir tarayıcı cüzdanı. Kurulum adımları için [MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Ücret: BSC’de havuz ekleme (LP temettüsü) tokenın platform dağıtım ücreti **0.05 BNB**’dir; diğer ağlarda oluşturma sayfasında gösterilen tutar geçerlidir. Zincir üstü gas ayrıca ödenir.
3. Token bilgileri: ad, sembol, ondalık basamak (varsayılan 18) ve toplam arz. Ondalık basamak ve toplam arz zincire yazıldıktan sonra değiştirilemez.
4. Pazarlama cüzdanı: pazarlama işlem ücretlerini alacak adres; «Geçerli cüzdanı kullan» ile hızlıca doldurabilirsiniz.
5. Temettü ayarları: minimum havuz ekleme tutarı, borsa/yönlendirici, taban havuz tokenı ve temettü tokenı.

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

Token çıkarma sayfasını [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56) açın, üst kısımdaki ağ menüsünden ağı seçin, sağ üstteki «Cüzdanı bağla»ya tıklayıp **Injected** seçeneğini (MetaMask gibi tarayıcı eklentisi cüzdanları) seçin.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Ağı üst kısımdaki ağ menüsünden seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. Havuz eklemeyi (LP temettüsü) seçin ve temel bilgileri girin

«Token türünü seç» bölümünde **Havuz ekleme (LP temettülü token)** seçeneğine tıklayın, token adını, sembolünü, ondalık basamağını, toplam arzı ve pazarlama cüzdanı adresini doldurun.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Havuz eklemeyi (LP temettüsü) seçin ve temel bilgileri doldurun</p></figcaption></figure>

### 3. İşlem çiftini ve temettü ayarlarını girin

«Minimum havuz ekleme tutarı»nı, işlem çifti tokenından Pair’e gerçekte aktarılan miktara göre girin; örneğin USDT için 5, BNB için eşdeğer miktar. Bu tutarın altındaki havuz ekleme işlemleri doğrudan geri alınır.

Ardından borsa/yönlendiriciyi, taban havuz tokenını ve temettü tokenını seçin. «Alım/satım işlem ücreti ayarları»nı açıp alım/satım vergisini ve LP temettü oranını belirleyin.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Minimum havuz ekleme tutarını girin ve işlem çiftini seçin</p></figcaption></figure>

### 4. Ücreti kontrol edin ve dağıtın

«Bu dağıtımın platform hizmet ücreti»nin **0.05 BNB** olduğunu doğrulayın; cüzdanın ağ ücreti ayrıca hesaplanır. «Token oluştur»a tıklayın, cüzdanınızda ağı, platform ücretini ve gas’ı kontrol edip işlemi onaylayın ve zincire yazılmasını bekleyin.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Platform ücretini kontrol edip «Token oluştur»a tıklayın</p></figcaption></figure>

### 5. Dağıtım tamamlandıktan sonra

Sayfa sözleşme adresini ve «Token yönetimi» girişini gösterir. Tokenın alınıp satılabilmesi için ayrıca kendiniz havuz oluşturup likidite eklemelisiniz; temettü ancak LP ve işlem hacmi oluştuktan sonra başlar.

## Sonuç ve önemli notlar

* Temettü yalnızca LP sahiplerine dağıtılır; havuza likidite eklememiş adresler LP temettüsü alamaz.
* Minimum havuz ekleme tutarının altındaki işlemler geri alınır; girmeden önce işlem çifti tokenındaki gerçek miktarı kontrol edin.
* Temettü alım satım işlem ücretlerinden gelir; hacim düşükken temettü çok az olur.
* Varsayılan olarak vergi yalnızca DEX alım satımında kesilir; transfer işlem ücretini açarsanız cüzdanlar arası transferlerden de kesilir.

## Sıkça sorulan sorular

### S: Minimum havuz ekleme tutarı ne anlama geliyor?

**C:** İşlem çifti tokenından Pair’e gerçekte aktarılan miktara göre hesaplanır; bu miktarın altında kalan havuz ekleme işlemleri doğrudan başarısız olup geri alınır.

### S: LP temettüsünü kimler alabilir?

**C:** İlgili havuza likidite eklemiş ve LP elinde tutan adresler, LP paylarına göre dağıtımdan yararlanır.

### S: Havuza likidite eklemezsem temettü alır mıyım?

**C:** Alamazsınız. LP temettüsü yalnızca likidite sağlayıcılara dağıtılır.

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

