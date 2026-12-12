---
hidden: true
---

# 📤 Solana otomatik satış rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/AutoSell)** <!-- tool-cta -->

## Önkoşullar

1. Bir bilgisayar veya telefon
2. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. Toplu işlem yapacak cüzdanın özel anahtarı
4. Toplu işlem için gereken tokenler
5. İşlem GAS’ini ödemek için bir miktar SOL

## Önemli notlar

1. Bot `tek rota` modunda çalışır: yani SOL havuzunda yalnızca SOL ile işlem yapılabilir.
2. Bot tüm havuz türlerini destekler.
3. Yeni açılan projelerde fiyat istikrarsızdır; işlemin başarılı olması için çoğu zaman `kaymayı artırmak` gerekir.
4. İşlem başarısızlıklarının çoğu şu nedenlerden kaynaklanır: bakiye yetersizliği (parametrelerin yanlış girilip girilmediğine bakın), işlem süresinin dolması (düğüm yavaş), akışa uyulmaması (örneğin havuz sorgulanmadan işlem başlatılması), düşük işlem ücreti (işlem ücreti artırılabilir).
5. Özel anahtarınız platformda saklanmaz; tüm işlemler ön yüzde yürütülür, gönül rahatlığıyla kullanabilirsiniz. Endişeleniyorsanız yeni bir cüzdanla işlem yapabilirsiniz.

## Solana otomatik satış işlem akışı

### 1. Cüzdanı bağlayın

Solana otomatik satış sayfasına gidin: [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), sağ üst köşede cüzdanı bağlayın ve Main ağını seçin.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Toplu işlem yapılacak tokeni girin

Token sözleşmesini girerek tokeni arar ve hedef tokeni seçersiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Ardından ilgili temel tokeni seçin.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. İşlem havuzu id’sini kontrol edin

Tokeni seçtikten sonra ekranın en altındaki günlüğe kaydırın ve mevcut işlem havuzu id’sini ve güncel fiyatı inceleyin. `Günlüğü temizle`ye tıklayarak günlük bilgilerini silebilirsiniz; günlüğü temizledikten sonra işlem havuzu id’sini yeniden doğrulamak isterseniz `Havuzu sorgula` düğmesine tıklayabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. İlgili yapılandırma parametrelerini ayarlayın

**İşlem modu:** önce al sonra sat; yalnızca sat, alım yapma.

**Tutar:** aralarından seçim yapabileceğiniz dört yöntem var.

* Tümü: tüm tokenleri tek seferde alır, fiyatı ve kaymayı dikkate almaz.
* Rastgele: belirlenen tutar aralığına göre rastgele token alır.
* Sabit: sabit miktarda SOL ile alım yapar.
* Rastgele yüzde: belirlenen yüzde aralığına göre rastgele token alır.

**Satış miktarı (%):** satış tutarının yüzdesi.

**Fiyat değişimi (%):** satış sırasındaki fiyatı belirler. <mark style="color:purple;">Önce al sonra sat</mark>: fiyat değişimi yüzdesi %2 ise ve 100 fiyatından alım yapıldıysa, satış 102 fiyatından gerçekleşir. <mark style="color:purple;">Yalnızca sat, alım yapma</mark>: fiyat değişimi yüzdesi %2 ise ve güncel fiyat 100 ise, satış fiyatı 102 olur ve tüm cüzdanlar 102 fiyatından satış yapar. <mark style="color:purple;">Belirlenen satış süresi içinde bu fiyata ulaşılmazsa, satış süresi dolduğu andaki fiyattan satış yapılır.</mark>

**Satış süresi:** her alımdan sonra satış işlemini yürütmek için beklenen süre, saniye cinsinden.

**İşlem aralığı:** cüzdanlar arasındaki işlem aralığı, saniye cinsinden.

**Kayma:** her işlemde kabul edilebilir azami fiyat aşınması. Yeni listelenen tokenlerde kayma biraz daha yüksek tutulmalıdır.

**RPC:** varsayılan düğüm herkese açıktır ve işlem hızı düşüktür; hızı artırmak istiyorsanız kendi rpc düğümünüzü girebilirsiniz.

**PUMP havuz sorgulanamıyor**: PUMP havuzu sorgulanamadığında bu seçeneği açın.

**Otomatik DEX seçimi**: DEX’i biliyorsanız manuel olarak seçebilirsiniz. DEX’i bilmiyorsanız bu seçeneği açabilirsiniz. <mark style="color:purple;">Manuel DEX seçimiyle işlem başarılı olmazsa, otomatik DEX seçimine geçip işlemi yeniden deneyin.</mark>

**Gas:** işlem hızınızı belirli ölçüde etkiler; işlem ücreti ne kadar yüksekse ilke olarak işlem hızı da o kadar yüksektir.

* Varsayılan: ek 500000 gas harcanır, yaklaşık 0.000175 SOL.
* Hızlı: ek 1000000 gas harcanır, yaklaşık 0.00035 SOL.
* Diğer: kendi özel gas ücretinizi girebilirsiniz.

{% hint style="warning" %}
Düğümümüz ihtiyacınız olan iş parçacığı gereksinimini karşılamıyorsa özel bir düğüm satın alın.

"Dur" düğmesine tıkladığınızda iş parçacığı durmuyorsa, durana kadar birkaç kez tıklayın. Tümünü sat seçeneğini seçerseniz otomatik olarak durur.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Toplu cüzdanları içe aktarın ve parametreleri ayarlayın

Toplu cüzdanları içe aktarın ve cüzdan bakiyelerini sorgulayın. `Cüzdanları yenile`ye tıklayarak bakiyeleri güncelleyebilir, `Sil` işlem düğmesiyle cüzdanı silebilir, satış düğmesiyle tek bir cüzdan için satış yapabilirsiniz. `Fiyat değişimi` ve `Satış süresi` değerlerini girin. <mark style="color:purple;">Yukarıda ayar yaptıysanız burada tekrar ayarlamanız gerekmez; bu durumda tüm cüzdanlar yukarıdaki parametreleri kullanır. Her cüzdan için ayrı parametre de belirleyebilirsiniz.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Toplu işlemi başlatın

İşlem günlüğünü gerçek zamanlı olarak izleyebilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | token oluşturma, toplu airdrop ve piyasa yapıcı botlar dahil Solana araç seti**_](https://sol.gtokentool.com)

**Güvenli ve açık kaynak: Solana kullanıcılarına en pratik tek durak deneyimi sunar.**



GTokenTool topluluğu:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter:  [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">bu duyuruyu önceden haber vermeksizin, herhangi bir gerekçeyle ve tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar. Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. Lütfen yatırımınızı dikkatle yapın.</mark>_
