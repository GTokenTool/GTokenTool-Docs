---
description: "Uniswap V3 yoğunlaştırılmış likiditede pozisyon ekleme veya kaldırma: ücret kademesi ve fiyat aralığı ayarı."
---

# Uniswap V3’te likidite ekleme / çekme rehberi

Uniswap V3 «yoğunlaştırılmış likidite» kullanır: likiditeyi yalnızca belirli bir fiyat aralığında sağlarsınız. Sermaye verimliliği V2’den yüksektir, ancak fiyat aralığın dışına çıktığında işlem ücreti kazanmayı durdurur. Temettü, transfer vergisi gibi mekanizmaları olan tokenlar yalnızca V2’ye eklenebilir; V3’e eklemeyin.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) ve ilgili ağa geçiş.
2. Cüzdanda ağ ücreti için yerel coin ve havuza ekleyeceğiniz iki token.
3. İşlem çifti, ücret kademesi ve fiyat aralığı belirlenmiş olmalı.
4. Mekanizmalı tokenları (temettü, transfer vergisi vb.) V3 havuzuna eklemeyin.

## Adımlar

### 1. Havuzlar bölümünü açın ve yeni pozisyon oluşturun

«Havuzlar» → «+ Yeni Pozisyon» yolunu izleyin ve iki tokenı seçin.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Yeni V3 pozisyonu</p></figcaption></figure>

### 2. İşlem ücreti kademesini seçin

0.05% stablecoin çiftleri için, 0.3% standart varlıklar için, 1% ise niş varlıklar için uygundur. Ücret ne kadar yüksekse tek işlemden kazanç o kadar fazladır, ancak işlem hacmi daha düşük olabilir.

### 3. Fiyat aralığını ayarlayın

Min Price en düşük, Max Price en yüksek, Current Price ise güncel işlem fiyatıdır. Aralık ne kadar darsa sermaye verimliliği o kadar yüksek olur, ancak fiyatın aralık dışına çıkıp ücret kazanmayı durdurma olasılığı da artar.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Fiyat aralığını ayarlayın</p></figcaption></figure>

### 4. Miktarları girin ve onay verin

Bir token için ilk kez likidite sağlarken önce onay vermeniz gerekir. USDT örneğinde «Approve USDT» düğmesine tıklayın, onay tamamlandıktan sonra «Add» düğmesine basın.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Onay verin ve miktarları girin</p></figcaption></figure>

### 5. Eklemeyi onaylayın

«Add» düğmesine tekrar tıklayarak işlemi onaylayın ve zincire yazılmasını bekleyin. İşlem başarılı olduğunda pozisyonu havuzlar sayfasında görürsünüz.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Likidite eklemeyi onaylayın</p></figcaption></figure>

### 6. Pozisyon belgesini görüntüleyin

«In range» düğmesine tıklayarak bu pozisyonu temsil eden NFT’yi görüntüleyebilirsiniz. NFT işlem çiftini, ücreti, kimliği ve fiyat aralığını gösterir.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>V3 pozisyon NFT’si</p></figcaption></figure>

### 7. Likiditeyi kaldırın

Havuzlar sayfasında «Remove Liquidity» düğmesine tıklayın ve çekilecek miktarı girin; tamamını çekmek için `Max` seçeneğine, ardından «Remove» düğmesine basın.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Likiditeyi kaldır</p></figcaption></figure>

İşlemi bir kez daha onaylayın ve zincire yazılmasını bekleyin. Çekimden sonra pozisyon NFT’si korunur, ancak Uniswap’ta Inactive (etkin değil) olarak görünür.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Kaldırmayı onaylayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* V3 pozisyonu bir NFT’dir ve belirli bir fiyat aralığındaki likiditenizi temsil eder; çekimden sonra NFT kalabilir, ancak durumu etkin değil olarak değişir.
* V3, LP temettüsü ve token tutma temettüsü gibi karmaşık sözleşmeleri desteklemez; yalnızca standart tokenlar için uygundur. Mekanizmalı tokenlar mutlaka V2’ye eklenmelidir.
* Fiyat aralığın dışına çıktığında pozisyon işlem ücreti kazanmayı durdurur ve elinizde tek taraflı varlık kalabilir; aralığı kendiniz güncellemeniz gerekir.
* V3 havuzları V2 gibi üçüncü taraf kilitleme platformlarında kolayca kilitlenemez; uzun vadeli likidite taahhüdü vermeden önce bunu doğrulayın.
* Arbitrum’da Uniswap yalnızca V3 olarak bulunur; V2 mantığı gerekiyorsa SushiSwap V2 kullanın.

## Sıkça sorulan sorular

### S: V3 mü V2 mi seçmeliyim?

**C:** Standart tokenlarda sermaye verimliliğini artırmak istiyorsanız V3 kullanın; temettü, transfer vergisi veya başka mekanizması olan tokenlarda V2 kullanın.

### S: Fiyat aralığını dar tutmak daha mı iyi?

**C:** Aralık daraldıkça sermaye verimliliği artar, ancak fiyatın aralık dışına çıkıp ücret kazancını durdurma olasılığı da artar. Aralığı kendi fiyat beklentinize göre ayarlayın; yalnızca en yüksek getiriye bakmayın.

### S: Çekimden sonra neden hâlâ pozisyon NFT’sini görüyorum?

**C:** V3’te pozisyon bir NFT’dir. Likidite çekildikten sonra NFT kalabilir, ancak Uniswap’ta etkin değil olarak işaretlenir ve artık işlem ücreti üretmez.

### S: V3 havuzu kilitlenebilir mi?

**C:** Üçüncü taraf kilitleme platformlarının V3 desteği sınırlıdır. Uzun vadeli kilit taahhüdü gerekiyorsa önce V2 ile havuz açın, sonra kilitleme aracını kullanın.

### S: Temettülü tokenlar neden V3’e eklenemiyor?

**C:** V3 yalnızca standart ERC-20 tokenlarını destekler; temettü ve transfer vergisi gibi mekanizmalar V3 havuzunda düzgün çalışmayabilir, hatta işlemin başarısız olmasına yol açabilir.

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
