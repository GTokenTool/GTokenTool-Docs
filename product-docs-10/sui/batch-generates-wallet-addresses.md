---
description: "Sui ağında toplu cüzdan oluşturma: adresleri ve özel anahtarları yerel olarak üretip Excel’e aktarın."
---

# Sui ağında toplu cüzdan oluşturma rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/walletManagement/batchCreateWallet)** <!-- tool-cta -->

Birden fazla Sui cüzdanını elle oluşturmak, özellikle kurtarma ifadelerini yedeklemek çok zaman alır. GTokenTool’un toplu cüzdan oluşturma aracıyla yalnızca adet girerek tarayıcınızda yerel olarak cüzdan adresleri ve özel anahtarlar üretip Excel tablosu olarak dışa aktarabilirsiniz; böylece toplu transfer veya piyasa yapıcı araçlara kolayca aktarabilirsiniz.

Oluşturma işlemi tamamen tarayıcıda gerçekleşir, sunucudan geçmez ve herhangi bir ücret alınmaz.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Güvenilir bir bilgisayar; oluşturmadan önce ağ bağlantısını kesmeniz önerilir.
2. Chrome, Edge gibi yaygın bir tarayıcıyla [https://sui.gtokentool.com](https://sui.gtokentool.com/) adresini açın.
3. Bu araç cüzdan bağlamayı gerektirmez ve SUI harcamaz.
4. Oluşturduktan hemen sonra Excel’e aktarıp özel anahtarları çevrimdışı yedekleyin; sayfayı yeniledikten sonra dışa aktarılmamış cüzdanlar kurtarılamaz.

## Adımlar

### 1. Toplu cüzdan oluşturma sayfasını açın

Açın: [https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Toplu cüzdan oluşturma sayfası"><figcaption><p>Toplu cüzdan oluşturma sayfası: adet girin</p></figcaption></figure>

### 2. Adedi girin ve cüzdanları oluşturun

Oluşturmak istediğiniz cüzdan sayısını yazın ve **Cüzdan oluştur**’a tıklayın. Tarayıcı adresleri ve özel anahtarları yerel olarak üretir ve aşağıdaki tabloda gösterir.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Oluşturulan cüzdanlar"><figcaption><p>Cüzdan oluşturma: adres ve özel anahtar listesi</p></figcaption></figure>

### 3. Excel’e aktarın ve yedekleyin

**Excel’e aktar**’a tıklayarak adresleri ve özel anahtarları yerel diske kaydedin. Çevrimdışı yedeklemeniz önerilir; bulut sürücüsüne veya mesajlaşma uygulamalarına yüklemeyin.

## Sonuç ve önemli notlar

* Toplu cüzdan oluşturma bir topluluk hizmetidir ve **ücret alınmaz**.
* Özel anahtarlar yalnızca oluşturma ve sonraki içe aktarmalar için kullanılır; oluşturma tarayıcıda yerel olarak gerçekleşir ve platform bunları saklamaz.
* Oluşturulan cüzdanları geçici cüzdan olarak kullanmanız, ana varlıklarınızı bunlarda tutmamanız önerilir.
* Sayfayı yeniledikten veya kapattıktan sonra dışa aktarılmamış cüzdanlar kurtarılamaz; mutlaka önce dışa aktarıp yedekleyin.
* Toplu transfer, piyasa değeri botu gibi araçlara aktardıktan sonra önce küçük tutarlarla test etmeniz önerilir.

## Sıkça sorulan sorular

### S: Cüzdanlar yerel olarak mı oluşturuluyor?

**C:** Evet. Adresler ve özel anahtarlar tarayıcıda yerel olarak üretilir, sunucudan geçmez. Yine de ağ bağlantısını keserek ve güvenilir bir cihazda çalışmanız önerilir.

### S: Dışa aktarılan özel anahtarlar hangi biçimde?

**C:** Tabloda cüzdan adresi ve Base64 özel anahtar olmak üzere iki sütun bulunur; doğrudan bu platformun toplu araçlarına aktarabilirsiniz.

### S: Toplu cüzdan oluşturmak güvenli mi?

**C:** Oluşturma süreci yerel olarak tamamlanır ve platform özel anahtarları saklamaz; risk esas olarak cihaz ortamından ve özel anahtarların saklanmasından kaynaklanır. Bu iş için ayrı bir cihaz kullanın, anahtarları hemen dışa aktarıp çevrimdışı saklayın; ekran görüntüsü almayın ve kimseyle paylaşmayın.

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
