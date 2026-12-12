---
description: "Metni veya hex verisini işlem calldata’sına yazın; tek cüzdanla yazma ya da çok cüzdanlı toplu işlem."
---

# EVM inscription yazımı: metni işlem verisine yazma

**[Aracı aç](https://www.gtokentool.com/tr/tool/inscriber?chainId=56)** <!-- tool-cta -->

Inscription yazımı bir basım sözleşmesini çağırmaz; bunun yerine bir UTF-8 metnini veya hex verisini olduğu gibi işlemin calldata’sına koyar, işlemi cüzdanın kendisine gönderir ve yanına 0 yerel coin ekler. İşlemin başarılı olması yalnızca verinin zincire yazıldığını gösterir; inscription’ın geçerli olup olmadığına ilgili protokolün Indexer’ı karar verir.

## Önkoşullar

1. Inscription aracını açın: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56), üst çubuktan verinin yazılacağı ağa geçin.
2. Yazılacak içeriği hazırlayın: düz metin, BSC-20 tarzı JSON veya doğrudan hex calldata. Tek kayıt için üst sınır 64 KB; içerik uzadıkça daha fazla gas harcanır.
3. Tek cüzdanla yazmak için cüzdanı bağlamanız yeterlidir; çok cüzdanlı toplu işlem için önce bu cihazdaki cüzdan kasasından cüzdan aktarmanız veya oluşturmanız gerekir. Tek maliyet zincir üstü gas ücretidir, platform hizmet ücreti alınmaz.

## Adımlar

### 1. Şablon seçin veya içeriği doğrudan girin

«Inscription verisi» kartının sağ üstünden `Metin modu` / `Hex` arasında geçiş yapın. `Inscription şablonu` listesinden «Genel metin · Raw», «BSC-20 Mint şablonu» veya «Özel JSON» seçebilirsiniz; `Şablonu doldur`a tıkladığınızda içerik kutusuna yazılır, üzerinde istediğiniz gibi değişiklik yapabilirsiniz. Giriş kutusunun altında bayt sayısı anlık görünür, örneğin `59 bytes · tek kayıt üst sınırı 64 KB`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Şablonu doldurun veya içeriği elle yazın; altında bayt sayısı görünür</p></figcaption></figure>

Sayfa içeriği UTF-8 olarak olduğu gibi kodlar; JSON sırasını değiştirmez, karakter eklemez — içerik neyse zincire de o yazılır.

### 2. İşlem önizlemesini kontrol edin

Sağdaki «İşlem önizlemesi» imzadan önceki tüm kritik bilgileri listeler: gönderen cüzdan, alıcı adres (cüzdanın kendisi), eklenen tutar `0 BNB`, cüzdan bakiyesi, tahmini gas ve gas kullanımı, ayrıca nihai Calldata ve içerik hash’i.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>İmzadan önce nihai calldata’yı ve tahmini gas’ı kontrol edin</p></figcaption></figure>

Calldata’nın sağ üstündeki `Kopyala` ile bir arşiv kopyası alabilirsiniz; içerik hash’i başka yerde kontrol ettiğiniz veriyle aynı olmalıdır.

### 3. Gerektiğinde gelişmiş ayarları açın

«Gelişmiş ayarlar» bölümünde `Gas Price (Gwei)` (boş bırakırsanız otomatik), `Gas Limit` (boş bırakırsanız otomatik tahmin), `Yürütme sayısı` (cüzdan başına 1–50) ve en az / en çok gecikme (saniye) girilebilir. Toplu modda ayrıca `Eşzamanlı cüzdan sayısı` seçilir (1 ile 5 arası; varsayılan 1 sıralı çalıştırır).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Gelişmiş ayarlar: gas, yürütme sayısı, gecikme ve eşzamanlılık</p></figcaption></figure>

### 4. Kontrol edin ve yazın

`Kontrol et ve yaz`a tıkladığınızda «Inscription işlemini onayla» penceresi açılır: cüzdan, ağ, alıcı adres, eklenen tutar, veri boyutu ve yazılacak tam veri burada yer alır. Her şey doğruysa `İmzala ve gönder`e tıklayın ve cüzdanda onaylayın.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>Onay penceresi cüzdanı, ağı, veri boyutunu ve tam içeriği listeler</p></figcaption></figure>

## Sonuç ve önemli notlar

* İşlem onaylandıktan sonra veri o işlemin calldata’sında durur; «Yerel yürütme kayıtları» hash’i ve durumu kaydeder, `Kaydı kopyala` ile dışa aktarıp kontrol edebilirsiniz.
* Yazma işleminin başarılı olması Mint’in başarılı olduğu anlamına gelmez. Ticker’ın ilk kez görünüp görünmediği, toplam arz ve holder bakiyeleri ilgili protokolün Indexer’ı tarafından hesaplanır; sayfa bu durumu taklit etmez.
* Aynı cüzdan önce bekleyen (pending) nonce değerini okur, sonra nonce + 1 ile art arda yayınlar ve hepsi gönderildikten sonra makbuzları topluca bekler. Aynı tarayıcıdaki başka bir sekmede yazma işlemi sürerken sayfa ikinci çalıştırmayı engeller.
* Çok cüzdanlı toplu işlemde bu cihazdaki şifreli kasadan cüzdanlar tek tek imzalar, özel anahtarlar yüklenmez. «Başarısız olandan sonra diğer cüzdanlarla devam et» kutusunu işaretlerseniz başarısız cüzdanı atlayıp devam eder.
* İçerik zincire yazıldıktan sonra değiştirilemez; göndermeden önce Calldata ve hash’i bir kez daha karşılaştırın.

## Sıkça sorulan sorular (SSS)

### S: Alıcı adres neden «cüzdanın kendisi»?

**C:** Bu tür inscription’larda basım sözleşmesi yoktur; verinin kendisi işlemin içeriğidir. Kendine gönderilen işlem transfer içermez, yalnızca calldata’yı zincire yazar.

### S: Yazma sırasında sözleşme adresi girmem gerekir mi?

**C:** Hayır. Araç sıradan bir EVM işlemi oluşturur; yalnızca içerik, cüzdan ve ağ gerekir.

### S: Çok cüzdanlı toplu işlemde her cüzdanı tek tek onaylamam mı gerekir?

**C:** Hayır. Toplu modda kasadaki cüzdanlar yerel olarak imzalar ve işlemler sırayla (veya seçtiğiniz eşzamanlılık sayısıyla) gönderilir; özel anahtarlar yalnızca cihazda kalır, yüklenmez.

### S: Bir inscription en fazla ne kadar olabilir?

**C:** Tek kayıt için üst sınır 64 KB. İçerik büyüdükçe calldata ve gas artar; üst sınırı aşarsanız giriş kutusunun altında doğrudan uyarı çıkar.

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
