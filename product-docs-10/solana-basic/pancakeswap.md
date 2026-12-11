---
description: "PancakeSwap’ta V2 likidite ekleme veya çekme: cüzdan bağlama, işlem çifti seçimi, onay ve havuz çekme adımları."
---

# PancakeSwap’ta likidite ekleme / çekme rehberi

PancakeSwap, BSC’de en çok kullanılan DEX’tir. Bu rehberde V2’nin standart akışıyla tokenınızı BNB, USDT gibi ana havuz tokenlarıyla eşleştirip likidite ekliyoruz; havuzu çekme işlemi de aynı likidite sayfasında yapılır.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) ve BSC ağına geçiş.
2. Cüzdanda ağ ücreti (gas) için az miktarda BNB ve havuza ekleyeceğiniz iki token.
3. Token sözleşme adresi. Aynı isimli sahte tokenlara dikkat edin.
4. Belirlenmiş bir başlangıç fiyatı: V2 havuzunda fiyat, iki taraftan yatırılan miktarların oranıyla oluşur.
5. Transfer vergisi, temettü veya tek adres sınırı olan tokenlar yalnızca V2’ye eklenebilir; V3’e eklemeyin.

## Adımlar

### 1. Cüzdanı bağlayın

PancakeSwap’ı açın: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc), sağ üstten cüzdanı bağlayın.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>PancakeSwap’ı açın</p></figcaption></figure>

MetaMask’ı seçin ve cüzdanda onaylayın.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Cüzdan seçimi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Bağlantı kuruldu</p></figcaption></figure>

### 2. Likidite sayfasını açın ve V2’yi seçin

Menüden «Kazan» → «Çiftlik / Likidite» yolunu izleyin veya doğrudan [likidite pozisyonları sayfasını](https://pancakeswap.finance/liquidity/positions) açın.

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Likidite bölümüne girin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Likidite pozisyonları sayfası</p></figcaption></figure>

«Likidite ekle» düğmesine tıklayın.

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Likidite ekle</p></figcaption></figure>

### 3. İşlem çiftini seçin

İki token seçin: genellikle solda BNB veya USDT, sağda kendi tokenınız yer alır.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>İşlem çiftini seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Kendi tokenınızı arayın</p></figcaption></figure>

Çifti seçtikten sonra mutlaka «V2 likidite ekle» seçeneğini işaretleyin. V3 yalnızca standart tokenlar için uygundur; mekanizmalı tokenlar V2’ye eklenmelidir.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>V2’yi seçin</p></figcaption></figure>

### 4. Miktarları girin, onay verin ve ekleyin

Planınıza göre iki taraftaki token miktarlarını girin. İki miktarın oranı başlangıç fiyatını belirler: örneğin 1000 USDT + 1000 token, listeleme fiyatının 1 U olduğu anlamına gelir.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>İki tarafın miktarını girin</p></figcaption></figure>

Sırayla USDT ve kendi tokenınız için onay verin.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Token onayı</p></figcaption></figure>

Onay tamamlandıktan sonra «Ekle» düğmesine tıklayın ve cüzdanda onaylayın. İşlem bitince likidite sayfasına döndüğünüzde havuz bilgilerini görürsünüz.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Ekleme tamamlandı</p></figcaption></figure>

### 5. Likiditeyi çekme (havuzu boşaltma)

Likidite sayfasında pozisyonunuzu bulun ve «Bu çifti yönet» düğmesine tıklayın.

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Pozisyonu yönetin</p></figcaption></figure>

«Kaldır» düğmesine tıklayın.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Likiditeyi kaldır</p></figcaption></figure>

Çekilecek oranı seçin: 50% ile yarısını, `Maks` ile 100%’ünü çekersiniz.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Çekim oranını seçin</p></figcaption></figure>

Onay düğmesine tıklayın ve cüzdanda onaylayın.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Onay</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Cüzdan onayı</p></figcaption></figure>

Ardından «Kaldır» düğmesine tekrar tıklayıp işlemi adım adım onaylayın; likidite çekilir. Likidite sayfasına döndüğünüzde pozisyon kaybolur.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Kaldırmayı onaylayın</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Zincire yazılması bekleniyor</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Tamamlandı</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Cüzdan onayı</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Pozisyon çekildi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Havuza likidite ekledikten sonra LP tokenı alırsınız ve bu çiftin işlem ücretlerinden payınız oranında kazanırsınız.
* Havuzdan yalnızca kendi payınızı çekebilirsiniz; başkalarının eklediği likiditeye dokunamazsınız.
* Tokenları doğrudan havuz adresine göndermeyin; havuza eklemek için yalnızca «Likidite ekle» kullanılmalıdır.
* Havuz ne kadar büyükse işlem o kadar akıcı olur. PancakeSwap’ta tek işlem genellikle havuz rezervinin 25%’ini aşamaz; havuz çok küçükse «yetersiz likidite» hatası sık görülür.
* Transfer vergisi, temettü veya geri çağırma (callback) içeren tokenlar yalnızca V2’ye eklenebilir; V3’te düzgün çalışmayabilir.

## Sıkça sorulan sorular

### S: İlk kez havuza ne kadar token koymalıyım?

**C:** Kesin bir zorunluluk yok; token ekonomisine ve fiyat planınıza göre belirleyin. Genellikle havuzun en az 300 U veya 1 BNB büyüklüğünde olması önerilir, işlemler daha akıcı olur.

### S: «Yetersiz likidite» uyarısı ne demek?

**C:** Havuz çok küçük ve tek işlem miktarı havuzun kaldırabileceği oranı aşıyor. Tutarı düşürün veya havuza ekleyerek havuzu büyütün.

### S: Havuzu çekerken başkalarının likiditesini de çekebilir miyim?

**C:** Hayır. Yalnızca elinizdeki LP payını çekebilirsiniz; havuzdaki diğer kişilerin payı etkilenmez.

### S: Havuz adresine doğrudan token gönderebilir miyim?

**C:** Hayır. Doğrudan transferi arbitraj botları kullanır; doğru yöntem PancakeSwap arayüzünde «Likidite ekle» işlemidir.

### S: V2 mi V3 mü seçmeliyim?

**C:** Transfer vergisi, temettü veya başka mekanizması olan tokenlar yalnızca V2’ye eklenebilir; V3 şu anda yalnızca standart tokenlar için uygundur.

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
