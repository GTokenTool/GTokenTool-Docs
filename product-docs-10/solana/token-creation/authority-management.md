---
description: "Solana tokenının mint, dondurma ve meta veri güncelleme yetkilerinden vazgeçin. Vazgeçme geri alınamaz."
---

# Solana yetki yönetimi (mint, dondurma, yetkiden vazgeçme)

**[Aracı aç](https://sol.gtokentool.com/tr/Token/management/actions/permission)** <!-- tool-cta -->

Bu rehber, GTokenTool üzerinden Solana tokenının üç yetkisinden nasıl vazgeçeceğinizi anlatır: mint, dondurma ve meta veri güncelleme. Vazgeçildikten sonra tokenın bu ayarları sabitlenir ve proje ekibi de artık değiştiremez; birçok proje işleme açılmadan veya topluluk güveni kurulmadan önce bu adımı atar.

* **Mint yetkisinden vazgeçme**: Toplam arzı kilitler, sonrasında yeni token basılamaz.
* **Dondurma yetkisinden vazgeçme**: Sonrasında hiçbir sahibin tokenı dondurulamaz.
* **Güncelleme yetkisinden vazgeçme**: Token bilgilerini (ad, simge vb.) kilitler, sonrasında değiştirilemez.

{% hint style="success" %}
GTokenTool üzerinde oluşturulup logosu yüklenmiş tokenlarda bu üç yetki bulunur; başka platformlarda oluşturulan tokenlarda yalnızca iki ya da bir yetki olabilir. Token nerede oluşturulmuş olursa olsun, yetkilerden vazgeçmek için GTokenTool’u kullanabilirsiniz.
{% endhint %}

## Video rehberi

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Önkoşullar

1. Söz konusu yetkiyi elinde tutan bir Solana cüzdanı. Vazgeçme işlemini yalnızca yetkiyi hâlâ taşıyan cüzdan imzalayabilir.
2. Cüzdanda ücretleri karşılayacak yeterli SOL (sayfada hizmet ücreti 0.05 SOL olarak görünür).
3. İşlem yapılacak token adresi.

## Adımlar

### 1. “Yetkiden vazgeç” sayfasını açın ve cüzdanı bağlayın

Yetki yönetimi sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Cüzdanı bağlayın ve ağ düğümü olarak **Main** (ana ağ) seçin.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-connect.png" alt=""><figcaption><p>Cüzdanı bağlama ve ana ağ seçimi</p></figcaption></figure>

### 2. Token adresini girip yükleyin

“Token adresi” alanına token adresini girip yükleyin. Sayfa token bilgilerini (ad, token standardı, toplam arz) gösterir; altındaki “Yetki kontrolü” bölümünde dondurma yetkisinden vazgeçme, mint yetkisinden vazgeçme ve güncelleme yetkisinden vazgeçme olmak üzere üç satır listelenir.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-loaded.png" alt=""><figcaption><p>Token bilgilerini girip yükleme</p></figcaption></figure>

### 3. İlgili yetkinin sizde olup olmadığını kontrol edin

Bir yetki, işlem yapılabilir bir anahtar düğmesi olarak görünüyorsa bağlı cüzdan o yetkiye sahiptir ve vazgeçebilir.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Yetkiden vazgeçilmemiş görünüm</p></figcaption></figure>

Bir yetki “Vazgeçildi” olarak görünüyorsa bağlı cüzdan o yetkiye sahip değildir ve işlem yapamaz. Yalnızca kendi elinizdeki yetkiler üzerinde işlem yapabilirsiniz.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-revoked.png" alt=""><figcaption><p>Vazgeçilmiş görünüm</p></figcaption></figure>

### 4. Vazgeçeceğiniz yetkileri seçip onaylayın

Vazgeçmek istediğiniz yetkinin anahtarını açın, ardından onay düğmesine tıklayın (mevcut arayüzde “Onayla ve imzala”); cüzdanda işlem onayı açılır. Cüzdanda onayladıktan sonra sayfa işlemin başarılı olduğunu bildirir.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>İşlem başarılı bildirimi</p></figcaption></figure>

{% hint style="warning" %}
Onay düğmesinin tıklanabilir olması için en az bir yetki anahtarının açık olması gerekir.
{% endhint %}

## Sonuç ve önemli notlar

* Sayfa işlemin başarılı olduğunu bildirdikten sonra tokenı yeniden yüklediğinizde ilgili yetki “Vazgeçildi” olarak görünür.
* Yetkiden vazgeçme kalıcıdır ve geri alınamaz. İşlemden önce yanlış seçim yapmadığınızdan emin olun.
* Yetkiden vazgeçmek tokenın normal işlem görmesini ve transferlerini etkilemez.

## Sıkça sorulan sorular (SSS)

### Q: Token yetkilerinden vazgeçtikten sonra geri alınabilir mi?

**A:** Hayır. Bir kez vazgeçildiğinde işlem kalıcı olur, geri alınamaz.

### Q: Yetkilerden neden vazgeçilir?

**A:** Yetkiden vazgeçmek projenin şeffaflığını artırır ve topluluğun güvenini güçlendirir.

### Q: Hangi yetkilerden vazgeçmek en önemlidir?

**A:** Genellikle Mint (ek basım) ve Freeze (dondurma) yetkileridir; token arzının ve sahip hesaplarının güvenliğini sağlamak için kullanılır.

### Q: Yetkiden vazgeçmek token işlemlerini etkiler mi?

**A:** Hayır, tokenın normal işlem görmesi ve transferleri etkilenmez.

## GTokenTool’a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerini görüntüleyin](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden, dilediği zaman ve tamamen kendi takdirine bağlı olarak değiştirme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanmalar gösterir; sanal varlıklarda işlem yapmak yüksek risk taşır. **Lütfen dikkatli yatırım yapın.**
