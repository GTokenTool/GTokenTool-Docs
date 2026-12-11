---
description: "Sözleşme vanity adresi aracı: CREATE2 salt tarar, sözleşme adresine istediğiniz öneki veya soneki ekler, sonucu dağıtımdan önce gösterir"
---

# Sözleşme vanity adresi aracı

İpucu: Önce MetaMask eklentisini kurun, rehber: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Önkoşullar

* Sözleşmeyi dağıtacak cüzdan adresini ve fabrika parametrelerini hazırlayın (sayfada gösterilen değerler geçerlidir).
* İstediğiniz adres önekine veya sonekine karar verin.
* Vanity taraması yerel olarak hesaplanır, ücret alınmaz.

## Adımlar

### 1. Aracı açın ve cüzdanı bağlayın

[Sözleşme vanity adresi aracı](https://gtokentool.com/tool/vanity?chainId=56) sayfasını açın, cüzdanı bağlayın ve ağı doğrulayın.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Cüzdanı bağladıktan sonra sözleşme vanity adresi aracına geçin</p></figcaption></figure>

### 2. Önek ve soneki ayarlayıp tarayın

İstediğiniz adres önekini veya sonekini girin ve taramayı başlatın; tarama yerel olarak hesaplanır, ücret alınmaz.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Bytecode’u kopyalayıp dağıtın

İstediğiniz adresi bulduktan sonra sayfanın verdiği Bytecode’u kopyalayın ve dağıtım aracında kullanın (dağıtım için yine gas ödenir).

## Sonuç ve önemli notlar

* Araç CREATE2 salt değerini tarayarak belirtilen önek/soneke sahip sözleşme adresi üretir; yalnızca adresi etkiler, sözleşme mantığını değiştirmez.
* Tarama yerel olarak hesaplanır, platform ücreti alınmaz; koşul uzadıkça tarama süresi artar.
* Sonucu bulduğunuzda salt / adres değerini ilgili sözleşme oluşturma sayfasına girip dağıtımı yapın.
* Koşul çok uzunsa istediğiniz adres bulunamayabilir; öneki/soneki kısaltın veya başka bir koşulla tekrar deneyin.

## Sıkça sorulan sorular (SSS)

### S: Vanity aracı ücretli mi?

**C:** Ücretsiz; yalnızca yerel hesaplama kullanır.

### S: Hem önek hem sonek ayarlanabilir mi?

**C:** Sayfanın desteklediği alanlara bağlı; koşul uzadıkça tarama uzar.

### S: Oluşturduktan sonra nasıl kullanılır?

**C:** Salt / adres sonucunu ilgili sözleşme oluşturma sayfasına girin.

### S: Her zaman bulunur mu?

**C:** Koşul uzadıkça zorlaşır; bulunamazsa öneki/soneki kısaltabilir veya koşulu değiştirebilirsiniz.
