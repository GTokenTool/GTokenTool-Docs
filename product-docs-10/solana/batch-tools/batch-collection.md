---
description: "Solana toplu toplama: birden çok cüzdandaki SOL veya tokenları tek bir alıcı adreste toplayın."
---

# Solana toplu toplama rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/batchTool/gather)** <!-- tool-cta -->

GTokenTool’un toplu toplama aracı, **birden çok cüzdandaki** SOL veya SPL tokenları **tek bir alıcı adreste** toplar. Toplanacak cüzdanları içe aktardıktan sonra “tümünü gönder / toplanacak miktar / bakiye bırak” yöntemlerinden birini seçip işlemi toplu çalıştırırsınız; böylece tek tek transfer yapmanız gerekmez.

Platformun hizmet ücreti **0.0005 SOL / adres**’tir (gerçekten toplanan adres sayısına göre). Sayfadaki açıklamaya göre bir işlem yaklaşık **8** SOL cüzdanı veya yaklaşık **5** token cüzdanı paketleyebilir; geçerli olan, göndermeden önce sayfada gösterilen bilgidir.

## Video rehberi

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Önkoşullar

1. Sayfaya bağlanmak ve sonucu kontrol etmek için bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Toplanacak cüzdanların özel anahtarları (veya “Yerel cüzdan asistanı”nda kayıtlı cüzdanlar) ve nihai alıcı adres.
3. Her gönderen cüzdanda ağ ücretini karşılayacak kadar SOL; hizmet ücreti toplanan adres başına alınır.
4. Ağ olarak **Mainnet (Main)** seçilmelidir. Ekran görüntülerinde hâlâ “Connect” görünebilir; gerçek işlemde cüzdanı bağlayın ve ana ağı seçin.
5. Özel anahtarları içe aktarmadan önce yalnızca toplama işine ayrılmış, düşük bakiyeli bir cüzdan kullanmanız önerilir. Özel anahtarlar yalnızca tarayıcıda imzalanır ve sunucuya yüklenmez; yine de cihazınızın ve ortamınızın güvenliğini siz sağlayın.

## Adımlar

### 1. Toplu toplama sayfasını açın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

Sağ üstten **Solana Mainnet** seçin, gerekirse “Connect” ile cüzdanınızı bağlayın.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Toplu toplama sayfasının üst bölümü"><figcaption><p>Toplu toplama: alıcı ayarları ve cüzdan listesi</p></figcaption></figure>

### 2. Alıcı adresi ve toplanacak tokenı girin

* **Alıcı adres**: toplama sonrası varlıkların gideceği adres; mutlaka kontrol edin.
* **Token Mint**: toplanacak tokenın adresi; **boş bırakırsanız SOL toplanır**. Token-2022 (ücretli tokenlar dahil) desteklenir; ayrıntılar için sayfadaki açıklama geçerlidir.

### 3. Toplanacak cüzdanları içe aktarın

Cüzdan listesinde “Cüzdan içe aktar”a tıklayın. Seçenekler:

* **Yerel cüzdan asistanı**: bu cihazda kayıtlı cüzdanları kullanın
* **Elle içe aktarma**: özel anahtarları yapıştırın veya dosya yükleyin (her satıra bir tane)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Cüzdan içe aktarma menüsü"><figcaption><p>Cüzdan içe aktarma girişi</p></figcaption></figure>

İlk elle içe aktarmada sayfa bir güvenlik uyarısı gösterir: özel anahtarlar yalnızca yerelde imzalama için kullanılır ve platform tarafından saklanmaz; Web3 ortamı yine de risklidir, bu yüzden yalnızca bu işe ayrılmış düşük bakiyeli bir cüzdan kullanın ve resmi siteye girdiğinizi doğrulayın.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="İçe aktarma güvenlik uyarısı"><figcaption><p>İçe aktarma öncesi güvenlik uyarısı</p></figcaption></figure>

