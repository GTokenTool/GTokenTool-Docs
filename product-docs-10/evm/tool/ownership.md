---
description: "Zincir üstündeki owner() değerini okuyun; sözleşme sahipliğini yeni adrese devredin veya kalıcı olarak bırakın."
---

# Sahiplik aracı: sözleşme sahipliğini devretme / bırakma

**[Aracı aç](https://www.gtokentool.com/tr/tool/ownership?chainId=56)** <!-- tool-cta -->

Sahiplik aracı önce sözleşmenin `owner()` değerini okur ve mevcut sahibi karşınıza koyar; sonra kime devredeceğinize ya da tamamen bırakacağınıza karar verirsiniz. Bıraktıktan sonra ücret değiştirme, ek basım, kara liste gibi ayarlar herkes için devre dışı kalır — sizin için de. Her iki yazma işlemi de imzadan önce bir kez simüle edilir.

## Önkoşullar

1. Sahiplik aracını açın: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56), üst çubuktan tokenın bulunduğu ağa geçin.
2. **Sözleşme sahibi cüzdanı** hazırlayın: devretme ve bırakma yalnızca mevcut sahip tarafından başlatılabilir; başka bir cüzdanla sayfa izin vermez.
3. Devretmeden önce yeni sahip adresine karar verin (uzun vadede yönetilebilecek bir cüzdan olmalı); bırakmadan önce pazarlama cüzdanına ve temettülere ödemelerin düzgün ulaştığını doğrulayın.

## Adımlar

### 1. Token adresini girin, mevcut sahibi okuyun

«Token sözleşmesi» kartına token adresini girin ve `Sahibi oku`ya tıklayın. Kutunun altında zincirin bildirdiği ad, kısaltma ve ondalık basamak görünür; adresi yanlış kopyalamadığınızı böylece doğrularsınız. Alt satırda `Mevcut sahip: 0x…` yazar. Sözleşmede `owner()` metodu yoksa sayfa okumanın başarısız olduğunu bildirir.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>owner() okunur, kutunun altında token bilgileri ve mevcut sahip görünür</p></figcaption></figure>

Mevcut cüzdan sahip değilse kartın altında «Mevcut cüzdan 0x… bu sözleşmenin sahibi değil (0x…), lütfen sahiplik cüzdanına geçip işlemi tekrarlayın» uyarısı çıkar ve iki işlem düğmesi gri kalır.

### 2. Sahipliği devretme

«Sahipliği devret» kartına yeni sahip adresini girin, `Sahipliği devret`e tıklayın ve cüzdanda onaylayın. İşlem durumu simülasyondan imza beklemeye, oradan onaylandıya geçer. Örnek görselde bağlı cüzdan bu sözleşmenin sahibi olmadığı için düğme gridir; sahip cüzdanına geçtiğinizde düğme tıklanabilir olur.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Yeni sahip adresini girip devri gönderin</p></figcaption></figure>

### 3. Sahipliği bırakma

«Sahipliği bırak» kartı önce sonuçları açıklar: bırakmadan önce pazarlama cüzdanına ve temettülere ödemelerin ulaştığını doğrulayın. İşlem ücretleri «eşik ayarla» değerine ulaşana kadar birikir ve ancak o zaman otomatik olarak takas edilir; işlem hacmi düşük, likidite çok az ya da yakılan token miktarı fazlaysa bu eşiğe uzun süre ulaşılamayabilir ve bıraktıktan sonra eşiği düşürmek mümkün olmaz. `Sahipliği bırakmanın geri alınamaz olduğunu ve geri getirilemeyeceğini anlıyorum` kutusunu işaretleyin, ardından kırmızı `Sahipliği bırak` düğmesine tıklayın (onu da yalnızca sahip cüzdanı tıklayabilir).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Onay kutusunu işaretledikten sonra bırakma gönderilebilir</p></figcaption></figure>

## Sonuç ve önemli notlar

* Devir başarılı olduğunda sahip yeni adres olur; bırakma başarılı olduğunda sahip sıfır adresidir ve `Sahibi oku` tekrar tıklandığında «(sahiplik bırakıldı)» yazar.
* Bırakma geri alınamaz: sahip kalmadıktan sonra ücret değiştirme, ek basım, limit, kara liste gibi yönetim metotları herkes için devre dışı kalır.
* Bu iki işlemi yalnızca sahip gönderebilir; diğer cüzdanlar uyarı ve gri düğme görür. Bu bir sayfa korumasıdır, arıza değildir.
* Her iki işlem de yalnızca zincir üstü gas harcar; sayfa ayrıca hizmet ücreti almaz.
* Yazmadan önce sayfa işlemi bir kez simüle eder; simülasyon başarısız olursa boşa gas ödemezsiniz.

## Sıkça sorulan sorular (SSS)

### S: Sahipliği bıraktıktan sonra fikir değiştirilebilir mi?

**C:** Hayır. Sözleşmede sahip kalmadıktan sonra kimse yönetim metotlarını çağıramaz; alıcılar bunu genelde bir güvenlik sinyali sayar.

### S: «Bu sözleşmenin sahibi değil» uyarısı çıkarsa ne yapmalıyım?

**C:** Bağlı cüzdan owner değildir. Sözleşmeyi dağıtan veya devralan cüzdana geçin, sahibi yeniden okuyup işlemi tekrarlayın.

### S: Sahip okuma neden başarısız olur?

**C:** Sözleşmede `owner()` metodu olmayabilir ya da farklı bir yetki modeli (çok imzalı, AccessControl, proxy yöneticisi) kullanılıyor olabilir. Bu tür sözleşmeler bu araçla devredilemez veya bırakılamaz.

### S: Önce devretmeli miyim, yoksa doğrudan bırakmalı mıyım?

**C:** Hâlâ yönetecek biri gerekiyorsa devredin; kimsenin ayar değiştirememesini istiyorsanız doğrudan bırakın. Önce devredip sonra bırakabilirsiniz; tersi mümkün değildir.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
