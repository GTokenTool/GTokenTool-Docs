---
description: GoDaddy’de alan adı satın alın ve CNAME ile GTokenTool’a yönlendirin.
icon: globe
---

# Alan adı çözümleme eğitimi

## GoDaddy’de alan adı satın alma

### 1. GoDaddy’yi açın ve hesap oluşturun

[GoDaddy’ye git](https://www.godaddy.com/tr-tr)

![GoDaddy Türkçe ana sayfa ve alan adı araması](.gitbook/assets/domain-godaddy-home-tr.png)

GoDaddy ana sayfa（Türkiye - Türkçe）. Gezinme: Alan Adları, Web Siteleri, E-posta, Hosting. Arama alanı ve alan adı ara düğmesi. Sağ üstte: Oturum aç.

### 2. Alt bilgiyi kontrol edin（dil ve yasal bağlantılar）

Güncel herkese açık alt bilgi dil/para birimi seçici ve yasal bağlantıları gösterir. **Ödeme yöntemi logoları herkese açık alt bilgide（veya hesapsız sepette）görünmez.** Artık orada olmayan ödeme simgelerini aramayın.

![GoDaddy alt bilgi（Türkçe）](.gitbook/assets/domain-godaddy-footer-tr.png)

Alt bilgi（Türkçe）: Türkiye - Türkçe, USD $, yasal ve gizlilik bağlantıları. Ödeme logosu yok.

### 3. İstediğiniz alan adını arayın

Arama kutusuna adı yazın. Aşağıdaki örnek yalnızca eğitim için sahte bir addır.

![GoDaddy alan adı arama sonuçları（Türkçe）](.gitbook/assets/domain-godaddy-search-tr.png)

Alan adı araması（Türkçe）. Sekmeler: sonuçlar / geçmiş / favoriler / premium alan adları. Sepete ekle düğmesi. Ekrandaki fiyatlar GoDaddy’nin güncel teklifleridir.

### 4. Sepeti açın

Alan adını seçtikten sonra sepeti açın. Herkese açık sepet oturum açmadan görülebilir. **Ödemeden önce durun.**

![GoDaddy sepeti（İngilizce arayüz）](.gitbook/assets/domain-godaddy-cart-en.png)

Herkese açık sepet ekran görüntüsü İngilizcedir（Your Cart, Ready for Checkout）. Ödeme formu / kart alanları açılmadı. Sepette de ödeme yöntemi logosu yoktur.

### 5. Ödemeyi GoDaddy’de tamamlayın

Hazır olduğunuzda GoDaddy ödeme adımına devam edin ve orada ödeyin. Bu eğitim kart girişi veya tamamlanmış satın almayı anlatmaz.

## Alan adını GTokenTool’a yönlendirme

### 1. Ürünlerim ve DNS oturum açmayı gerektirir

Hesapsız [Ürünlerim](https://account.godaddy.com/products?go_redirect=disabled) açmak oturum açma sayfasına götürür. **Ürünlerim, DNS düzenleyici, CNAME ekleme ve kaydetme GoDaddy hesabı olmadan gösterilemez.** Bu arayüzleri uydurmuyoruz.

![GoDaddy oturum açma duvarı（Ürünlerim）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（İngilizce）. Yalnızca oturum açma duvarını doğrular — DNS arayüzü açılmadı.

Kendi hesabınızla oturum açtıktan sonra: **My Products** → alan adını seçin → **DNS** → **Add New Record**.

### 2. CNAME ekleyin（oturum açtıktan sonra）

DNS sayfasında（oturum gerekli）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Kaydı kaydedin.

### 3. GTokenTool konsolu — alan adı ayarları

GTokenTool konsolunda alan adı ayarlarını açın, `ido.alan-adiniz` girin ve onaylayın. **Bu konsol adımı da ürün sitesinde oturum/cüzdan gerektirir**, bu yüzden herkese açık ekran görüntüsü yoktur.

### 4. Çözümleme tamam

Yeni satın alınan bir alan adı yayılmak için yaklaşık bir saat sürebilir（sıkça \~10 dakika）. Ardından IDO sitesi için `ido.alan-adiniz` açın. Bir saatten sonra hâlâ çalışmazsa desteğe başvurun.

### GTokenTool ile bağlantı

* **💬 Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Güncellemeleri takip edin](https://x.com/gtokentool)
* **📚 Belgeler**: [Docs’u okuyun](https://docs.gtokentool.com/tr)
* **💻 Açık kaynak**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Video eğitimler**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Risk açıklaması
>
> GTokenTool bu duyuruyu herhangi bir zamanda, yalnızca kendi takdirine göre ve herhangi bir nedenle, önceden bildirimde bulunmaksızın değiştirebilir, düzeltebilir veya geri çekebilir.
>
> Yukarıdaki bilgiler yalnızca referans içindir. GTokenTool bu platformdaki herhangi bir sanal varlığı, ürünü veya promosyonu önermez veya garanti etmez. Sanal varlık fiyatları oldukça oynaktır ve işlem yapmak önemli risk taşır. **Dikkatli yatırım yapın.**
