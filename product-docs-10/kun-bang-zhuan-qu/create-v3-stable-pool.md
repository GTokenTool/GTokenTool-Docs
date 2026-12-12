---
description: "PancakeSwap V3’te tek tokenla stablecoin çifti havuzu açın: havuz tokenını seçin, işlem fiyatını ve miktarı girin, havuz tek adımda zincirde kurulur."
---

# V3 stable havuz oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/stableSwap?chainId=56)** <!-- tool-cta -->

GTokenTool’un V3 stable havuzu yalnızca proje tokenını yatırmanızı ister ve girdiğiniz fiyata göre likiditeyi «proje tokenı × stablecoin» çiftinin tek tarafında dar bir aralığa yerleştirir. PancakeSwap V3 ile uyumludur; ücret kademesi sabit 0.01%’dir ve stablecoinler ile fiyat oynaklığı düşük tokenlar için uygundur.

Stable havuz yalnızca **standart tokenları** destekler; vergi veya başka mekanizması olan tokenlarda V2 likidite eklemeyi kullanın.

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Havuzu kurulacak proje tokenının adresi; token standart olmalı (vergi yok / transfer mekanizması yok).
4. Cüzdanda hazır olması gerekenler: proje tokenı + 0.02 BNB işlem ücreti + ağ ücreti.
5. Havuz tokenı: USDT / USDC / DAI gibi stablecoinler; sayfadaki açılır liste geçerlidir.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı doğrulayın

[https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56) adresine gidin, sağ üstteki «Cüzdanı bağla» düğmesine tıklayın, tarayıcı cüzdanını (Injected / MetaMask gibi) seçin ve **BNB Chain** ağına geçin.

Bağlantı kurulduğunda sağ üstte cüzdan adresiniz görünür.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>V3 stable havuz oluşturma sayfası</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Cüzdan bağlama: tarayıcı cüzdanını seçin ve BNB Chain’e geçin</p></figcaption></figure>

### 2. Havuz tokenını seçin

«Borsa seç» alanı **PancakeSwap V3** olarak sabittir; «Havuz tokenını seç» alanında USDT, USDC veya DAI seçin (sayfadaki açılır liste geçerlidir).

Havuz tokenı, havuzun diğer tarafındaki stablecoindir; sonra girdiğiniz fiyat bu token üzerinden hesaplanır.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Borsayı ve havuz tokenını seçin</p></figcaption></figure>

### 3. Proje tokenı adresini girin

Proje tokenının sözleşme adresini «Token adresi» alanına yazın. Sözleşme okunduğunda altında «token kısaltması · ondalık» ve cüzdan bakiyesi görünür.

{% hint style="info" %}
Stable havuz yalnızca standart tokenları destekler. Vergi, transfer kesintisi veya başka mekanizması olan tokenlarda stable havuz yerine V2 likidite havuzu oluşturun.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Proje tokenı adresini girin, kısaltmayı, ondalığı ve bakiyeyi doğrulayın</p></figcaption></figure>

### 4. İşlem fiyatını ve havuz miktarını girin

* **İşlem fiyatı**: `1 proje tokenı = ? havuz tokenı`. Örneğin 1 yazarsanız 1 proje tokenı = 1 USDT olur.
* **Havuz miktarı**: Havuza koyacağınız proje tokenı miktarı; «Tümü» düğmesi güncel bakiyeyi doldurur.

Sayfa 0.01% ücret kademesiyle likiditeyi yalnızca proje tokenı tarafına yerleştirir: proje tokenı token0 ise aralık güncel fiyatın üstünde, token1 ise altında açılır. Fiyatı girmeden önce proje tokenı ile havuz tokenının sıralamasını doğrulayın, aralığı ters açmayın.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Havuz tokenını seçin, token adresini, fiyatı ve havuz miktarını girin</p></figcaption></figure>

### 5. «Hemen havuza ekle» düğmesine tıklayın

«İşlem ücreti : 0.02 BNB» satırını ve havuz miktarını doğruladıktan sonra «Hemen havuza ekle» düğmesine tıklayın.

Tokenı ilk kez kullanıyorsanız önce havuz oluşturma rotasına onay vermeniz gerekir; cüzdan iki kez onay ister: **onay** ve **havuz oluşturma**. İşlem başarılı olduğunda sayfa «Havuz oluşturuldu» mesajını ve işlem hash’ini gösterir.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Havuz oluşturuldu: işlem hash’i gösterilir</p></figcaption></figure>

## Sonuç ve önemli notlar

* Havuz kurulduktan sonra bir V3 pozisyonu alırsınız; fiyat, ayarladığınız dar aralıkta kalır. Proje tokenı ile stablecoinin sıralaması aralığın yönünü belirler.
* Stable havuz yalnızca standart tokenları destekler; vergi veya başka mekanizması olan tokenlarda V2 kullanın, stable havuza zorlamayın.
* Fiyatı yanlış girerseniz aralık güncel fiyatın diğer tarafında açılır ve havuzu çekip yeniden kurmanız gerekir; göndermeden önce yönü ve miktarı bir kez daha kontrol edin.
* Ücret kademesi sabit 0.01%’dir; fiyat aralığın dışına çıktığında işlem ücreti kazanımı durur, bu yüzden havuz yalnızca fiyat oynaklığı düşük varlıklar için uygundur.
* Platform ücreti 0.02 BNB’dir; buna onay ve havuz oluşturma için ödenen ağ ücretleri eklenir. Sayfadaki «İşlem ücreti» satırı güncel tutarı gösterir.

## Sıkça sorulan sorular

### S: V3 tek tokenlı stable havuz nedir?

**C:** PancakeSwap V3’ün yoğunlaştırılmış likidite havuzudur; yalnızca proje tokenı tarafını yatırarak likiditeyi stablecoin çiftinin dar bir fiyat aralığında toplarsınız. Sermaye verimliliği V2’den yüksek, kayma daha düşüktür.

### S: Yalnızca stablecoinler için mi?

**C:** Stable havuz, fiyatı 1:1’e yakın sabitlenmiş varlık çiftleri için uygundur; yüksek oynaklıklı tokenlar için V2 veya normal V3 aralık havuzu daha uygundur.

### S: Havuz kurmak için iki token gerekli mi?

**C:** Gerekmez. Sayfa yalnızca proje tokenı yatırmanızı ister ve diğer tarafı girdiğiniz fiyata göre hesaplar; havuz tokenı yalnızca fiyat birimi ve işlem çifti olarak kullanılır.

### S: Vergili tokenlarla stable havuz kurulabilir mi?

**C:** Hayır. Stable havuz yalnızca standart tokenları destekler; vergi veya başka mekanizması olan tokenlarda V2 likidite havuzu oluşturun.

### S: Fiyatı 1 girmek ne demek?

**C:** 1 proje tokenının 1 havuz tokenına eşit olduğu anlamına gelir. Fiyat, likidite aralığının konumunu belirler; yönü yanlış girerseniz aralık güncel fiyatın diğer tarafında açılır ve havuzu çekip yeniden kurmanız gerekir.

### S: Ücret ne kadar?

**C:** Havuz oluşturma işlem ücreti 0.02 BNB’dir; buna onay ve havuz oluşturma için ödenen ağ ücretleri eklenir. Sayfadaki «İşlem ücreti» satırı güncel tutarı doğrudan gösterir.

## GTokenTool ile bağlantı kurun

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**
