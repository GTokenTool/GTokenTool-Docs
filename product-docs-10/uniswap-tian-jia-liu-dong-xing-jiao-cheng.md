---
description: "Uniswap V2’de token işlem çiftine likidite ekleme"
---

# Uniswap’ta likidite ekleme rehberi

Uniswap, Ethereum’da en çok kullanılan merkeziyetsiz borsadır. Bu rehberde Uniswap V2’nin standart akışıyla tokenınızı ETH (veya başka bir token) ile eşleştirip likidite ekliyoruz.

## Önkoşullar

1. Bir EVM cüzdanı (örneğin MetaMask) ve ekleyeceğiniz iki varlık.
2. Cüzdanda ağ ücretini karşılayacak kadar ETH.
3. Token sözleşme adresi doğrulanmış olmalı; aynı isimli sahte tokenlara dikkat edin.
4. Uniswap V2 likidite sayfası.

## Adımlar

### 1. Uniswap likidite oluşturma sayfasını açın ve cüzdanı bağlayın

[Uniswap likidite ekleme sayfasına girin](https://app.uniswap.org/positions/create/v2)

Sayfa açıldıktan sonra sağ üstten cüzdanı bağlayın.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Uniswap’ı açın</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Cüzdanı bağlayın</p></figcaption></figure>

### 2. V2’yi seçin

V2, Uniswap’ın eski sürümüdür; arayüzü ve kullanımı daha basittir, ilk kez likidite ekleyenler için uygundur.

### 3. İşlem çifti adreslerini girin

İki tokenın sözleşme adresini ayrı ayrı seçin veya yapıştırın; likidite sağlayacağınız işlem çiftini oluşturun.

### 4. Eklenecek miktarları girin

Sayfadaki yönlendirmeye göre iki tokenın miktarını girin; sistem mevcut havuz oranına göre diğer tarafın ne kadar olması gerektiğini hesaplar.

### 5. Gözden geçirin ve oluşturun

«Gözden geçir» düğmesine tıklayın, her şey doğruysa «Oluştur» düğmesine basın ve son olarak işlemi cüzdanda onaylayın.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Miktarları girin</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Cüzdan onayı</p></figcaption></figure>

## Sonuç ve önemli notlar

* Ekleme başarılı olduğunda LP Token alırsınız ve bu çiftin işlem ücretlerinden payınız oranında kazanırsınız.
* Bir tokena ilk kez likidite eklerken genellikle önce bir onay (Approve) vermeniz, sonra eklemeyi doğrulamanız gerekir.
* Çekim sırasında iki tokenı güncel oranla geri alırsınız; miktarlar yatırdığınızdan farklı olabilir, buna geçici kayıp (impermanent loss) denir.
* Her adımda ağ ücreti ödenir; göndermeden önce cüzdanda tutarı ve sözleşme adresini doğrulayın.

## Sıkça sorulan sorular

### S: Likidite ekledikten sonra varlıklarım nasıl değişir?

**C:** LP Token alırsınız ve bu çiftin işlem ücretlerinden (genellikle 0.3%) payınız oranında kazanırsınız. Kazanç otomatik olarak likidite havuzunda birikir ve çekim sırasında birlikte alınır.

### S: Likidite ekle düğmesi neden gri?

**C:** Olası nedenler:

* Cüzdan bağlı değil (örneğin MetaMask).
* Token bakiyesi yetersiz.
* Sözleşmeye token kullanım onayı verilmemiş.
* Girilen miktar 0 veya geçersiz.

### S: Çektiğim token miktarı neden yatırdığımdan az?

**C:** Nedeni geçici kayıp veya token fiyatlarındaki dalgalanma olabilir. Bir tokenın fiyatı büyük ölçüde yükselirse çekimde değeri düşen tokendan daha fazla, değeri yükselen tokendan daha az alırsınız.

### S: Likidite ekledikten sonra istediğim zaman çıkabilir miyim?

**C:** Evet, ancak ağ ücreti ödemeniz gerekir. Çıkarken iki tokenı güncel oranla geri alırsınız (birikmiş işlem ücreti kazancı dahil olabilir).

### S: İşlem çiftindeki bir token neden «-» olarak görünüyor?

**C:** Token yeni olabilir veya likiditesi yetersiz olabilir. Dikkatli olun; bu tür havuzlar çok yüksek risk taşıyabilir.

## GTokenTool ile bağlantı kurun

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [Gitbook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**
