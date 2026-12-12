---
description: "TON’da tek tıkla token çıkarma akışının adım adım anlatımı"
---

# TON ağında tek tıkla token çıkarma rehberi

**[Aracı aç](https://ton.gtokentool.com/create)** <!-- tool-cta -->

**TON tek tıkla token çıkarma aracı**, proje ekipleri ve geliştiriciler için tasarlanmış verimli bir varlık çıkarma aracıdır; kullanıcıların TON ağında hızla kişiselleştirilmiş token oluşturmasını amaçlar. **Kod gerektirmeyen kullanım, hızlı zincir üstü onay ve yüksek güvenlik ile uyum** özellikleriyle öne çıkar; token parametrelerini özelleştirip sözleşmeyi tek tıkla dağıtabilirsiniz.

GTokenTool TON sitesinde token adı, kısaltma, ondalık, başlangıç basım miktarı, açıklama ve logo alanlarını doldurup cüzdanı bağlayarak dağıtım işlemini imzalarsınız; TON üzerinde Jetton tokenı çıkarmak için kod yazmanız gerekmez.

## Video rehberi

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Önkoşullar

1. Tonkeeper cüzdanı ([Tonkeeper cüzdan kurulumu rehberi](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Platform hizmet ücreti **5 TON**; zincir üstü gas ayrıca ödenir, tutar cüzdan onay ekranında görünen miktardır. Cüzdanda 5 TON hizmet ücreti ve üzerine biraz gas bulundurun.
3. Token logosu: Görsel 1M’ı geçmemeli; 256×256, şeffaf arka planlı PNG önerilir. Doğrudan görsel bağlantısı da kullanabilirsiniz.
4. Token bilgileri: Tam ad, kısaltma, ondalık (varsayılan 9), başlangıç basım miktarı, açıklama (isteğe bağlı).
5. Varsayılan olarak TON ana ağı kullanılır; test ağı için adresin sonuna `?testnet` ekleyin.

## Adımlar

### 1. Cüzdanı bağlayın

Token çıkarma sayfasını açın [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) ve sağ üstteki "Cüzdanı bağla" düğmesine tıklayın.

Açılan pencerede **Wallets** seçeneğini, ardından **Tonkeeper**'ı seçin ve cüzdana dönüp bağlantıyı onaylayın.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Sağ üstteki "Cüzdanı bağla" düğmesine tıklayın</p></figcaption></figure>

### 2. Token bilgilerini girin

**Logo:** "Görsel yükle"ye tıklayıp yerel görseli seçin (en fazla 1M) veya görsel bağlantısını doğrudan alana yapıştırın. 256×256, şeffaf arka planlı PNG önerilir.

**Token tam adı:** Tokenın adı, örneğin `GToken rehber örneği`; boşluk içerebilir, genellikle 1–3 kelimedir.

**Token kısaltması:** Cüzdan bakiyesinde görünen sembol, örneğin `GTD`; genellikle 3–5 büyük harftir.

**Token ondalığı:** Küsurat basamağı; varsayılan 9 basamaktır ve TON’un varsayılan ondalığıdır.

**Oluşturulacak token miktarı:** Dağıtım sırasında tek seferde basılıp oluşturan cüzdana gönderilen başlangıç token miktarı; küsuratlı olabilir.

**Açıklama:** İsteğe bağlı; projeyi tek cümleyle anlatın.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Token bilgilerini girin</p></figcaption></figure>

### 3. Ücretleri kontrol edin ve dağıtın

Sayfanın altındaki "Ücret dökümü" bölümünde **5 TON** platform hizmet ücreti listelenir; zincir üstü gas, cüzdan onay ekranında görünen tutardır.

Bilgilerin doğru olduğundan emin olduktan sonra "Dağıt"a tıklayın, Tonkeeper’da işlemi onaylayıp ücreti ödeyin ve zincire yazılmasını bekleyin. (Cüzdan penceresinin başlığı Keeper olarak görünebilir, aynı cüzdandır; cüzdan bağlı değilken düğme "Cüzdanı bağla" olarak görünür, bağlantı kurulduktan sonra "Dağıt"a dönüşür.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>İşlemi cüzdanda onaylayın</p></figcaption></figure>

### 4. Dağıtım tamamlandıktan sonra

Dağıtım başarılı olduğunda otomatik olarak token detay sayfasına yönlendirilirsiniz; orada sözleşme adresini, holder’ları ve token bilgilerini görüntüleyebilirsiniz.

* Ek basım yapmak, adı / kısaltmayı / açıklamayı değiştirmek veya yönetici yetkisinden vazgeçmek için "Token yönetimi" bölümünü kullanabilirsiniz.
* Yeni token Tonkeeper varlık listesinde otomatik görünmez; cüzdanın "Token ayarları" bölümünden görünürlüğü elle açabilirsiniz.

## Sonuç ve önemli notlar

* Sayfa token detay sayfasına yönlendiriliyor ve sözleşme adresi TON blok gezgininde görülebiliyorsa dağıtım tamamlanmıştır.
* Platform hizmet ücreti 5 TON’dur, zincir üstü gas ayrıca ödenir; kesin tutar cüzdan onay ekranındaki miktardır.
* Oluşturan cüzdan token yöneticisidir; adı, kısaltmayı, açıklamayı ve logoyu değiştirebilir, ek basım yapabilir. Değişiklik yapmayacağınızdan emin olduğunuzda yönetici yetkisinden vazgeçebilirsiniz (platform hizmet ücreti 2 TON, gas ayrıca ödenir; işlem geri alınamaz).

## Sıkça sorulan sorular

### S: 503 hatası ne anlama geliyor?

**C:** Ağ bağlantısı kararsız; sayfayı yenileyip tekrar deneyin.

### S: Tonkeeper cüzdanında tokenı neden göremiyorum?

**C:** Önce cüzdan adresinin doğru olduğunu kontrol edin; TON adreslerinin birden fazla sürümü vardır, gerçekten token çıkardığınız adrese geçmeniz gerekir. Ardından cüzdanın "Token ayarları" bölümünde ilgili tokenın görünürlüğünün açık olup olmadığına bakın.

### S: Token çıkarma cüzdanında ne kadar TON bulunmalı?

**C:** Platform hizmet ücreti 5 TON’dur, zincir üstü gas ayrıca ödenir. Cüzdanda 5 TON hizmet ücreti ve üzerine biraz gas bulundurun.

### S: Token adı ve kısaltmasında karakter sınırı var mı?

**C:** Sayfadaki ipuçlarına uyun: tam ad genellikle 1–3 kelime, kısaltma genellikle 3–5 büyük harftir.

### S: Dağıtımdan sonra token bilgileri değiştirilebilir mi?

**C:** Evet. Oluşturan cüzdan token yöneticisidir; "Token yönetimi" bölümünde adı, kısaltmayı, açıklamayı ve logoyu değiştirebilir, ek basım yapabilir. Değişiklik yapmayacağınızdan emin olduğunuzda yönetici yetkisinden vazgeçebilirsiniz (platform hizmet ücreti 2 TON, gas ayrıca ödenir; işlem geri alınamaz).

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
