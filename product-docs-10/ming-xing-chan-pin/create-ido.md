---
description: "Bir IDO turu oluşturun: süre, kota, kur ve en fazla 8 seviyeli referans ödülü ayarlayın, proje sitesi şablonunu seçin."
---

# IDO oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/idov2?chainId=56)** <!-- tool-cta -->

IDO, proje ekibinin tokenını zincirde halka açık biçimde sattığı yöntemdir: kullanıcılar belirlenen para birimiyle sabit kur üzerinden proje tokenı alır, toplanan fon anında sizin girdiğiniz alıcı adrese geçer ve kullanıcılar katıldıktan sonra tokenlarını IDO sayfasından talep eder.

IDO oluştururken süre, kota, kur ve referans ödülleri gibi temel ayarları tamamlarsınız; proje adı, logo, banner, sosyal medya bağlantıları ve proje tokenı oluşturduktan sonra konsoldan eklenir. Platform, toplanan tutar üzerinden %2 işlem ücreti alır.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda dağıtım ücreti ve gas için yerel coin bulunsun.
2. Kullanıcıların hangi coinle katılacağına karar verin (BNB veya bir ERC-20).
3. Referans ödülünü açıp proje tokenıyla dağıtmayı seçecekseniz proje tokenını hazırlayın ve konsola önceden yatırın.
4. Proje bilgileri: ad, logo, banner, web sitesi ve sosyal medya bağlantıları. Oluşturduktan sonra konsoldan ekleyebilirsiniz.
5. İsteğe bağlı: kendi alan adınız. Projeyi kendi web sitesi biçiminde göstermek isterseniz hazırlayın; IDO oluşturmayı etkilemez.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56) sayfasını açın, cüzdanı bağlayın ve ağı seçin. Dağıtım ücreti ve platform işlem ücreti geçerli ağa göre gösterilir.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>IDO parametrelerini girin</p></figcaption></figure>

### 2. Başlangıç ve bitiş zamanını ayarlayın

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Katılım başlangıç ve bitiş zamanını ayarlayın</p></figcaption></figure>

* **Başlangıç zamanı**: bu saatten sonra kullanıcılar katılabilir.
* **Bitiş zamanı**: başlangıçtan sonra olmalıdır.

Oluşturduktan sonra bu iki zaman konsoldan yeniden değiştirilebilir.

### 3. Kullanıcıların neyle ödeyeceğini ve hangi kurdan alacağını seçin

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Ödeme para birimini ve kuru seçin</p></figcaption></figure>

* **Kullanıcının ödeyeceği coin (toplama coini)**: kullanıcının neyle alacağını belirler; BNB seçebilir veya herhangi bir ERC-20 adresi girebilirsiniz. Burada seçilen, kullanıcının sonunda alacağı proje tokenı değildir.
* **En az alım / en çok alım**: tek adresin alt ve üst yatırım sınırı. Boş bırakılırsa sınırsızdır.
* **Kur**: «1 katılım coininin kaç proje tokenına denk geldiği» yazılır; örneğin `10000` girerseniz 1 BNB = 10000 proje tokenı olur. Kur oluşturduktan sonra değiştirilemez.
* **Alıcı adres**: kullanıcıların yatırdığı coin anında buraya gelir.

### 4. Referans ödülünü ayarlayın (isteğe bağlı)

«Referans ödülü» bölümünü açtığınızda en fazla **8 seviyeli** bir kademe yapısı kurabilirsiniz; her seviye, kullanıcının katılım tutarının yüzdesi olarak o seviyedeki davet edene verilir ve her seviye en fazla %100 olabilir.

Dağıtım para birimi iki seçenekten biri:

* **Ödeme coiniyle hemen dağıt**: davet ödülü, kullanıcı katılırken doğrudan katılım coiniyle davet edene gönderilir ve anında hesaba geçer.
* **Proje tokenıyla dağıt**: ödül proje tokenına çevrilir ve kullanıcının kendi payıyla birlikte talep edilir. Bu seçenek için önce konsolda proje tokenını bağlayıp önceden yatırmanız gerekir.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Referans ödülü kademelerini ayarlayın</p></figcaption></figure>

### 5. Vanity adres (isteğe bağlı)

«Vanity adres» alanına onaltılık bir sonek girip `Taramayı başlat`a tıklayın; sayfa arka planda bu karakterlerle biten sözleşme adresini arar. Tarama yapmadan da doğrudan oluşturabilirsiniz, bu durumda zaman damgasına göre üretilen adres kullanılır.

### 6. Proje sitesi şablonunu seçin

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Proje sitesi şablonunu seçin</p></figcaption></figure>

Oluştururken bu IDO turu için bir proje sitesi şablonu seçebilirsiniz; konsol da oluşturmadan sonra varsayılan olarak aynı şablonu kullanır:

