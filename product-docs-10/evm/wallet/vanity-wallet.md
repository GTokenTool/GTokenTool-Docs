---
description: "Tarayıcınızda yerel olarak özel anahtar tarayın; sonu 8888 gibi kolay hatırlanan standart EVM cüzdanları üretin."
---

# Vanity cüzdan

**[Aracı aç](https://www.gtokentool.com/tr/wallet/vanity?chainId=56)** <!-- tool-cta -->

Vanity cüzdan sürekli özel anahtar üretir, adresi türetir ve karşılaştırır; adres istediğiniz öneki veya soneki taşıyana kadar (en yaygını sonu 8888) devam eder. Sonuçta ortaya çıkan şey sıradan bir EVM cüzdanıdır: ek bir yetkisi yoktur, doğrudan MetaMask’a aktarılıp kullanılabilir.

## Önkoşullar

1. Bir EVM cüzdan araçları sayfası: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. İstediğiniz önek veya sonek. Onaltılık gösterimde yalnızca `0-9` ve `a-f` bulunur; örneğin `8888`, `6666`, `abcd`.
3. Hane sayısı arttıkça tarama yavaşlar: 3 hane birkaç saniye, 4 hane yaklaşık yarım dakika, 5 hane on dakikaları bulabilir.

## Adımlar

### 1. Önek veya sonek girin

Sayfayı açın ve «Sonek» alanına istediğiniz karakterleri yazın; önek istiyorsanız «Önek (isteğe bağlı)» alanını doldurun, `0x` yazmayın.

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>Önek / sonek girip taramayı başlatın</p></figcaption></figure>

### 2. Taramayı başlatın

`Taramayı başlat`a tıklayın; tarayıcı bu cihazda durmadan özel anahtar üretip adresleri karşılaştırır. Tarama sürerken kendi hâline bırakın, sayfayı kapatmayın.

### 3. Adresi ve özel anahtarı kaydedin

Adres öneki/soneki taşıdığında tarama durur ve sayfa adresi özel anahtarla birlikte gösterir. `Özel anahtarı kopyala` veya `Yedeği indir`e tıklayıp hemen çevrimdışı kaydedin.

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>Eşleşme bulunduğunda adres ve özel anahtar gösterilir</p></figcaption></figure>

## Sonuç ve önemli notlar

* Vanity cüzdan sıradan bir EVM cüzdanıdır, ek yetkisi yoktur; sadece adresi akılda kalıcı ve tanınması kolaydır.
* Özel anahtarlar yalnızca bu cihazda oluşturulur, sunucuya yüklenmez; ama bu cihazda duruyorsa riski de bu cihazdadır.
* Özel anahtarları sohbet uygulamalarıyla göndermeyin; ortak kullanılan bir bilgisayarda işiniz bitince tarayıcı verilerini temizleyin.
* Vanity adresler genelde bot cüzdanı veya yakma cüzdanı olarak kullanılır; uzun vadeli fonları donanım cüzdanında tutun.

## Sıkça sorulan sorular (SSS)

### S: Vanity cüzdan güvenli mi?

**C:** Özel anahtar bu cihazda oluşturulur, kendi oluşturduğunuz cüzdanla aynıdır; dışa aktarıp çevrimdışı saklayın ve sıcak cüzdan olarak kullanın.

### S: 4 haneli sonek ne kadar sürer?

**C:** Karakter birleşimine bağlı; birkaç saniye de sürebilir, onlarca dakika da. Başlattıktan sonra kendi hâline bırakın, sayfayı tekrar tekrar yenilemeyin.

### S: Ana cüzdan olarak kullanılabilir mi?

**C:** Kullanılabilir, ancak vanity adresler daha çok bot cüzdanı veya küçük tutarlı cüzdan olarak tercih edilir; uzun vadeli fonlar için donanım cüzdanı önerilir.

### S: Tek seferde birden fazla oluşturulabilir mi?

**C:** Evet, «Toplu cüzdan oluşturma» ile tek seferde bir grup adres ve özel anahtar üretebilirsiniz.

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
