---
description: "Uniswap V2’de likidite oluşturma veya ekleme: iki tarafın miktarını girin, onay verin ve işlemi doğrulayın."
---

# Uniswap V2’de likidite ekleme / çekme rehberi

Uniswap V2 otomatik piyasa yapıcı (AMM) modeliyle çalışır: iki tokenı belirli bir oranda havuza yatırırsınız, karşılığında LP tokenı alır ve işlem ücretlerinden kazanırsınız. Temettü, transfer vergisi gibi mekanizmaları olan tokenlar genellikle V2 havuzuna eklenmelidir.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) ve Ethereum ağına geçiş.
2. Cüzdanda ağ ücreti için ETH ve havuza ekleyeceğiniz iki token.
3. Token sözleşme adresi ve ana havuz tokenı (ETH veya USDT gibi standart bir token).
4. İki tarafın miktarı ve başlangıç fiyatı belirlenmiş olmalı.

## Adımlar

### 1. Uniswap havuz sayfasını açın ve cüzdanı bağlayın

Şu adresi açın: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

«Havuzlar» bölümüne tıklayın, ardından cüzdanı bağlayın.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Havuzlar sayfasını açın</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Cüzdanı bağlayın</p></figcaption></figure>

### 2. V2 havuzunu seçin

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>V2’yi seçin</p></figcaption></figure>

### 3. Havuz oluşturun veya V2 likidite ekleyin

V2 sayfası açıldığında eklediğiniz likiditeyi görürsünüz; yoksa «Likidite bulunamadı» yazar.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Çift oluşturun veya V2 likidite ekleyin</p></figcaption></figure>

* **Çift oluştur**: Yeni bir işlem çifti açar; ilk kez havuza likidite eklerken bunu seçin.
* **Havuzu içe aktar**: Var olan bir havuzu içe aktarır.
* **V2 likidite ekle**: Havuz zaten varsa likiditeyi artırır.

### 4. Tokenları seçin ve fiyat oranını belirleyin

Tokenı sözleşme adresiyle arayın ve ETH (veya başka bir ana havuz tokenı) ile eşleştirin.

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Tokenı sözleşme adresine göre seçin</p></figcaption></figure>

İki tarafın miktarını girin. Oran, başlangıç fiyatını belirler.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>İki tarafın miktarını girin</p></figcaption></figure>

### 5. Onay verin ve doğrulayın

«Onayla» düğmesine tıklayıp cüzdanda onayı doğrulayın; ardından «Tedarik et» düğmesine tıklayıp cüzdanda havuza eklemeyi onaylayın. İki adım da bittiğinde LP tokenları cüzdanınıza gelir.

## Sonuç ve önemli notlar

* Havuza likidite ekledikten sonra LP tokenı alırsınız ve bu çiftin işlem ücretlerinden payınız oranında kazanırsınız.
* Bir token için ilk kez likidite eklerken onay gerekir; aynı tokena sonraki eklemelerde genellikle tekrar onay istemez.
* Havuzu çekerken iki tokenı güncel oranla geri alırsınız; miktarlar yatırdığınızdan farklı olabilir ve geçici kayıp (impermanent loss) yaşanabilir.
* Havuz yoksa ilk ekleme işlem çiftini oluşturur; göndermeden önce oranı ve başlangıç fiyatını kontrol edin.
* Her adımda ağ ücreti ödenir; göndermeden önce cüzdanda tutarı ve sözleşme adresini doğrulayın.

## Sıkça sorulan sorular

### S: Likidite havuzu nedir?

**C:** Akıllı sözleşmede kilitli duran iki token. Yatırımcılar alım satımı bunlarla yapar, likidite sağlayanlar da payları oranında işlem ücreti kazanır.

### S: Uniswap V2 ile V3 arasındaki fark nedir?

**C:** V2 tüm fiyat aralığını kullanır ve her standart token eklenebilir; V3 yoğunlaştırılmış likidite kullanır, yalnızca standart tokenlar için uygundur. Mekanizmalı tokenlar V2’ye eklenmelidir.

### S: Likidite ekledikten sonra varlıklarım nasıl değişir?

**C:** İki token havuza girer, karşılığında LP tokenı alırsınız. Değer fiyatla birlikte değişir; çekim sırasında iki varlığı oranlı olarak geri alırsınız ve geçici kayıp oluşabilir.

### S: Havuz likiditesi nasıl hesaplanır?

**C:** V2’de `x × y = k` geçerlidir. İki tarafın rezerv çarpımı sabit kalır; işlemler iki tarafın oranını ve fiyatı değiştirir.

### S: Likidite ekledikten sonra istediğim zaman çıkabilir miyim?

**C:** Evet. Havuzdan çekmek için platform ücreti yoktur, yalnızca ağ ücreti ödersiniz; iki tokenı güncel oranla geri alırsınız.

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
