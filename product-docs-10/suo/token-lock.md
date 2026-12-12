---
description: "ERC-20 tokenınızı belirli bir tarihe kadar kilitleyin, süre dolunca kilidi açıp geri alın; süre uzatma ve ek kilitleme desteklenir."
---

# Token kilidi oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/lockrecords?chainId=56)** <!-- tool-cta -->

Token kilidi, belirli miktardaki tokenı kilit sözleşmesine koymak demektir; kilit açılma zamanı gelmeden hiç kimse bu tokenları çekemez. Ekip payı, topluluk kasası, yatırımcı tahsisi gibi kamuya açık taahhüt gerektiren durumlarda sık kullanılır.

Kilit kaydı zincire yazılır ve topluluk bunu blok gezgininde doğrulayabilir. Süre dolduğunda [Kilit kayıtlarım](https://www.gtokentool.com/lockrecords?chainId=56) sayfasına dönüp kilidi açarak tokenları geri alabilirsiniz.



## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda ağ ücreti için yerel coin hazır olmalı.
2. Kilitlenecek ERC-20 tokenı ve kilit miktarını karşılayacak bakiye.
3. Gelecekte bir kilit açılma zamanı.

{% hint style="warning" %}
Token transfer vergisi, temettü (LP temettüsü dahil) veya tek adreslik maksimum tutma sınırı içeriyorsa önce o ağdaki kilit sözleşmesi adresini beyaz listeye ya da hariç tutulanlar listesine ekleyin. Aksi halde kilit transferinden vergi kesilebilir, temettü anormal çalışabilir veya tek adres tutma sınırı aşıldığı için kilitleme başarısız olabilir.
{% endhint %}

Sayfa, o anki ağın kilit sözleşmesi adresini gösterir; adresler ağa göre değişir.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56) adresini açın, cüzdanı bağlayın ve ağı seçin.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Cüzdan bağlarken Injected seçeneğini seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Token kilidi parametrelerini girin</p></figcaption></figure>

### 2. Kilit bilgilerini girin

* **Token adresi**: Kilitlenecek ERC-20 tokenının sözleşme adresi. Girdikten sonra token adı, kısaltma, ondalık ve cüzdan bakiyesi okunur.
* **Kilit miktarı**: Kilitlenecek token miktarı, cüzdan bakiyesini aşamaz. Yanındaki `Maks` düğmesi bakiyenin tamamını tek tıkla doldurur.
* **Kilit açılma zamanı**: Gelecekte bir zaman olmalıdır; yalnızca süre dolduktan sonra kilit açılabilir.
* **Kilit adı**: Sözleşmeye yazılır, boş bırakılabilir; örneğin «Ekip kilidi», en fazla 200 karakter.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Token adresini, kilit miktarını, kilit açılma zamanını ve kilit adını girin</p></figcaption></figure>

### 3. Gönderin

İlk kilitlemede önce tokenı kilit sözleşmesine onaylamanız gerekir; onay yeterliyse bu adım atlanır ve doğrudan kilitlenir.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>«Kilitlemeyi onayla» düğmesine tıklayın, cüzdanda onay ve kilitleme işlemlerini tamamlayın</p></figcaption></figure>

`Kilitlemeyi onayla` düğmesine tıklayın ve onay ile kilitleme işlemlerini cüzdanda tamamlayın. Başarılı olduğunda bu kilit kaydını [Kilit kayıtlarım](https://www.gtokentool.com/lockrecords?chainId=56) sayfasında görebilirsiniz.

## Sonuç ve önemli notlar

* [Kilit kayıtlarım](https://www.gtokentool.com/lockrecords?chainId=56) sayfasında kilitli, kilidi açılabilir ve kilidi açılmış miktarları ve kilit açılma zamanını görüntüleyebilirsiniz.
* Süre dolduğunda `Kilidi aç` düğmesine tıklayarak tokenları geri alın.
* Süre dolmadan şunları yapabilirsiniz:
  * `Kilit süresini artır`: Kilit açılma zamanını daha ileri bir tarihe taşıyın;
  * `Kilit miktarını artır`: Token ekleyin. Sözleşme yalnızca kilit miktarını artırmayı destekler, azaltmayı desteklemez.

Daha ayrıntılı açıklamalar için [Kilit kayıtlarım: kilidi açma, süre uzatma ve ek kilitleme](lock-records.md) sayfasına bakın.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Oluşturduktan sonra «Kilit kayıtlarım» sayfasından görüntüleyebilirsiniz</p></figcaption></figure>

## Sıkça sorulan sorular

### S: Kilitledikten sonra erken açabilir miyim?

**C:** Hayır. Kilit açılma zamanı kilit sözleşmesine yazılır; süre dolmadan hiç kimse tokenları çekemez. Kilit sözleşmesinin topluluk nezdinde ikna edici olmasının nedeni de budur.

### S: Kilit süresi değiştirilebilir mi?

**C:** Uzatılabilir, öne çekilemez. «Kilit kayıtlarım» sayfasında «Kilit süresini artır» düğmesine tıklayıp daha ileri bir tarih seçmeniz yeterlidir.

### S: Birden fazla kez kilitleyebilir miyim?

**C:** Evet. Her kilitleme ayrı bir kayıt oluşturur; ayrıca mevcut bir kayıtta «Kilit miktarını artır» düğmesiyle miktar ekleyebilirsiniz.

### S: Kilit verileri herkese açık mı?

**C:** Evet. Kilit sözleşmesi adresi, kilit açılma zamanı ve miktar zincire yazılır; topluluk bunları blok gezgininde doğrulayabilir.

### S: Neden vergili veya temettülü tokenlarda önce beyaz listeye eklemem gerekiyor?

**C:** Çünkü kilit sözleşmesi tokenları sıradan bir adres gibi alır. Token transfer sırasında vergi kesiyor, temettü dağıtıyor veya tek adres tutma sınırı koyuyorsa kilitleme sırasında vergi kesilebilir, temettü anormal çalışabilir ya da işlem doğrudan başarısız olabilir. Kilit sözleşmesini beyaz listeye veya hariç tutulanlar listesine ekledikten sonra kilitleyin.

### S: Kilit açılma zamanını unuttum, ne yapmalıyım?

**C:** Kilitlemeyi yaptığınız cüzdanı bağlayın ve [Kilit kayıtlarım](https://www.gtokentool.com/lockrecords?chainId=56) sayfasını açın; her kayıt kilit açılma zamanını ve güncel durumunu gösterir.

## GTokenTool ile bağlantı kurun <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve sorumluluk reddi
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**
