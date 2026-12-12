---
description: "DEX likidite belgesini (LP tokenı) kilitleyin, likidite taahhüdünüzü kamuya açın, süre dolunca kilidi açıp geri alın."
---

# Likidite kilitleme (LP Lock)

**[Aracı aç](https://www.gtokentool.com/tr/lplock?chainId=56)** <!-- tool-cta -->

Likidite kilitleme, DEX’in LP tokenını (likidite belgesi) kilitler. LP tokenı kilitlendiğinde kilit açılmadan hiç kimse havuzdan likidite çekemez; proje ekibi bu yolla topluluğa likidite taahhüdü verebilir.

Kilitlenen şey havuzdaki iki varlık değil, LP tokenının kendisidir; kilit süresince kullanıcılar normal şekilde alım satım yapabilir, yalnızca likidite çekilemez.



## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda ağ ücreti için yerel coin hazır olmalı.
2. Daha önce oluşturulmuş likidite havuzu ve bu havuza ait LP tokenı.
3. Gelecekte bir kilit açılma zamanı.

{% hint style="warning" %}
Token transfer vergisi, temettü (LP temettüsü dahil) veya tek adreslik maksimum tutma sınırı içeriyorsa önce o ağdaki kilit sözleşmesi adresini beyaz listeye ya da hariç tutulanlar listesine ekleyin. Aksi halde kilit transferinden vergi kesilebilir, temettü anormal çalışabilir veya tek adres tutma sınırı aşıldığı için kilitleme başarısız olabilir.
{% endhint %}

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56) adresini açın, cüzdanı bağlayın ve ağı seçin.

Token konsolundaki likidite girişinden geldiyseniz sayfa o anki havuzun LP token adresini otomatik doldurur ve doğrudan 3. adıma geçebilirsiniz.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Cüzdan bağlarken Injected seçeneğini seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>İşlem çiftini seçin ve LP token adresini çözümleyin</p></figcaption></figure>

### 2. LP token adresini çözümleyin

* **DEX rotası**: Likiditeyi oluştururken kullandığınız DEX’i seçin, örneğin PancakeSwap V2.
* **Token adresi / işlem çifti token adresleri**: İşlem çiftindeki iki tokenı girin. Sık kullanılan havuz tokenını seçebilir veya herhangi bir token adresini yapıştırabilirsiniz.
* `LP adresini çözümle` düğmesine tıklayın; sayfa seçilen DEX’in factory’sinden LP token adresini türetir ve adı ile ondalığı gösterir.

Manuel moda geçip doğrudan LP token sözleşme adresini de girebilirsiniz.

### 3. Kilit parametrelerini girin

* **Kilit miktarı (LP tokenı)**: Kilitlenecek LP token miktarı, cüzdan bakiyesini aşamaz.
* **Kilit açılma zamanı**: Gelecekte bir zaman olmalıdır.
* **Kilit adı**: Sözleşmeye yazılır, boş bırakılabilir; örneğin «2 yıl likidite kilidi».

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>İşlem çiftini seçin, LP adresini çözümleyin ve kilit parametrelerini girin</p></figcaption></figure>

### 4. Gönderin

İlk kilitlemede önce LP tokenını kilit sözleşmesine onaylamanız gerekir; onay yeterliyse bu adım atlanır.

`Likidite kilitlemeyi onayla` düğmesine tıklayın ve onay ile kilitleme işlemlerini cüzdanda tamamlayın. Başarılı olduğunda bu LP kilidini [Kilit kayıtlarım](https://www.gtokentool.com/lockrecords?chainId=56) sayfasında görebilirsiniz.

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Kontrol ettikten sonra «Gönder» düğmesine tıklayın, cüzdanda onay verip kilitleyin</p></figcaption></figure>

## Sonuç ve önemli notlar

* [Kilit kayıtlarım](https://www.gtokentool.com/lockrecords?chainId=56) sayfasında token kilitleri ve LP kilitleri birlikte listelenir; kilit miktarını, kilidi açılmış miktarı, kilit açılma zamanını ve durumu görüntüleyebilirsiniz.
* Süre dolduğunda `Kilidi aç` düğmesine tıklayarak LP tokenlarını geri alın.
* Süre dolmadan `Kilit süresini artır` veya `Kilit miktarını artır` işlemlerini yapabilirsiniz; sözleşme kilit miktarını azaltmayı desteklemez.
* Kilitleme alım satımı etkilemez, kullanıcılar normal şekilde işlem yapmaya devam eder; yalnızca havuzun likiditesi kilit açılana kadar çekilemez.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Oluşturduktan sonra «Kilit kayıtlarım» sayfasından görüntüleyebilirsiniz</p></figcaption></figure>

## Sıkça sorulan sorular

### S: Kilitlenen token mı BNB mi?

**C:** Kilitlenen şey LP tokenıdır. LP tokenı havuzdaki payınızı temsil eder; onu kilitlemek, karşılık gelen orandaki likiditeyi kilitlemek anlamına gelir.

### S: Likidite kilitlemek kullanıcı işlemlerini etkiler mi?

**C:** Etkilemez. Kullanıcılar normal şekilde alım satım yapabilir; yalnızca proje ekibi kilit açılana kadar kilitli likiditeyi çekemez.

### S: Erken kilidi açabilir miyim?

**C:** Hayır. Kilit açılma zamanı sözleşmeye yazılır; süre dolmadan çekilemez.

### S: Kilit süresi değiştirilebilir mi?

**C:** Uzatılabilir, öne çekilemez. «Kilit kayıtlarım» sayfasında «Kilit süresini artır» düğmesine tıklamanız yeterlidir.

### S: LP adresi neden çözümlenemiyor?

**C:** Önce DEX’in doğru seçildiğini, iki token adresinin doğru olduğunu ve bu çiftin gerçekten o DEX’te likidite oluşturduğunu doğrulayın. Çözümleme başarısız olursa LP token adresini elle girebilirsiniz.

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
