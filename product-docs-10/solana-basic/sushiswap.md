---
description: "SushiSwap’ta likidite ekleme veya çekme: işlem çifti, ücret, onay ve havuz çekme adımları."
---

# SushiSwap’ta likidite ekleme / çekme rehberi

SushiSwap, otomatik piyasa yapıcı (AMM) modeliyle çalışan merkeziyetsiz bir borsadır; likidite ekleme ve çekme aynı havuz girişinde toplanmıştır. Bu rehberde V2 tarzı bir pozisyonla tüm akışı adım adım izliyoruz.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. Cüzdanda ağ ücreti için yerel coin ve havuza ekleyeceğiniz iki token.
3. Ağ ve işlem çifti doğrulanmış olmalı. SushiSwap birçok zincirde dağıtılmıştır; yanlış ağda havuzu bulamazsınız.
4. Token sözleşme adresi ve ana havuz tokenı; aynı isimli sahte tokenlara dikkat edin.

## Adımlar

### 1. Havuzlar sayfasını açın ve cüzdanı bağlayın

[https://www.sushi.com/pools](https://www.sushi.com/pools) adresine gidin, `Create Position` düğmesine tıklayın ve cüzdanı bağlayın.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>SushiSwap havuzlarını açın</p></figcaption></figure>

### 2. Ağı ve işlem çiftini seçin

Sağ üstteki ağın doğru olduğunu doğrulayın, ardından likidite ekleyeceğiniz iki tokenı seçin.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Ağı ve işlem çiftini seçin</p></figcaption></figure>

### 3. Ücreti ve fiyat aralığını seçin

Varlık türüne göre ücret kademesini seçin ve fiyat aralığını ayarlayın.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Ücreti ve aralığı seçin</p></figcaption></figure>

### 4. Likidite miktarını girin ve onay verin

İki tarafın miktarını girin ve sayfadaki yönlendirmeyle onayı tamamlayın.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Miktarı girin ve onay verin</p></figcaption></figure>

### 5. Önizleyin ve onaylayın

`Preview` düğmesine tıklayarak ayrıntıları inceleyin.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Önizleme</p></figcaption></figure>

Onayladıktan sonra `Add Liquidity` düğmesine tıklayın ve işlemi cüzdanda onaylayın. İşlem bitince LP tokenları cüzdanınıza gelir.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Likidite ekle</p></figcaption></figure>

### 6. Likiditeyi çekin

`Pools` → `My Positions` yolunu izleyin, pozisyonu bulun ve açın.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Pozisyonlarım</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Pozisyon ayrıntıları</p></figcaption></figure>

`Decrease Liquidity` düğmesine tıklayın.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Likiditeyi azalt</p></figcaption></figure>

Çekilecek miktarı girin, `Remove` düğmesine tıklayın ve cüzdanda onaylayın.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Çekimi onaylayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Havuza likidite ekledikten sonra LP tokenı alır ve bu çiftin işlem ücretlerinden payınız oranında kazanırsınız.
* Havuzdan yalnızca kendi payınızı çekebilirsiniz; başkalarının likiditesini çekemezsiniz.
* İlk kez havuza eklerken veya havuzdan çekerken genellikle onay gerekir; sonraki işlemlerde genellikle tekrar onay istemez.
* Transfer vergisi, temettü veya geri çağırma içeren tokenları V2 mantığıyla ekleyin; V3 aralık pozisyonunu seçmeyin.
* Her adımda ağ ücreti ödenir; göndermeden önce ağı ve sözleşme adresini doğrulayın.

## Sıkça sorulan sorular

### S: SushiSwap hangi zincirleri destekliyor?

**C:** SushiSwap birçok EVM zincirinde dağıtılmıştır. Likidite eklemeden önce sağ üstteki ağın tokenın bulunduğu zincirle aynı olduğunu doğrulayın.

### S: Havuzdan çektiğim miktar yatırdığımla aynı mı?

**C:** Değil. İki tokenı güncel oranla geri alırsınız; miktarlar fiyata ve ücret kazancına göre değişir, geçici kayıp oluşabilir.

### S: Likidite ekledikten sonra istediğim zaman çekebilir miyim?

**C:** Evet, havuzdan çekmek için platform ücreti yoktur, yalnızca ağ ücreti ödersiniz.

### S: Pozisyonumu neden bulamıyorum?

**C:** Önce cüzdan adresinin, ağın ve havuz sayfasının doğru olduğunu kontrol edin; yanlış ağ veya yanlış cüzdanla pozisyon görünmez.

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
