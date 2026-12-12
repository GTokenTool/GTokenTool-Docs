# Tron'da tek tıkla token oluşturma rehberi

**[Aracı aç](https://tron.gtokentool.com/createToken)** <!-- tool-cta -->

GTokenTool'un Tron token oluşturma aracıyla TRON ağında standart TRC-20 ya da işlem vergili TRC-20 token çıkarabilirsiniz: ad, sembol, ondalık basamak, toplam arz ve yönetici adresini doldurup cüzdanla imzalayarak dağıtırsınız, kod yazmanız gerekmez.

Platformun dağıtım ücreti sabittir: **500 TRX**. Token çıkarmak için gereken enerji, siz «Oluşturmaya başla»ya bastığınızda piyasa fiyatından otomatik olarak kiralanır, önceden stake etmeniz gerekmez: standart token için yaklaşık **720.000**, işlem vergili token için yaklaşık **950.000** enerji gerekir. Sayfa, canlı fiyata göre tahmini toplam tutarı gösterir.

## Video rehberi

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Önkoşullar

1. TronLink ya da TRON nesnesini sayfaya enjekte eden herhangi bir tarayıcı cüzdanı.
2. Cüzdanda yeterli TRX: 500 TRX platform ücreti + enerji kirası + az miktarda bant genişliği. Kesin tutar için sayfadaki teklifi esas alın.
3. Token adı, sembol, ondalık basamak ve toplam arzı önceden belirleyin; ondalık basamak 0–18 arasında bir tam sayıdır, varsayılanı 6'dır.
4. Ağ olarak «Ana ağ»ı seçin. Önce akışı tanımak isterseniz test ağına geçebilirsiniz, ancak test ağında çıkarılan tokenın değeri yoktur ve ana ağ ile aynı defterde yer almaz.

## Adımlar

### 1. Token oluşturma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Önce sağ üstteki ağın «Ana ağ» olduğunu doğrulayın, ardından «Cüzdanı bağla»ya tıklayıp açılan cüzdan penceresinde TronLink'i seçin ve yetki verin. Sayfanın üst kısmındaki «Enerji planı», mevcut adresin enerji ve bant genişliğini gösterir; enerjiniz yoksa önceden stake etmeniz gerekmez, «Oluşturmaya başla»ya bastığınızda eksik kısım piyasa fiyatından otomatik kiralanır.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Cüzdanı bağlama"><figcaption><p>Sağ üstten ağı doğrulayıp cüzdanı bağlayın</p></figcaption></figure>

### 2. Token türünü seçin

Sayfa iki farklı TRC-20 sözleşmesi sunar:

* **Standart token**: bildiğimiz TRC-20'dir, transferlerde vergi kesilmez, dağıtım için yaklaşık 720.000 enerji gerekir.
* **İşlem vergili token**: her transferde pazarlama vergisi ve yakma vergisi kesilir; iki oran da dağıtım sırasında girilir (her biri 0–100) ve dağıtımdan sonra değiştirilemez. Yakılan kısım `0xdead` adresine gönderilir. Dağıtım için yaklaşık 950.000 enerji gerekir.

Yalnızca sıradan bir token istiyorsanız standart token yeterlidir.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Token türünü seçme"><figcaption><p>Standart token ya da işlem vergili token seçin</p></figcaption></figure>

### 3. Token bilgilerini girin

* **Token adı**: tokenın tam adı, örneğin `GToken`.
* **Token sembolü**: cüzdanda ve fiyat takip sitelerinde görünen kısaltma, örneğin `GT`.
* **Ondalık basamak**: 0 ile 18 arasında tam sayı, varsayılanı 6.
* **Toplam arz**: dağıtım sırasında tek seferde ve tamamı yönetici adresine basılır; sözleşmede ek basım (mint) fonksiyonu yoktur, dağıtımdan sonra toplam arz değişmez.
* **Yönetici adresi**: tokenı elinde tutacak cüzdanın adresi, genellikle bağlı olan cüzdandır. Bu adres sözleşmenin owner'ı olarak kaydedilir ve yalnızca iki yetki kalır: devir (transferOwnership) ve feragat (renounceOwnership). Duraklatma, kara liste ya da vergi oranı değiştirme girişi yoktur.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Token bilgilerini girme"><figcaption><p>Token bilgilerini doldurun</p></figcaption></figure>

### 4. Ücretleri kontrol edip oluşturun

Formun altında bu dağıtımın ücreti canlı olarak görünür:

* **Dağıtım ücreti**: sabit 500 TRX, platform sözleşmesi tarafından alınır.
* **Enerji kirası**: token çıkarmak için gereken enerji, piyasanın anlık fiyatından otomatik kiralanır. Standart token için yaklaşık 63 TRX'ten başlar, işlem vergili tokenda daha yüksektir; sayfadaki teklif geçerlidir.
* **Bant genişliği**: bant genişliği yakımını karşılamak için ayrıca az miktarda TRX ayırın.

«Tahmini gereken» toplamın cüzdan bakiyenizin içinde olduğunu doğrulayın, «Oluşturmaya başla»ya tıklayın ve TronLink penceresinde işlemi kontrol edip onaylayın. Zincirde onaylandıktan sonra sayfa, yeni tokenın sözleşme adresini ve bu dağıtımda kullanılan sözleşme kaynak kodunu verir.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Ücretleri kontrol edip oluşturma"><figcaption><p>Ücretleri kontrol ettikten sonra «Oluşturmaya başla»ya tıklayın</p></figcaption></figure>

### 5. Açık kaynak gerekirse (isteğe bağlı)

Sayfa, dağıtımda kullanılan Solidity kaynak kodunu verir (Solidity v0.8.6, optimize edici açık, 200 tur, MIT lisansı). Bu kodu TronScan'de doğrulamaya gönderdiğinizde sözleşme açık kaynak olarak işaretlenir; ayrıntılı adımlar «Tokenı açık kaynağa açma» rehberinde.

{% hint style="info" %}
Enerji kirası piyasa koşullarına göre değişir; göndermeden önce sayfada görünen «Tahmini gereken» toplam tutarı esas alın.
{% endhint %}

## Sonuç ve önemli notlar

* Sayfa sözleşme adresini veriyor ve bu adres [TronScan](https://tronscan.org) üzerinde görünüyorsa dağıtım başarılıdır.
* Toplam arz dağıtım sırasında tek seferde basılır, dağıtımdan sonra ek basım yapılamaz.
* İşlem vergili tokenda pazarlama ve yakma vergisi dağıtım sırasında sabitlenir, sonradan değiştirilemez; yakılan kısım `0xdead` adresine gider.
* owner'ın yalnızca devir ve feragat yetkisi vardır; duraklatma, kara liste ya da vergi oranı değiştirme girişi yoktur.
* Test ağı ile ana ağ birbirinden bağımsız iki ayrı zincirdir; test ağında çıkarılan token ana ağda görünmez.

## Sıkça sorulan sorular

### S: Token çıkarmak için önceden enerji stake etmem gerekir mi?

**C:** Hayır. «Oluşturmaya başla»ya bastığınızda eksik enerji piyasa fiyatından otomatik kiralanır; cüzdanda platform ücreti, kira ve bant genişliğini karşılayacak kadar TRX bulunması yeterlidir.

### S: Token çıkarmak için toplam ne kadar TRX hazırlamalıyım?

**C:** Sabit 500 TRX platform ücreti, üstüne enerji kirası ve az miktarda bant genişliği. Sayfa «Tahmini gereken» toplam tutarı gösterir; sabit bir TRX eşiği yoktur.

### S: Dağıtımdan sonra ek basım yapabilir miyim?

**C:** Hayır. Hem standart hem işlem vergili tokenda arzın tamamı yalnızca constructor içinde basılır; sözleşmede mint fonksiyonu yoktur.

### S: Standart token ile işlem vergili token arasında nasıl seçim yapmalıyım?

**C:** Transfer vergisi istemiyorsanız standart tokenı seçin. Her transferde pazarlama ve yakma vergisi kesilmesini istiyorsanız işlem vergili tokenı seçin; iki oran dağıtım sırasında girilir ve sonradan değiştirilemez.

### S: Sözleşmeyi TronScan'de nasıl açık kaynağa açarım?

**C:** Sayfanın verdiği Solidity kaynak kodunu (v0.8.6, optimize edici 200 tur, MIT lisansı) TronScan'de doğrulamaya gönderin; doğrulama geçince sözleşme açık kaynak olarak görünür.

## GTokenTool'a bağlanın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerine göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kodu**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine göre değiştirme, düzenleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlıklara yatırım yapmak ve işlem açmak ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
