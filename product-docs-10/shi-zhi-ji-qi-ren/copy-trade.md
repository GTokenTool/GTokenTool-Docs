---
description: "Copy trading: bir tokenın V2/V3 havuzlarını izler, beyaz liste, tutar aralığı, oran ve yöne göre zincir üstü alım satımları otomatik kopyalar"
---

# Copy trading

**[Aracı aç](https://www.gtokentool.com/tr/bot/follow?chainId=56)** <!-- tool-cta -->

Copy trading tek bir KOL’ün hesabını değil, bir tokenın borsalardaki **tüm V2/V3 havuzlarını** izler (PancakeSwap, Uniswap ve bunların çeşitli ağlardaki kurulumları). Havuzda kurallara uyan bir alım satım gerçekleştiğinde burada da oranlı bir kopyası açılır. Tersi de mümkündür: başkası alırken siz satarsınız, başkası satarken siz alırsınız.

Dört temel ayar var: beyaz liste «kimi takip edeceğinizi», tutar aralığı «hangi büyüklükteki emirlerin kopyalanacağını», oran «ne kadar kopyalanacağını», yön ise «alımı mı satımı mı takip edeceğinizi» belirler. Kural eşleştiğinde işlem doğrudan gönderilir, ikinci bir onay istenmez; bu yüzden varsayılanlar temkinlidir. Önce küçük tutarla doğrulayın, sonra artırın.

İşlem cüzdanları doğrudan [piyasa değeri botunda](market-cap-robot.md) içe aktarılanlarla aynıdır, ayrıca yönetilmez. Copy trading bağımsız bir sayfadır; sitedeki başka bir sayfaya geçmek onu durdurmaz.

## Önkoşullar

1. Bir tarayıcı cüzdanı ve copy trading’in desteklediği bir ağa geçiş. Şu an desteklenenler: BNB Chain, BSC test ağı, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc. Diğer ağlarda doğrudan «Bu ağda copy trading desteklenmiyor» uyarısı çıkar. Kurulum adımları: [MetaMask kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. İşlem cüzdanları: [piyasa değeri botunun](market-cap-robot.md) cüzdan panelinden veya bu sayfadaki «Cüzdanları yönet» bölümünden oluşturun ya da içe aktarın. Her cüzdanda üç kalem için para bulunsun: bu copy trading işleminin tutarı, %5 hizmet ücreti ve en az 0.001 yerel coin gas payı.
3. Tokenın havuzu açılmış olmalı: tokenın PancakeSwap / Uniswap gibi bir V2 veya V3 borsasında havuzu bulunmalı. Sözleşme adresini girdikten sonra sayfa havuzları kendisi bulur; önce havuz adresini elle aramanız gerekmez.
4. Ücret: her işlemde işlem tutarının **%5**’i, fiyatlandırma coini cinsinden alınır (yerel coin havuzunda BNB, USDT havuzunda USDT). Alım emirlerinde cüzdandan düşülür, satım emirlerinde elde edilen tutardan kesilir. Ağa göre sabit ücret yoktur; abonelik olmadan da kullanılabilir.

## Adımlar

### 1. Copy trading sayfasını açın ve cüzdanı bağlayın

[Copy trading](https://www.gtokentool.com/bot/follow?chainId=56) sayfasını açın, üstteki ağ menüsünde BNB Chain seçili olduğunu doğrulayın, sağ üstteki «Cüzdanı bağla»ya tıklayın ve **Injected** seçeneğini seçin (MetaMask gibi tarayıcı eklentisi cüzdanları). Cüzdan bağlandıktan sonra işlem cüzdanlarını görebilir ve işlem gönderebilirsiniz.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. DEX’i seçin, token adresini girin, ücret kademesini belirleyin

«Copy trading ayarları» bölümünde önce DEX’i seçin (BNB Chain’de PancakeSwap V2/V3, Uniswap V2/V3), sonra kopyalanacak tokenın sözleşme adresini yapıştırın. Adres girildiğinde panel havuzları kendisi sorgular ve özet çubuğunda işlem çiftini, referans fiyatı ve izlenen havuzları gösterir.

V3 bir DEX seçtiyseniz işlem ücreti kademesini de seçmelisiniz: PancakeSwap V3’te 0.01% / 0.05% / 0.25% / 1%, Uniswap V3’te 0.01% / 0.05% / 0.3% / 1%. Bu DEX’te havuzu olmayan kademeler pasif görünür. Kademeler arasında fiyat farklıdır; hangisini takip edeceğinize siz karar verirsiniz. «Fiyatlandırma coini (havuz)» boş bırakılırsa yerel coin (BNB) havuzu kullanılır; USDT gibi başka bir fiyatlandırma coini de seçebilirsiniz.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>DEX’i seçin, token adresini girin; panel işlem çiftini ve izlenen havuzları bulur</p></figcaption></figure>

### 3. Beyaz listeyi, tutar aralığını ve yönü ayarlayın

**Beyaz liste** her satıra bir adres gelecek şekilde girilir ve yalnızca bu adreslerin işlemlerinin kopyalanmasını sağlar; boş bırakırsanız kimi takip edeceğiniz sınırlanmaz ve havuzdaki tüm işlemler hesaba katılır (sayfa bunu kırmızı yazıyla hatırlatır). **Hariç tutulan adresler** kopyalanmayacak adreslerdir; işlem cüzdanları otomatik olarak bu listeye eklenir, böylece kendi işlemlerinizi kopyalamazsınız.

**İzlenen tutar aralığı** fiyatlandırma coini cinsinden girilir (yerel coin havuzunda BNB); kaynak emrin tutarı alt sınırın altında veya üst sınırın üstündeyse kopyalanmaz, üst sınırı boş bırakmak sınırsız demektir. **Kopyalama oranı** kaynak emir miktarının yüzdesidir ve 1~500 aralığındadır: alım kopyalanırken kaynak emrin harcadığı BNB esas alınır; kaynak emir 1 BNB alıyorsa %100 oranla 1 BNB, %10 oranla 0.1 BNB alırsınız. Satım kopyalanırken kaynak emrin sattığı token miktarı esas alınır. **Kayma koruması** bu işlemde elinize geçecek en az miktarı hesaplar; varsayılan %10’dur.

Son olarak yönü işaretleyin: alım emirleri için «Alımı takip et» veya «Tersine sat», satım emirleri için «Satımı takip et» veya «Tersine al» seçilebilir; iki anahtardan yalnızca birini açabilirsiniz. Bu bölümün altında yazan kritik bilgiyi unutmayın: kural eşleştiğinde işlem doğrudan gönderilir, ikinci onay istenmez ve her işlemden tutarın %5’i hizmet ücreti olarak alınır.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Beyaz liste, tutar aralığı, oran, kayma ve alım satım yönü</p></figcaption></figure>

### 4. İşlem cüzdanlarını hazırlayın

«İşlem cüzdanları» kartını açın; burada piyasa değeri botuyla ortak kullanılan cüzdan havuzu listelenir ve tabloda adres / yerel coin bakiyesi / token bakiyesi / copy trading sırası sütunları bulunur. Copy trading bu cüzdanları sırayla dönüşümlü kullanır; her cüzdanda «bu tutar + %5 hizmet ücreti» karşılanmalı, üstüne gas için biraz yerel coin kalmalıdır.

Cüzdan yetmiyorsa veya başka bir grup kullanmak istiyorsanız kartın sağındaki «Cüzdanları yönet»e tıklayıp «Bot cüzdanları»nı açın ve orada özel anahtar içe aktarın ya da yeni cüzdan oluşturun. Copy trading çalışırken cüzdan havuzu değiştirilemez; önce durdurmanız gerekir.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>İşlem cüzdanları: adres, bakiye ve copy trading sırası</p></figcaption></figure>

### 5. Copy trading’i başlatın

«Copy trading’i başlat»a tıklayın, izleme başlar. Çalışma sırasında panelin üstünde kırmızı «Copy trading çalışıyor» şeridi görünür; yanında tara / eşleştir / yürüt / atla olmak üzere dört sayaç yer alır. Bu sırada ayarlar kilitlenir; değiştirmek için önce «Copy trading’i durdur»a basın. Sitedeki başka sayfalara geçmek durdurmaz; sayfayı kapatmak, yenilemek veya ağı değiştirmek durdurur.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>«Copy trading’i başlat»a tıklayarak havuz işlemlerini izlemeye başlayın</p></figcaption></figure>

## Sonuç ve önemli notlar

Başlattıktan sonra günlük satır satır yazar: izlenmeye başlanan işlem çiftleri ve havuz sayısı, gerçekte devreye giren ayarlar, her kopyalanan işlem veya atlama nedeni.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Çalışma günlüğü: izlenen havuzlar, devredeki ayarlar ve elenen işlemler</p></figcaption></figure>

* Günlükte «kaynak emir» olarak işaretlenen hash, kopyalamayı tetikleyen başkasının işlemidir; «işlem» olarak işaretlenen sizin gönderdiğinizdir. Hash’e tıklayıp blok gezgininde açabilirsiniz.
* Atlamalar iki biçimde yazılır: beyaz listede olmama, hariç tutulan adrese denk gelme, ilgili yönün kapalı olması gibi filtreler «son 1 dakikada filtrelenen» tek satırında toplanır ve işlem adedi verilir; tutarın aralık dışında kalması, cüzdan bakiyesinin yetmemesi, gas payının yetmemesi gibi durumlar o anda bir atlama satırı olarak yazılır. «Atlananları gizle» ile atlanan satırları gizleyebilirsiniz.
* %5 hizmet ücreti maliyetin yalnızca bir kalemidir; havuz işlem ücreti (V2’de yaklaşık %0.25–%0.3, V3’te seçtiğiniz kademe), kayma ve gas da hesaba katılmalıdır. Copy trading başkasının işlemini kurallara göre taşımaktır; kopyalanan alımın kâr getireceği garanti değildir.
* Beyaz liste boşken havuzdaki tutar aralığına giren her alım emri tetikler; önce bir iki adres girip oranı %10 civarına çekmeniz, küçük tutarla bir işlemi tamamlayıp sonra artırmanız önerilir.
* Tersine copy trading de gerçek parayla emir verir: başkası alırken siz satarsanız tek yönlü yükselişte trende karşı pozisyon açmış olursunuz; önce küçük tutarla doğrulayın.
* Üst çubuktan ağ değiştirmek copy trading’i anında durdurur (eski ağın havuzları izleniyordu). Tokenı veya ücret kademesini değiştirdiyseniz özet çubuğundaki «izlenen havuzlar»ı yeniden doğrulayın.
* İşlem cüzdanlarının özel anahtarları yalnızca bu cihazdaki tarayıcıda imzalanır; copy trading ayrıca özel anahtar saklamaz veya yüklemez. Cüzdan havuzu piyasa değeri botuyla aynıdır.

## Sıkça sorulan sorular (SSS)

### S: Copy trading özel anahtarı kullanıyor mu?

**C:** İşlem cüzdanları piyasa değeri botu panelinde oluşturulur ya da içe aktarılır ve imzalama bu cihazdaki tarayıcıda tamamlanır; copy trading ayrıca özel anahtar saklamaz ve yüklemez.

### S: Hangi ağlar destekleniyor?

**C:** BNB Chain, BSC test ağı, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc. Diğer ağlarda «Bu ağda copy trading desteklenmiyor: bu ağda kopyalanabilecek V2/V3 borsası tanımlı değil» uyarısı çıkar.

### S: Beyaz liste boş bırakılabilir mi?

**C:** Bırakılabilir, ama bu havuzdaki tüm işlemleri kopyalamak demektir; tutar aralığına giren her alım emri tetikler. Yalnızca belirli kişileri takip etmek istiyorsanız adresleri birer satır olarak beyaz listeye girin.

### S: Bazı işlemler neden kopyalanmadı?

**C:** Tutar aralığı, beyaz liste, hariç tutulan adresler ve yön bir kısmını baştan eler; eşleşse bile cüzdan bakiyesinin yetmemesi, gas payının yetmemesi veya düğüm gecikmesi yüzünden atlanabilir. Günlük somut nedeni yazar; kopyalanmayan kaynaklı sebepler tek satırda sayılarak toplanır.

### S: Hizmet ücreti nasıl hesaplanıyor?

**C:** Her işlemde tutarın %5’i, fiyatlandırma coini cinsinden alınır. Örneğin yerel coin havuzunda %100 oranla 1 BNB’lik bir alımı kopyalarsanız 1 BNB harcarsınız, ayrıca 0.05 BNB hizmet ücreti ödersiniz (gas hariç); satım emirlerinde elde edilen tutardan %5 kesilir.

### S: Copy trading ile piyasa değeri botu arasındaki ilişki ne?

**C:** Aynı işlem cüzdanlarını ve aynı düğüm listesini paylaşırlar; ancak copy trading ayrı bir sayfadır (/bot/follow) ve aralıklı hacim üretmek yerine havuzdaki gerçek işlemleri izler; ağ değiştiğinde copy trading durur.

### S: Tersine copy trading nedir?

**C:** Yönü tersine çevirmektir: kaynak emir alıyorsa siz satarsınız, kaynak emir satıyorsa siz alırsınız. Hedge yapmak veya düşüş sonrası toparlanmayı yakalamak için uygundur, ama o da gerçek emirdir ve zarar edebilir; önce küçük tutarla doğrulayın.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/GTokenTool/GTokenTool-Docs/)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