İçe aktarma penceresinde özel anahtarları yapıştırın veya dosya yükleyin; isterseniz aynı anda yerel cüzdan asistanına kaydetmeyi seçip içe aktarmayı onaylayın.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Elle cüzdan içe aktarma penceresi"><figcaption><p>Elle cüzdan içe aktarma</p></figcaption></figure>

İçe aktarmadan sonra listede adresler ve SOL bakiyeleri görünür. “Yenile” ile bakiyeleri güncelleyebilir, silme işlemiyle ihtiyaç duymadığınız cüzdanları çıkarabilirsiniz.

### 4. Toplama yöntemini seçin

“Toplama yöntemi” bölümünde seçeneklerden birini işaretleyin (birbiriyle çelişen ayarları aynı anda yapmayın):

* **Tümünü gönder / tümünü topla**: tokenın (veya SOL’un) kullanılabilir bakiyesinin tamamı gönderilir
* **Toplanacak miktar**: her cüzdandan sabit miktar gönderilir
* **Bakiye bırak**: her cüzdanda belirtilen miktar kalır, geri kalanı gönderilir

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Toplama yöntemi: tümünü gönder"><figcaption><p>Toplama yöntemi: tümünü gönder</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Toplama yöntemi: sabit miktar veya bakiye bırakma"><figcaption><p>Toplama yöntemi: toplanacak miktar / bakiye bırak (ücret 0.0005 SOL / adres)</p></figcaption></figure>

### 5. Cüzdanları işaretleyin ve toplamayı çalıştırın

Katılacak cüzdanları işaretleyip “Topla”ya tıklayın. Sistem alıcı adresi bir kez daha onaylatır — **zincir üstü işlem geri alınamaz, adresi dikkatle kontrol edin**. Onayladıktan sonra işlemin bitmesini bekleyin; “Yenile” ile bakiyenin alıcı adrese geçip geçmediğini görebilirsiniz.

{% hint style="warning" %}
İşlemi başlatmadan önce alıcı adresin doğru olduğundan emin olun. Özel anahtarlar yalnızca tarayıcıda imzalama için kullanılır; güvenlik kaygınız varsa yeni bir cüzdanla küçük tutarlı bir deneme yaptıktan sonra toplu işleme geçin.
{% endhint %}

## Sonuç ve önemli notlar

* Listelenen bakiyeler düşüyor, alıcı adresin bakiyesi artıyor ve ilgili işlem Solscan’de görünüyorsa toplama başarılıdır.
* Ücret **0.0005 SOL / adres**’tir; paketleme büyüklüğü işlem başına yaklaşık 8 SOL cüzdanı veya 5 token cüzdanıdır, geçerli olan sayfadaki bilgidir.
* Gönderen cüzdanda ağ ücretine yetecek SOL yoksa o adres başarısız olabilir; SOL ekleyip başarısız kayıtları yeniden deneyebilirsiniz.

## Sıkça sorulan sorular

### S: Bazı adreslerde toplama neden başarısız oluyor?

**C:** En yaygın neden, o cüzdanda ağ ücretini karşılayacak SOL bulunmaması veya o sırada ağın yoğun olmasıdır. Başarısız adreslere biraz SOL gönderip sayfayı yenileyerek tekrar deneyin.

### S: Özel anahtarlar platformda saklanıyor mu?

**C:** Hayır. İmzalama tarayıcıda tamamlanır, platform özel anahtarları saklamaz. Yine de yalnızca bu işe ayrılmış düşük bakiyeli bir cüzdan kullanın ve adresin resmi site olduğunu doğrulayın.

### S: Token-2022 toplanabilir mi?

**C:** Evet, sayfa Token-2022’yi (ücretli tokenlar dahil) destekler; uyumluluk ayrıntıları için formun yanındaki bilgi notu geçerlidir.

## GTokenTool ile bağlantıda kalın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, dilediği gerekçeyle tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
