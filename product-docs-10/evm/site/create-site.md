---
description: "Web sitesi oluşturma: proje bilgilerini girin, şablon seçin, metin otomatik oluşsun; kalite kontrolünden sonra yayınlayın"
---

# Web sitesi oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/site/new?chainId=56)** <!-- tool-cta -->

[Web sitesi oluşturma](https://www.gtokentool.com/site/new?chainId=56) sayfasında soldan proje bilgilerini girin, sağda anlık önizlemeyi görün. Sözleşme adresi girildiğinde token adı, kısaltma ve ondalık basamak otomatik okunur; metin önce otomatik olarak oluşturulur, memnun kalana kadar düzenleyin ve kalite kontrolü tamamen yeşile döndükten sonra yayınlayın. Böylece `{prefix}.gtokensite.com` adresinde kendi siteniz hazır olur.

Şu an yayınlama ücretsizdir; özel alan adını kendiniz satın alıp DNS kayıtlarını yapılandırmalısınız.

## Önkoşullar

1. Bir tarayıcı cüzdanı: MetaMask veya herhangi bir EVM cüzdanı. Site cüzdan adresine bağlıdır; taslağı kaydetmek, yayınlamak ve silmek imza gerektirir. İzleme (watch-only) cüzdanı imza atamaz.
2. Proje bilgileri: proje adı (en fazla 6 karakter) ve tek cümlelik tanıtım; tanıtımı boş bırakırsanız zincir üstü verilere göre otomatik bir paragraf eklenir.
3. Sözleşme adresi (isteğe bağlı): girildiğinde token adı, kısaltma ve ondalık basamak otomatik okunur. Girmeseniz de site oluşturabilirsiniz, yalnızca sayfada token verileri görünmez.
4. Alan adı öneki: yalnızca İngiliz alfabesi harfleri, rakamlar ve tire kullanılabilir; ilk gelen alır. Varsayılan adres `{prefix}.gtokensite.com` olur. Özel alan adını kendiniz satın almalı ve DNS’e bir CNAME kaydı eklemelisiniz: ana makine kaydı `www`, kayıt değeri `sites.gtokentool.com`.
5. Şablon ve tema: 3 şablon (Coral Chain, Cartoon Token, Field Journal), her şablonda 3 tema. Logo isteğe bağlıdır; boş bırakılırsa proje adının ilk harflerinden yer tutucu bir kare oluşturulur.

## Adımlar

### 1. Cüzdanı bağlayın

Yayın sayfasını açın ve cüzdanı bağlayın. Sağ üstte cüzdan adresi göründükten sonra «Sahip cüzdan» bu adresi gösterir; sonraki tüm kaydetme ve yayınlama işlemleri bu cüzdanla imzalanır.

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>Solda bilgileri girin, sağda anlık önizleme</p></figcaption></figure>

### 2. Proje bilgilerini girin

Sırayla proje adını, sözleşme adresini (isteğe bağlı), ağı, proje türünü ve tek cümlelik tanıtımı girin; ardından alan adı önekini yazın veya «Proje adına göre doldur»a tıklayın, gerekirse logo yükleyin.

### 3. Şablon ve tema seçin

«Şablon» bölümünden bir şablon seçin, «Tema» bölümünden renk paletini belirleyin. Sağdaki kalite kontrol listesi şablonu, metni, proje adını, uyumluluğu ve SEO’yu eşzamanlı olarak kontrol eder.

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 şablon, 3 tema; tek tıkla değiştirin</p></figcaption></figure>

### 4. Metni, SEO’yu ve iletişim bilgilerini ince ayarlayın

«Metin», «SEO» ve «İletişim» bölümleri varsayılan olarak otomatik oluşturulur; açıp değiştirebilirsiniz. İletişim bilgileri boşken de yayınlayabilirsiniz; doldurursanız sitenin alt bilgisinde görünür. Uyumluluk kontrolü, getiri vaadi gibi riskli ifadeleri engeller.

### 5. Alan adını girin ve yayınlayın

«Yayınla» bölümünde alt alan adı önekini doğrulayın; kendi alan adınızı kullanacaksanız özel alan adını girin ve yönergelere göre alan adı sağlayıcınızda CNAME kaydı ekleyin.

«Siteyi yayınla»ya (veya önce «Taslağı kaydet»e) tıklayıp cüzdanda imzalayın. Yayınlama yalnızca kalite kontrolü tamamen yeşilse önerilir; yayınladıktan sonra adres `{prefix}.gtokensite.com` olur.

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>Alt alan adı, özel alan adı ve yayınla düğmesi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Varsayılan adres `{prefix}.gtokensite.com` şeklindedir; özel alan adı için DNS kayıtlarının devreye girmesi beklenir, genelde 10 dakika, yeni kaydedilen alan adlarında yaklaşık 1 saate kadar sürebilir.
* Taslağı değiştirip yeniden yayınlarsanız canlı site aynı projeden güncellenir; siteyi yeniden kurmanız gerekmez.
* Site cüzdana bağlıdır; cüzdan değiştirirseniz başkalarının sitelerini göremezsiniz. Silme işlemi de cüzdan imzası gerektirir.
* Yayınlama ücretsizdir; özel alan adı ve yenileme masrafları size aittir.
* Metinde getiri vaadi, anapara garantisi gibi ifadeler kullanmayın; uyumluluk kontrolü bunları engeller.

## Sıkça sorulan sorular (SSS)

### S: Web sayfası yazmayı bilmem gerekiyor mu?

**C:** Hayır. Şablon seçip proje bilgilerini girin, sayfa otomatik oluşur; metni kendiniz de düzenleyebilirsiniz.

### S: Sayfa içeriği nereden geliyor?

**C:** Ad, kısaltma, toplam arz ve sözleşme adresi zincirden okunur; sayfa sözleşmeyle çelişmez.

### S: Arama motorları sayfayı dizinler mi?

**C:** Evet. Sayfa gerçek HTML üretir ve kendi meta bilgilerini taşır; yayından önce SEO kontrolü de çalıştırılır.

### S: Yayınladıktan sonra değiştirilebilir mi?

**C:** Evet. Taslağı değiştirip yeniden yayınlayın; canlı site aynı projeden güncellenir.

### S: Özel alan adı nasıl yapılandırılır?

**C:** Alan adını kendiniz satın alın, DNS’e CNAME ekleyin: ana makine kaydı `www`, kayıt değeri `sites.gtokentool.com`. Kayıtlar devreye girdikten sonra site bu alan adından açılır.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
