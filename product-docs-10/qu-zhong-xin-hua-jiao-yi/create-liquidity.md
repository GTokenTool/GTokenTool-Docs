---
description: "GTokenTool ile tokenınıza V2 likidite ekleyin veya çekin; havuz yoksa yatırdığınız oranla oluşturulur."
---

# V2 likidite ekleme / çekme

**[Aracı aç](https://www.gtokentool.com/tr/addliquidity?chainId=56)** <!-- tool-cta -->

GTokenTool’un V2 likidite aracı «havuz oluşturma» ve «havuzdan çekme» işlemlerini aynı sayfada toplar: proje tokenının adresini girdiğinizde havuz tokenı ve rota otomatik okunur, iki tarafın miktarını yazıp likidite ekleyebilirsiniz; LP’nizi yine aynı sayfadan çekebilirsiniz. Havuz yoksa ekleme işlemi, yatırdığınız orana göre işlem çiftini oluşturur.

## Video rehberi

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); platform ücreti ve ağ ücreti için yerel coin hazır olmalı.
2. Daha önce çıkarılmış tokenın sözleşme adresi.
3. Havuz tokenı: öncelikle USDT, USDC, WBNB gibi standart, vergisiz tokenları seçin.
4. İki taraftaki token miktarları. V2 havuzunda fiyat oranla belirlenir; ilk eklemede iki tokenın oranı başlangıç fiyatı olur.
5. Platform ücreti (sayfada gösterilen tutar geçerlidir): BSC’de havuz oluşturma 0.01 BNB; havuzdan çekmede platform ücreti alınmaz, yalnızca ağ ücreti ödenir.

{% hint style="warning" %}
Transfer vergisi, geri çağırma, temettü veya tek adreslik token tutma sınırı olan tokenlar havuza ekleme, iade veya temettü işlemlerinin başarısız olmasına yol açabilir. Havuz tokenı olarak bu tür tokenları seçmeyin; platform tokenınızın kendisinde mekanizma varsa önce küçük tutarla test edin.
{% endhint %}

## Adımlar

### 1. Sayfayı açın ve cüzdanı bağlayın

Şu adresi açın: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Sağ üstten cüzdanı bağlayın ve ağın likidite ekleyeceğiniz zincir olduğunu doğrulayın. Sayfanın üstünde «Likidite ekle» ve «Likidite çek» olmak üzere iki sekme bulunur.

### 2. Token adresini girin, havuz tokenını / rotayı okuyun

«Token adresi» alanına ERC-20 tokenınızın adresini yapıştırın ve `Havuz tokenını / rotayı oku` düğmesine tıklayın.

* Platformda oluşturulmuş standart bir tokenın havuz tokenı kayıtlıysa havuz tokenı ve rota otomatik getirilir.
* Havuz tokenı kayıtlı değilse sayfa, havuz tokenını ve rotayı kendiniz seçmeniz gerektiğini bildirir.
* Var olan işlem çifti doğrudan gösterilir; yoksa likidite eklerken orana göre oluşturulur.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>V2 likidite ekleme: token adresi, rota, iki tarafın miktarı ve platform ücreti</p></figcaption></figure>

### 3. Havuz tokenını seçin, miktarları ve kaymayı girin

* **Havuz tokenı adresi**: Açılır listeden sık kullanılan tokenı seçin veya doğrudan ERC-20 sözleşme adresini yazın.
* **Token miktarı / havuz tokenı miktarı**: Yatırmak istediğiniz iki tarafın miktarı. Havuz varsa bir tarafı değiştirdiğinizde diğer taraf zincirdeki rezerv oranına göre otomatik hesaplanır.
* **Kayma (slippage) (%)**: Boş bırakır veya 0 yazarsanız minimum miktar uygulanmaz; genellikle 1 yeterlidir.

Sayfa güncel fiyatı ve tahmini kazanılacak LP miktarını gösterir.

### 4. Onay verin ve likidite ekleyin

