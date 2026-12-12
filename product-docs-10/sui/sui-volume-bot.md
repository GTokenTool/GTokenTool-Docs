---
description: "Sui ağında piyasa değeri yönetimi botu: toplu cüzdanlarla otomatik alım satım, hacim şişirme ve fiyat hareketi."
---

# Sui ağında piyasa değeri yönetimi botu rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/market)** <!-- tool-cta -->

GTokenTool’un Sui piyasa değeri botu, toplu cüzdanlarla belirlediğiniz aralıklarda otomatik alım, satım veya işlem hacmi şişirme yapar; pump, dump ve hacim olmak üzere üç mod sunar. Önce cüzdanları içe aktarın, temel tokenı ve hedef tokenı seçin, parametreleri ayarlayın ve botu başlatın.

Platform hizmet ücreti zincir üstü işlem başına **0.02 SUI**’dir; ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Bir bilgisayar veya telefon.
2. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. Toplu işlem yapacak cüzdanların özel anahtarları.
4. Toplu işlem için gereken tokenlar.
5. Cüzdanlarda yeterli SUI ve havuz tokenı bulundurun; bakiye yetersizse işlemler başarısız olur.

## Adımlar

### 1. Piyasa değeri botunu açın ve cüzdanı bağlayın

Piyasa değeri botu: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Sayfaya girdikten sonra sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın; Sui Wallet (Slush) kullanmanız önerilir.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. İşlem çiftini seçin

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="İşlem çifti"><figcaption><p>İşlem çifti: temel token ve hedef token</p></figcaption></figure>

**Temel token (değer tokenı):** Temel token alanına tıklayın ve açılan pencereden SUI, USDC veya USDT seçin:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Temel token seçimi"><figcaption><p>Temel token: SUI / USDC / USDT</p></figcaption></figure>

**Hedef token:** Hedef token alanına tıklayın ve açılan pencerede Sui token türünün tamamını girin (biçim `0x…::module::SYMBOL`, örneğin `0x0eab…369c::echo::ECHO`), arayıp seçin. Zincir üstü tokenları arayabilmek için önce cüzdanı bağlamanız gerekir.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Hedef token seçimi"><figcaption><p>Hedef token: tam token türünü girip arayın</p></figcaption></figure>

### 3. Modu seçin ve parametreleri ayarlayın

* **Alım (pump):** Hedef fiyat güncel fiyatın üzerinde olmalıdır; tutar harcanacak SUI miktarıdır.
* **Satım (dump):** Hedef fiyat güncel fiyatın altında olmalıdır; tutar satılacak token miktarıdır.
* **Hacim şişirme:** Rastgele alım ve satım yapar; alım/satım olasılığını, tutarları ve minimum eşiği ayarlayabilirsiniz.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Satım modu parametreleri"><figcaption><p>Satım (dump) modu parametreleri</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Hacim şişirme modu parametreleri"><figcaption><p>Hacim şişirme modu parametreleri</p></figcaption></figure>

Çalıştırma parametreleri:

* **İşlem aralığı:** Her alım veya satım arasındaki saniye cinsinden süre.
* **Kayma (slippage):** İşlem başına kabul edilen maksimum fiyat sapması; yeni listelenen tokenlarda biraz yükseltmeniz önerilir.
* **DEX seçimi:** İlgili havuz türünü seçin, aksi halde işlem başarısız olabilir.
* **GAS:** Varsayılan yaklaşık 0.01 SUI, hızlı seçenek yaklaşık 0.02 SUI; kendi değerinizi de girebilirsiniz.
* **Gelişmiş ayarlar:** Çok iş parçacığı (cüzdanlar arası rekabet, az sayıda başarısızlık olabilir), maksimum alım limiti, işlem turu sayısı vb.; ihtiyacınıza göre açın.

### 4. Bot cüzdanlarını içe aktarın

Sağdaki **Bot cüzdanları** sekmesine (veya **Cüzdan yönetimi** bölümüne) tıklayın ve **Cüzdan içe aktar**’ı seçin:

* Mevcut cüzdanların özel anahtarlarını içe aktarın veya toplu olarak yeni cüzdanlar oluşturun;
* İçe aktardıktan sonra **Cüzdanları yenile** ile bakiyeleri güncelleyebilir, **Tümünü sil** ile listeyi temizleyebilirsiniz;
* Yalnızca işaretlediğiniz cüzdanlar işlemlere katılır.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Bot cüzdanları"><figcaption><p>Bot cüzdanları: cüzdanları içe aktarın ve işleme katılacakları işaretleyin</p></figcaption></figure>

### 5. Çalıştırın

**Piyasa değeri botu** sekmesine dönün, cüzdanları işaretleyin ve **Başlat**’a tıklayın; çalışma günlüğü canlı olarak akar. Durdurmak için **Durdur**’a tıklayın. Her çalıştırma için bir kayıt saklanır.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Çalışma günlüğü"><figcaption><p>Çalışma günlüğü: başlat / durdur, kayıtlar ve güncel fiyat</p></figcaption></figure>

## Sonuç ve önemli notlar

* Günlükte başarı görünüyor ve ilgili işlem Suiscan’da bulunabiliyorsa o işlem zincire yazılmıştır.
* Kayma, hedef fiyat, gas ve çok iş parçacığı başarı oranını etkiler; yeni listelenen tokenlarda önce küçük tutarlarla test edin.
* Özel anahtarlar yalnızca tarayıcıda imzalama için kullanılır, platform bunları saklamaz; kullanımdan sonra cüzdanları değiştirmeniz önerilir.
* Hizmet ücreti **işlem başına 0.02 SUI**’dir; ağ ücreti (gas) ayrıca ödenir ve sayfada gösterilen tutar geçerlidir.
* Başka bir tarayıcı sekmesine geçmek, pencereyi küçültmek, bilgisayarın uyku moduna girmesi veya ekranın kilitlenmesi işlemleri geciktirebilir; sayfayı kapatmanız sonraki işlemleri durdurur.

## Sıkça sorulan sorular

### S: Hedef token neden bulunamıyor?

**C:** Yalnızca adresi değil, Sui token türünün tamamını (`0x…::module::SYMBOL`) girmeniz gerekir; ayrıca arama yapabilmek için önce cüzdanı bağlamalısınız.

### S: İşlemler neden sürekli başarısız oluyor?

**C:** Genellikle kayma çok düşüktür, gas yetersizdir, yanlış DEX havuzu seçilmiştir veya cüzdan bakiyesi yetersizdir; kaymayı ve gas değerini biraz artırıp yeniden deneyin.

### S: Özel anahtarlar güvende mi?

**C:** Özel anahtarlar yalnızca yerel olarak imzalama sürecine katılır ve platforma yüklenmez. Yine de yalnızca bu iş için ayırdığınız küçük bakiyeli cüzdanlar kullanmanız ve işlem bittikten sonra cüzdanları değiştirmeniz önerilir.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarını görüntüle](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna git](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu herhangi bir zamanda, herhangi bir nedenle, tamamen kendi takdirine bağlı olarak ve önceden bildirimde bulunmaksızın değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya promosyon için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