* **#1 Klasik tek sütun**: tamamen siyah, minimalist.
* **#2 Derin uzay konsolu**: siyah-altın; poster solda, işlem konsolu sağda.
* **#3 Aurora**: derin uzay gradyanı ve cam (glassmorphism) efekti.
* **#4 Sessiz düzen**: krem kâğıt dokusu, zen havası; tam genişlik poster ve sağda katılım kartı.
* **#5 Ufuk**: krem kâğıt hissi; kaydırdıkça açılan görsel ve sağda katılım paneli.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Proje sitesi şablonunu seçin</p></figcaption></figure>

### 7. Ücretleri kontrol edip oluşturun

Sayfanın altında dağıtım hizmet ücreti ve «toplanan tutar üzerinden %2 platform işlem ücreti» gösterilir. Parametreleri onayladıktan sonra `IDO oluşturmayı onayla`ya tıklayın ve cüzdanda dağıtım ücreti ile gas’ı ödeyin.

Oluşturma başarılı olduğunda sayfa bu IDO turuna geçici bir alan adı atar; proje sitesini doğrudan açıp görebilirsiniz.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Ücretleri kontrol edip IDO’yu oluşturun</p></figcaption></figure>

## Sonuç ve önemli notlar

[IDO’larım](https://www.gtokentool.com/idov2/list?chainId=56) sayfasına girip bu IDO turunu seçerek konsolu açın; şu işlemlere devam edebilirsiniz:

* **Proje bilgilerini ekleyin**: proje adı, kısa açıklama, logo, banner, web sitesi, Telegram, Twitter vb. Proje sitesinde görünür.
* **Süreyi ve kotayı değiştirin**: başlangıç/bitiş zamanı, adres başına en az/en çok alım ve alıcı adres yeniden düzenlenebilir.
* **Proje tokenını bağlayın ve önceden yatırın**: kullanıcıların sonunda alacağı token adresini ayarlayın ve tokenları ödül havuzuna yatırın; kullanıcıların hemen talep edip edemeyeceğini de belirleyebilirsiniz.
* **Çeşitli anahtarları açın**: tekrarlı alıma izin verilip verilmeyeceği, boş katılım modu (IDO’ya katılmadan da referans ödülü alma), toplam toplanan tutarın gösterimi, sanal özel satış tutarı vb.
* **Referans ödüllerini değiştirin**: kademeler güncellenebilir.
* **Kendi alan adınızı bağlayın**: alan adını sağlayıcıdan satın alın ve konsoldaki yönergelere göre DNS kayıtlarını yapın; bağladıktan sonra proje sitesi sizin alan adınızdan açılır. DNS yönlendirmesi yapmayı bilmiyorsanız yöneticiden yardım isteyin.

## Sıkça sorulan sorular (SSS)

### S: Kullanıcıların yatırdığı para önce platforma mı geliyor?

**C:** Hayır. Ödeme sırasında fon anında sizin girdiğiniz alıcı adrese geçer; platform ödeme anında toplanan tutar üzerinden %2 işlem ücreti alır.

### S: Kur oluşturduktan sonra değiştirilebilir mi?

**C:** Hayır. Kur oluşturma anında sabitlenir; değiştirmek için yeni bir IDO turu oluşturmanız gerekir. Süre, kota ve alıcı adres konsoldan düzenlenebilir.

### S: Kullanıcılar proje tokenlarını ne zaman alabilir?

**C:** Önce konsolda proje tokenı bağlanmalı ve ödül havuzuna yatırılmalıdır; dağıtım «hemen talep edilebilir mi» ayarına göre yapılır. Token bağlı değilse veya havuz bakiyesi yetmiyorsa kullanıcılar talep edemez.

### S: Referans ödülü en fazla kaç seviye? Neyle dağıtılır?

**C:** En fazla 8 seviye. Ödeme coiniyle hemen dağıtılabilir veya proje tokenına çevrilip kullanıcı talep ederken birlikte verilebilir.

### S: IDO alan adı değiştirilebilir mi?

**C:** Evet. Oluşturduktan sonra önce geçici bir alan adı verilir; kendi alan adınızı bağladığınızda proje sitesi o adresten açılır. Alan adı sağlayıcıdan satın alınmalı ve DNS kayıtları yapılmalıdır.

### S: IDO oluşturma genelde neden başarısız olur?

**C:** Yaygın nedenler: bitiş zamanının başlangıçtan önce olması, katılım coini adresinin okunamaması, kur veya kota biçiminin hatalı olması, alıcı adresinin yanlış olması ya da cüzdanda ücretleri karşılayacak yerel coin olmaması. Sayfa göndermeden önce somut nedeni listeler.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
