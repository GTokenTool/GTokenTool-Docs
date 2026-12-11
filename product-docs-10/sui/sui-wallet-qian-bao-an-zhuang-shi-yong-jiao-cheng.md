---
description: "Sui Wallet (yeni adı Slush) cüzdan kurulumu ve kullanımı: tarayıcı eklentisi ve mobil uygulama."
---

# Sui Wallet cüzdanı kurulum ve kullanım rehberi

Sui Wallet, Sui’nin resmi cüzdanıdır ve artık **Slush** adıyla kullanılıyor; tarayıcı eklentisi ve mobil uygulama olarak sunulur. SUI ve tüm Sui tokenlarını yönetebilir, DApp’lere bağlanabilir, ana ağ, test ağı ve geliştirme ağı arasında geçiş yapabilirsiniz.

Bu rehberde kurulum akışı resmi eklenti ve mobil uygulama üzerinden anlatılır. Başka bir eklenti cüzdanı kullanmak isterseniz unutmayın: Suiet Kasım 2026’da hizmetini durdurdu ve artık önerilmiyor.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Chrome veya Chromium tabanlı bir tarayıcı ya da Android cihazda Google Play kullanın.
2. Chrome Web Store veya Google Play’e sorunsuz erişebilen bir ağ bağlantısı.
3. Kurtarma ifadesini çevrimdışı olarak yedeklemek için hazırlık yapın; parola cüzdanı açmak için, kurtarma ifadesi ise cüzdanı geri yüklemek için kullanılır ve ikisi de güvenle saklanmalıdır.

## Adımlar

### 1. Resmi cüzdan eklentisini kurun

Chrome Web Store’u açın, `Sui Wallet` veya `Slush` araması yapın, resmi sürümü seçin ve **Chrome’a ekle**’ye tıklayın:

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

Kurulum tamamlandıktan sonra cüzdanı tarayıcının sağ üstündeki uzantılar çubuğundan açın:

<figure><img src="../.gitbook/assets/en-sui4-slush-welcome.png" alt="Slush cüzdanı karşılama sayfası"><figcaption><p>Slush (eski adıyla Sui Wallet) karşılama sayfası</p></figcaption></figure>

### 2. Hesap oluşturun veya içe aktarın

`Get started` düğmesine tıkladıktan sonra telefon numarası/e-posta ile giriş yapabilir ya da `Skip` ile geçip hesap oluşturma yöntemini seçebilirsiniz:

* **Social login**: Google, Apple, Facebook veya Twitch ile giriş
* **Passphrase**: 12 kelimelik kurtarma ifadesi oluşturma veya içe aktarma (önerilir, cüzdan tamamen sizin kontrolünüzde olur)
* **Private key**: Mevcut hesabı özel anahtarla içe aktarma
* **Ledger**: Donanım cüzdanı bağlama

<figure><img src="../.gitbook/assets/en-sui4-slush-choose-account.png" alt="Hesap oluşturma yöntemi seçimi"><figcaption><p>Hesap oluşturma yöntemini seçin: sosyal giriş / 12 kelimelik ifade / özel anahtar / Ledger</p></figcaption></figure>

### 3. Kurtarma ifadesini yedekleyin ve parola belirleyin

`Passphrase → Create` yolunu seçin; cüzdan 12 kelimeden oluşan bir kurtarma ifadesi üretir. Kelimeleri sırasıyla çevrimdışı bir yere yazın; ekran görüntüsü almayın, mesajlaşma uygulamalarına göndermeyin. Kaydettiğinizi doğruladıktan sonra `I saved my passphrase` kutusunu işaretleyin ve `Next` düğmesine tıklayın.

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="12 kelimelik kurtarma ifadesini kaydetme"><figcaption><p>12 kelimelik kurtarma ifadesini kaydedin (örnek görsel, kelimeler gizlenmiştir)</p></figcaption></figure>

Ardından cüzdan parolasını belirleyin: parola cüzdanı açmak ve işlemleri onaylamak için kullanılır, cüzdanı geri yüklemek için kurtarma ifadesinin yerini tutmaz.

### 4. Cüzdan ana ekranı

