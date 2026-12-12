---
description: "Mevcut bir STON.fi havuzuna likidite ekleyin; diğer taraf havuz oranına göre otomatik eşleşir."
---

# TON likidite ekleme rehberi

**[Aracı aç](https://ton.gtokentool.com/fluidity/add)** <!-- tool-cta -->

Likidite ekleme aracı, **halihazırda var olan** bir STON.fi havuzuna katkı yapmak için kullanılır: İşlem çiftini seçersiniz, bir taraftaki miktarı girersiniz, sayfa diğer tarafı havuzun mevcut oranına göre otomatik eşleştirir ve onaydan sonra LP alırsınız. Havuz açıldıktan sonra pozisyonu büyütmek için uygundur.

Platform hizmet ücreti **cüzdan işlemi başına 2 TON**'dur, zincir üstü gas ayrıca ödenir; cüzdan bağlayabilir, dilerseniz özel anahtar veya kurtarma ifadesiyle yerel imza da kullanabilirsiniz.

## Önkoşullar

1. Tonkeeper cüzdanı ([Tonkeeper cüzdan kurulumu rehberi](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) veya içe aktarılacak özel anahtar / kurtarma ifadesi.
2. Hedef havuz zaten mevcut olmalı ve katkı yapacağınız işlem çiftini bilmelisiniz (örneğin TON / USD₮).
3. Cüzdanda TON ve ilgili Jetton bulunmalı; iki tarafın varlıkları havuz oranına göre hazırlanmalıdır.
4. Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir.

## Adımlar

### 1. Likidite ekleme sayfasını açın

Sayfayı açın: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Likidite ekleme"><figcaption><p>Likidite ekleme sayfası</p></figcaption></figure>

### 2. İşlem çiftini seçin

"İşlem çifti seç" bölümünde baz tokenı ve kotasyon tokenını onaylayın, ardından ilgili STON.fi havuzunu seçin.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="İşlem çifti seçimi"><figcaption><p>Kırmızı kutu: TON / USD₮ gibi işlem çiftini onaylayın</p></figcaption></figure>

### 3. Yatırım miktarını ayarlayın

"Yatırım miktarını ayarla" bölümünde taraflardan birinin miktarını girin:

* **Otomatik hesaplama**: Bir tarafı girin, diğer taraf havuzun mevcut oranına göre otomatik eşleşir;
* **Elle giriş**: İki tarafı da elle girin; oran havuzdan belirgin şekilde saparsa sayfa uyarı verir.

Katkıdan sonra LP payınıza göre LP tokenı alırsınız.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Yatırım miktarını ayarlama"><figcaption><p>Kırmızı kutu: TON veya USD₮ tarafına miktarı girin</p></figcaption></figure>

### 4. İşlem önizlemesini kontrol edin

Sağdaki "İşlem önizlemesi" bu katkıda iki tarafa girecek miktarları, tahmini LP’yi, katkı sonrası LP payını, kaymayı, hizmet ücretini ve ağ gas’ını gösterir.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="İşlem önizlemesi"><figcaption><p>İşlem önizlemesi: yatırım miktarı, tahmini LP, kayma ve hizmet ücreti</p></figcaption></figure>

### 5. Likiditeyi ekleyin

"Likidite ekle"ye tıklayın ve işlemi cüzdanda onaylayın. Zincire yazılması tamamlandığında LP cüzdanınıza gelir ve havuzun iki tarafındaki rezervler birlikte artar.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Likidite ekleme düğmesi"><figcaption><p>Kırmızı kutu: cüzdanı bağladıktan sonra "Likidite ekle"ye tıklayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Cüzdanda onaydan sonra sayfa işlem başarısını ve LP miktarını gösteriyorsa ekleme tamamlanmıştır; STON.fi’de veya TON blok gezgininde kontrol edebilirsiniz.
* İki taraftaki varlıklar havuzun mevcut oranına göre eşleşir; yalnızca bir tarafı girerseniz diğerini sayfa otomatik hesaplar.
* Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; geçerli tutar sayfadaki ve cüzdan onay ekranındaki miktardır.
* Katkı sonrası LP’nin değeri havuzdaki varlık oranına göre değişir ve geçici kayıp (impermanent loss) etkisini içerir; işlem ücreti gelirleri LP değerine yansır.

## Sıkça sorulan sorular

### S: İki taraftaki miktarların değeri eşit olmak zorunda mı?

**C:** Sayfa diğer tarafı havuzun mevcut oranına göre otomatik eşleştirir ve iki tarafın değerini büyük ölçüde eşit tutar; elle girişte oran belirgin şekilde saparsa sayfa uyarı verir.

### S: Likidite ekleme ne kadar hizmet ücreti alıyor?

**C:** Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; tutar cüzdan onay ekranında görünen miktardır.

### S: Katkıdan sonra nasıl çıkılır?

**C:** [TON likidite çıkarma rehberini](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng) kullanın; LP pozisyonunu ve çıkış oranını seçerek iki taraftaki varlıkları geri alırsınız.

### S: Gelir nereden geliyor?

**C:** Havuzun işlem komisyonlarından gelir ve LP tokenının değer artışına yansır; sayfa günlük geliri ayrıca göstermez.

### S: Birden fazla cüzdana likidite eklenebilir mi?

**C:** Evet. Sayfa hem cüzdan hem özel anahtar işlemini destekler; birden fazla cüzdan içe aktarıldığında her cüzdan ayrı ayrı imzalar ve hizmet ücreti ayrı ayrı hesaplanır.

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
