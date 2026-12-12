---
description: "STON.fi üzerinde TON tokenı için likidite ekleyip LP Token üretmenin eksiksiz adımları."
---

# STON.fi üzerinde likidite tokenı oluşturma rehberi

**[Aracı aç](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

STON.fi, TON üzerindeki başlıca AMM merkeziyetsiz borsalarından biridir; TON ve herhangi bir Jetton ile havuz açmayı, likidite eklemeyi ve çıkarmayı destekler. Likidite ekledikten sonra havuzdaki payınızı temsil eden LP Token alırsınız; işlemlerden doğan komisyonlar LP Token’ın değerine yansır.

Bu rehber, "cüzdanı bağla → tokenı seç → miktarı gir → onayla" sırasıyla STON.fi’de likidite ekleyip LP Token üretmenin tüm akışını anlatır.

## Önkoşullar

1. TON cüzdanı: Tonkeeper ([kurulum rehberi](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask veya MyTonWallet.
2. Gas ödemek için ana ağ TON’u; en az 5–10 TON bulundurmanız önerilir.
3. Likidite sağlayacağınız token çifti; iki tarafın değeri büyük ölçüde eşit olmalı.
4. Token sözleşme adresini ve miktarını kontrol edin; havuz açmak gas dahil genellikle yaklaşık 1.7 TON ek harcama gerektirir, işlem başlatmak için cüzdanda en az 2.7 TON bulunmalıdır.
5. Güvenlik uyarısı: Cüzdanı resmi kanallardan indirin, önce küçük tutarlarla test edip sonra büyük tutarlarla işlem yapın; kurtarma ifadesini çevrimdışı saklayın.

## Adımlar

### 1. Cüzdanı bağlayın

STON.fi resmi sitesini açın: [https://app.ston.fi/pools](https://app.ston.fi/pools) ve sağ üstteki `Connect Wallet` düğmesine tıklayarak cüzdanı bağlayın.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Karşınıza seçim yapabileceğiniz bir cüzdan listesi çıkar; bu Tonkeeper cüzdanını seçin, ardından cüzdan eklentisi açılır, cüzdanı bağla seçeneğine tıklayın.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Likidite oluşturun

Sayfadaki `Add liquidity` seçeneğine tıklayın ve havuza ekleyeceğiniz tokenı seçin.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Token sözleşme adresini girin ve eklemek istediğiniz token miktarını belirleyin.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. İşlemi onaylayın

Her şeyin doğru olduğundan emin olduktan sonra `Confirm` seçeneğine tıklayın; cüzdan açılır, cüzdanda onaylamanız yeterlidir.

## Sonuç ve önemli notlar

* Cüzdanda onaydan sonra havuz sayfasında ilgili LP Token’ı görüyorsanız likidite başarıyla eklenmiştir.
* Havuz açmak gas dahil genellikle yaklaşık 1.7 TON ek harcama gerektirir; işlem başlatmak için cüzdanda en az 2.7 TON bulunmalıdır.
* LP Token’ın değeri havuzdaki varlık oranına göre değişir; bu AMM havuzlarının normal davranışıdır ve geçici kayıp (impermanent loss) etkisini içerir. Komisyon gelirleri LP Token’ın değer artışına yansır, STON.fi bunu ayrıca göstermez.
* Doğrudan STON.fi’de işlem yapmak istemiyorsanız GTokenTool TON sitesi de likidite araçları sunar; platform hizmet ücreti işlem başına 2 TON’dur, zincir üstü gas ayrıca ödenir: [Likidite oluşturma](https://ton.gtokentool.com/fluidity/create) · [Likidite ekleme](https://ton.gtokentool.com/fluidity/add) · [Likidite çıkarma](https://ton.gtokentool.com/fluidity/remove) · [Likidite yakma](https://ton.gtokentool.com/fluidity/burn)

## Sıkça sorulan sorular

### S: STON’da tokenın avatarı yoksa ne yapmalı?

**C:** Tokenın STON’un varsayılan listesine girmesi ve avatar kazanması için STON’a başvuru yapılması ve havuzda 10 bin U’nun üzerinde likidite bulunması gerekir. Başvuru bağlantısı: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### S: Likidite oluştururken bakiye yetersiz uyarısı alıyorum?

**C:** STON’da havuz açmak gas dahil yaklaşık 1.7 TON ek harcama gerektirir; işlem başlatmak için cüzdanda en az 2.7 TON bulunmalıdır.

### S: STON üzerinde işlem yapmak ücret gerektiriyor mu?

**C:** Her işlemde %0.3 ücret ödenir; bunun %0.2’si havuz büyüklüğünü artırmak için likidite sağlayıcılara, %0.1’i STON.fi protokolüne gider.

### S: LP Token’ımın değeri neden değişiyor?

**C:** Bu AMM havuzlarının normal davranışıdır; değer havuzdaki varlık oranına göre değişir ve geçici kayıp (impermanent loss) etkisini içerir.

### S: Likidite ekledikten sonra neden gelir göremiyorum?

**C:** Gelir, LP Token’ın kendi değer artışıyla ortaya çıkar; STON.fi komisyon gelirini ayrıca göstermez.

### S: Minimum likidite ekleme miktarı nedir?

**C:** Teorik olarak alt sınır yoktur, ancak gas oranı yüksek olduğunda ekonomik olmaz; en az 10 TON değerinde ekleme yapmanız önerilir.

## GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bakın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu bildirimi önceden haber vermeksizin, herhangi bir zamanda ve herhangi bir gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir dijital varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Dijital varlıkların fiyatları yüksek dalgalanma gösterir; dijital varlık alıp satmak ciddi risk taşır. **Dikkatli yatırım yapın.**