Oluşturma tamamlandığında cüzdan ana sayfası açılır; sol tarafta `Home / Earn / Activity / Apps / Profile` menüsü, sol altta güncel adresiniz bulunur. Kopyalama simgesine tıklayarak adresin tamamını kopyalayabilirsiniz.

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Slush cüzdanı ana sayfası"><figcaption><p>Cüzdan ana ekranı (örnek görsel Devnet ortamında)</p></figcaption></figure>

### 5. Ağ değiştirme (geliştiriciler için)

Sol alttaki `Profile` → `Network` yolunu izleyerek `Mainnet / Testnet / Devnet` arasında geçiş yapabilirsiniz:

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="Ağ değiştirme"><figcaption><p>Profile → Network ile ana ağ / test ağı / geliştirme ağı arasında geçiş</p></figcaption></figure>

* Gerçek token oluşturma ve işlemler için `Mainnet` kullanın.
* Test ağı ve geliştirme ağındaki test SUI’yi Sui’nin resmi faucet’inden alabilirsiniz: [https://faucet.sui.io/](https://faucet.sui.io/).

### 6. Mobil uygulamayı kullanma

Resmi cüzdan tamamen **Slush** adını aldı (eski adı Sui Wallet):

* Android kullanıcıları Google Play’de "Slush", iOS kullanıcıları App Store’da "Slush" arayarak indirebilir.
* Eski Sui Wallet sürümü **17 Şubat 2026** itibarıyla desteklenmeyecek, yeni Slush sürümünü kullanın.
* Mobil uygulamada hesap oluşturma akışı eklentiyle aynıdır: "Passphrase" seçeneğiyle 12 kelimelik hesap oluşturun veya içe aktarın (sosyal giriş ya da özel anahtarla içe aktarma da yapabilirsiniz), kurtarma ifadesini kaydedin ve parola belirleyin.
* Geliştiriciler "Profile → Network" ile ana ağ / test ağı / geliştirme ağı arasında geçiş yapabilir; test SUI’yi Sui’nin resmi faucet’inden alabilirsiniz: [https://faucet.sui.io/](https://faucet.sui.io/).

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-welcome.png" alt="Slush mobil karşılama sayfası"><figcaption><p>Slush mobil: karşılama sayfası</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-create.png" alt="Slush mobil hesap oluşturma"><figcaption><p>Slush mobil: hesap oluşturma yöntemini seçin</p></figcaption></figure>

## Sonuç ve önemli notlar

* Parolayı da kurtarma ifadesini de güvenle saklayın: parola cüzdanı açar, kurtarma ifadesi cüzdanı geri yükler; kaybettiğinizde geri alınamaz.
* Eklenti kurulumu bittikten sonra GTokenTool sayfasına dönüp **Cüzdan bağla**’ya tıklayın ve listeden Sui Wallet (Slush) seçerek bağlanabilirsiniz.
* Test ağındaki SUI’nin gerçek değeri yoktur; ana ağda token oluşturma ve işlemler için gerçek SUI gerekir.
* Resmi cüzdanın adı Slush oldu; kurulum sırasında `Sui Wallet` veya `Slush` araması yapabilirsiniz.
* İşlemleri güvenilir bir cihazda yapmanız, gizli sekmede veya ortak kullanılan bir bilgisayarda cüzdan oluşturmamanız önerilir.

## Sıkça sorulan sorular

### S: Sui Wallet ile Slush arasındaki ilişki ne?

**C:** Aynı resmi cüzdandır, Slush yeni marka adıdır; eklenti ve mobil uygulama aynı ekip tarafından geliştirilir.

### S: Suiet cüzdanı hâlâ kullanılabilir mi?

**C:** Hayır. Suiet 14 Kasım 2026’da hizmetini durdurdu ve Chrome uzantısı kaldırıldı; Sui Wallet (Slush) veya Sui destekleyen başka bir cüzdana geçin.

### S: Faucet’ten alınan SUI kullanılabilir mi?

**C:** Yalnızca Testnet / Devnet üzerinde kullanılabilir ve gerçek değeri yoktur; ana ağda token oluşturmak için gerçek SUI gerekir.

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
