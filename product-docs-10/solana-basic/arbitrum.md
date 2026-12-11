---
description: "Arbitrum’da Uniswap V3’e likidite ekleme: ücret kademesi ve fiyat aralığı ayarlayıp pozisyonu onaylama."
---

# Arbitrum’da likidite ekleme rehberi

Arbitrum, Ethereum’un Layer 2 ağıdır ve ağ ücretleri ana ağdan düşüktür. Uniswap, Arbitrum’da V3 olarak dağıtılmıştır; bu rehberde Uniswap V3 ile yoğunlaştırılmış likidite pozisyonu ekliyoruz.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) ve Arbitrum One ağına geçiş.
2. Cüzdanda Arbitrum’daki ağ ücreti için ETH ve havuza ekleyeceğiniz iki token.
3. İşlem çifti, ücret kademesi ve fiyat aralığı belirlenmiş olmalı.
4. Temettü, transfer vergisi gibi mekanizmaları olan tokenları Uniswap V3’e eklemeyin; SushiSwap V2 kullanın.

## Adımlar

### 1. Cüzdanı bağlayın ve V3 havuzlarını açın

[Uniswap takas sayfasını](https://app.uniswap.org/swap?chain=arbitrum) açın, cüzdan ağını Arbitrum’a çevirin, cüzdanı bağlayın ve V3 havuzları sayfasını açın.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Arbitrum ağına bağlanın</p></figcaption></figure>

### 2. Yeni pozisyon oluşturun

«New Position» düğmesine tıklayın ve likidite sağlayacağınız iki tokenı seçin.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Yeni pozisyon</p></figcaption></figure>

### 3. Fiyat aralığını girin

Min Price ve Max Price değerlerini ayarlayın. Aralık daraldıkça sermaye verimliliği artar, ancak fiyatın aralık dışına çıkması kolaylaşır.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Fiyat aralığını ayarlayın</p></figcaption></figure>

### 4. İşlem ücreti kademesini seçin

0.05% stablecoin çiftleri için, 0.3% standart varlıklar için, 1% ise niş varlıklar için uygundur.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Ücret kademesini seçin</p></figcaption></figure>

### 5. İki tarafın miktarını girin

Sayfadaki yönlendirmeye göre iki tokenın miktarını girin, oranı ve tahmini pozisyon bilgilerini doğrulayın.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Miktarları girin</p></figcaption></figure>

### 6. Onay verin ve gönderin

Bir tokenı ilk kez kullanırken önce onay vermeniz gerekir; ardından cüzdanda eklemeyi onaylayın. İşlem başarılı olduğunda pozisyon NFT’si havuzlar sayfasında görünür.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Eklemeyi onaylayın</p></figcaption></figure>

Likiditeyi çekme işlemi aynı havuzlar sayfasındaki pozisyon yönetiminden yapılır.

## Sonuç ve önemli notlar

* Arbitrum’da Uniswap yalnızca V3 olarak bulunur, V2 yoktur; V2 mantığı gerekiyorsa SushiSwap V2 kullanın.
* V3 pozisyonu bir NFT’dir; fiyat aralığın dışına çıktığında işlem ücreti kazanmayı durdurur ve elinizde tek taraflı varlık kalabilir.
* Temettü, transfer vergisi gibi mekanizmaları olan tokenları V3’e eklemeyin; düzgün çalışmayabilir.
* Havuza ekleme, onay ve çekme işlemlerinin hepsinde Arbitrum ağ ücreti ödenir; göndermeden önce ağı ve sözleşme adresini doğrulayın.

## Sıkça sorulan sorular

### S: Arbitrum’da neden Uniswap V2 yok?

**C:** Uniswap, Arbitrum’da yalnızca V3 dağıtımı yapmıştır. V2 tarzı havuza ekleme gerekiyorsa SushiSwap V2 gibi V2 destekleyen DEX’leri kullanın.

### S: Fiyat aralığı nasıl ayarlanır?

**C:** Kendi fiyat beklentinize göre ayarlayın. Aralık daraldıkça sermaye verimliliği artar, ancak fiyat aralık dışına çıktığında ücret kazancı durur; aralık genişledikçe yönetimi kolaylaşır ama sermaye verimliliği düşer.

### S: Havuzdan çektikten sonra NFT kalır mı?

**C:** V3 pozisyon NFT’si kalabilir, ancak etkin değil olarak görünür ve artık işlem ücreti üretmez.

### S: Temettülü token eklenebilir mi?

**C:** Önerilmez. Uniswap V3 yalnızca standart tokenlar için uygundur; mekanizmalı tokenlarda V2 havuzu kullanılmalıdır.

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