Bir ERC-20 için ilk kez havuza eklerken önce onay vermeniz gerekir; yerel coin tarafında onay gerekmez, doğrudan havuza ekleme işlemiyle ödenir. Onay tamamlandıktan sonra `Likidite ekle` düğmesine tıklayın ve işlemi cüzdanda onaylayın. Ekleme başarılı olduğunda LP tokenları cüzdanınıza gelir.

### 5. Likiditeyi çekin (isteğe bağlı)

«Likidite çek» sekmesine geçin:

1. LP (işlem çifti) adresini girin ve `Havuzu oku` düğmesine tıklayın; sayfa iki taraftaki tokenları, LP bakiyenizi ve payınıza düşen miktarları gösterir.
2. Çekilecek LP miktarını girin; `Tümü` düğmesiyle hepsini çekebilirsiniz.
3. İlk kez havuzdan çekerken LP tokenı için onay vermeniz gerekir; ardından `Likidite çek` düğmesine tıklayıp cüzdanda onaylayın.

Yerel coin tarafı rota üzerinden BNB olarak size iade edilir.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>V2 likidite çekme: LP okunduktan sonra iki varlık oranlı olarak geri alınır</p></figcaption></figure>

## Sonuç ve önemli notlar

* Havuza ekleme sonrası LP tokenı alırsınız; bu token havuzdaki payınızı temsil eder. Havuzdan çekerken LP yakılır ve iki token güncel oranla geri alınır.
* Havuz yoksa ekleme işlemi işlem çiftini oluşturur; ilk yatırımın oranı başlangıç fiyatını belirler, göndermeden önce bir kez daha kontrol edin.
* BSC’de havuz oluşturma platform ücreti 0.01 BNB’dir; diğer zincirlerde sayfada gösterilen tutar geçerlidir, havuzdan çekmede platform ücreti alınmaz.
* Havuzdan çekilen miktar fiyata ve havuzun işlem ücretlerine göre değişir; değer kabaca aynı kalır, geçici kayıp görülebilir.
* Her adımda ağ ücreti ödenir; vergili veya temettülü tokenlarda havuz tokenının standart bir token olduğunu önce doğrulayın, böylece ekleme hatası ya da temettü sorunu yaşamazsınız.

## Sıkça sorulan sorular

### S: Havuza eklemek için ne kadar token hazırlamalıyım?

**C:** Havuz varsa iki taraf zincirdeki rezerv oranına göre eşleşir; yeni havuzda girdiğiniz oran geçerlidir. Sayfa beklenen miktarı gösterir, sayfanın hesapladığı değerleri girseniz yeter.

### S: Ekleme yaptıktan hemen sonra çekebilir miyim?

**C:** Evet, havuzdan çekmede platform ücreti yoktur, yalnızca ağ ücreti ödenir. O anda geçerli oranla iki tokenı geri alırsınız, miktarlar yatırdığınızdan farklı olabilir.

### S: Havuz tokenı olarak neden USDT, USDC, WBNB öneriliyor?

**C:** Bunlar standart, vergisiz tokenlardır; havuza ekleme ve sonraki takaslar en istikrarlı bunlarla çalışır. Transfer vergisi, geri çağırma veya tek adres sınırı olan tokenlar ekleme, iade ya da temettü işlemlerini başarısız kılabilir.

### S: Likidite ekleyince token otomatik olarak fiyatlanır mı?

**C:** Evet. V2 havuzu iki tokenın rezerv oranına göre fiyatlanır; ilk eklemedeki oran açılış fiyatıdır. Havuz ne kadar derinse işlem kayması o kadar küçük olur.

### S: Platform ücreti ile ağ ücreti aynı şey mi?

**C:** Değil. Platform ücreti GTokenTool’un aldığı likidite hizmet bedelidir, ağ ücreti ise işlemi zincire yazdırmanın maliyetidir; ikisini de hazırlamanız gerekir.

## GTokenTool ile bağlantı kurun

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**

