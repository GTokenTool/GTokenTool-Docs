---
description: "Mevcut bir tokenın sözleşme adresini girin, bilgileri otomatik okunsun; değiştirip tek tıkla yeni ve bağımsız bir token oluşturun."
---

# Solana token klonlama rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/cloneToken)** <!-- tool-cta -->

GTokenTool’un token klonlama aracı mevcut bir Solana tokenının parametrelerini (ad, sembol, ondalık basamak, toplam arz, açıklama, logo vb.) okur ve oluşturma formuna otomatik doldurur. Bu bilgiler üzerinde değişiklik yapıp tek tıkla yeni bir token oluşturabilirsiniz; kod yazmanız gerekmez ve alanları tek tek elle doldururken oluşabilecek hatalardan kurtulursunuz.

Klonlanan token tamamen yeni ve bağımsız bir tokendır; sözleşme adresi orijinalden farklıdır ve ikisi zincir üstünde birbiriyle ilişkili değildir. Aynı türde tokenı hızlıca yayınlamak, prototip veya test yapmak isteyen proje ekipleri ve geliştiriciler için uygundur.

## Video rehberi

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Önkoşullar

1. Bir bilgisayar veya telefon.
2. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Platformun hizmet ücreti 0.05 SOL’dur. Hesap kirası, ağ ücreti gibi ek kalemlerle birlikte cüzdanınızda 0.05 SOL’dan fazlası bulunmalıdır; yaklaşık 0.15 SOL gerekebilir. Kesin tutar, formu göndermeden önce sayfada görünen değerdir.
4. Klonlanacak tokenın sözleşme adresi (geçerli bir Solana token adresi).
5. Bağlantınızın stabil olması. İşlem başarısız olursa daha stabil bir ağa geçmeniz veya VPN’i genel modda açmanız önerilir.

## Adımlar

### 1. Cüzdanı bağlayın

Token klonlama sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

Sayfanın sağ üstünden dili değiştirebilirsiniz. **Main** ağ düğümünü seçin, ardından cüzdanı bağla’ya tıklayıp cüzdanda onaylayın. Aşağıdaki ekran görüntüsü test ağıyla alınmıştır; gerçek işlemde Main’i seçin.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Cüzdanı bağlama ve ağ seçimi</p></figcaption></figure>

### 2. Klonlanacak tokenın sözleşme adresini girin

Giriş kutusuna klonlanacak tokenın sözleşme adresini yapıştırın.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Token adresi girme</p></figcaption></figure>

Sözleşme adresini henüz bilmiyorsanız üçüncü taraf piyasa platformlarında veya zincir üzerinde bulabilirsiniz. Aşağıda birkaç yaygın platformda sözleşme adresinin yerini gösteriyoruz:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>AVE sayfası</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Dexscreener sayfası</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>GMGN sayfası</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>PUMP sayfası</p></figcaption></figure>

### 3. Okunan token bilgilerini kontrol edin

Adresi girdikten sonra araç orijinal tokenın bilgilerini okur ve forma otomatik doldurur: token adı, token sembolü, ondalık basamak, toplam arz, açıklama ve logo. Önce okunan sonucu kontrol edip klonlamak istediğiniz token olduğunu doğrulayın.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Token bilgilerini görüntüleme</p></figcaption></figure>

### 4. Klon bilgilerini ve yetki ayarlarını düzenleyin

Bilgileri gerektiği gibi değiştirin; örneğin token adını değiştirin veya yeni bir logo yükleyin (önerilen boyut 1000×1000 piksel; png, jpg, gif desteklenir; görsel yüklenemiyorsa ağınızı değiştirin). Değiştirmek istemediğiniz alanları olduğu gibi bırakabilirsiniz.

Ardından yetki ayarlarında güncelleme, dondurma, mint gibi yetkilerden vazgeçip vazgeçmeyeceğinize karar verin. Yetkilerin anlamı normal token oluşturmadakiyle aynıdır; [Solana’da tek tıkla token oluşturma rehberi](token-creation.md) sayfasındaki “Gelişmiş ayarlar” bölümüne bakabilirsiniz.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Token bilgilerini düzenleme</p></figcaption></figure>

### 5. Gönderin, klonlamayı tamamlayın

Bilgilerin doğru olduğunu kontrol ettikten sonra gönderin. Cüzdanda işlem onayı açıldığında “`Confirm`”e tıklayın. İşlem tamamlandığında sayfada açılan pencerede yeni tokenın adresi gösterilir.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Token sözleşme adresinin gösterimi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Pencerede yeni token adresinin görünmesi ve tokenın “Tokenları yönet” sayfasında bulunması, klonlamanın tamamlandığı anlamına gelir.
* Yeni tokenın sözleşme adresi orijinalden farklıdır; tamamen bağımsız bir tokendır.
* Yetkilerden vazgeçtikten sonra geri dönüş yoktur; göndermeden önce yetki ayarlarını kontrol edin.

## Sıkça sorulan sorular (SSS)

### Q: Klonlanan tokenın sözleşme adresi (CA) orijinalle aynı olur mu?

**A:** Hayır. Solana’da her tokenın sözleşme adresi (Mint Address) belirli bir anahtar çiftinden üretilir ve benzersizdir. Meta veriler tamamen aynı olsa bile klonlanan yeni tokenın yepyeni bir sözleşme adresi olur; orijinalden bağımsız bir projedir ve zincir üstünde orijinalle hiçbir varlık bağı yoktur.

### Q: Token klonlamak ne kadar ücret gerektirir?

**A:** Ücretlendirme normal token oluşturmayla aynıdır: platformun hizmet ücreti 0.05 SOL’dur. Ayrıca az miktarda Solana ağ ücreti ve hesap kirası ödenir; bu yüzden cüzdanınızda 0.05 SOL’dan fazlası bulunmalıdır. Kesin tutar, formu göndermeden önce sayfada görünen değerdir.

### Q: Token-2022 tokenları da klonlanabilir mi?

**A:** Evet. Klonlama aracı esas olarak SPL tokenların meta verilerini kopyalar; Token-2022 tokenları da desteklenir.

## GTokenTool’a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerini görüntüleyin](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden, dilediği zaman ve tamamen kendi takdirine bağlı olarak değiştirme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanmalar gösterir; sanal varlıklarda işlem yapmak yüksek risk taşır. **Lütfen dikkatli yatırım yapın.**
