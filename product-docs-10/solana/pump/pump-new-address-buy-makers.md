---
description: "Fon cüzdanıyla toplu yeni adresler oluşturup sırayla token satın alın; “alımdan sonra ana cüzdana geri gönder” varsayılan olarak açıktır."
---

# Pump yeni adresten alım (↑Makers) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/pumpMakerBuyers)** <!-- tool-cta -->

“Yeni adresten alım”, toplu hâlde yeni Solana adresleri oluşturur; aynı fon cüzdanı her adrese bakiye aktarıp token satın alır. Alımlar cüzdan cüzdan sırayla yürütülür. “Alımdan sonra ana cüzdana geri gönder” varsayılan olarak açıksa alınan tokenlar otomatik olarak ana cüzdana döner; bu yalnızca işlem hareketliliğini ve bağımsız adreslerin alım sayısını artırır, token tutan adres sayısını artırmaz. Sayfanın altında ücret **0.001 SOL** olarak görünür; aynı sayfadaki kılavuz ayrıca hizmet ücretini **yeni cüzdan başına 0.001 SOL** olarak yazıyor.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Fon cüzdanının özel anahtarı (yalnızca resmi sayfadaki “02 Cüzdan” bölümüne girilir; başkalarına göndermeyin, sohbete yapıştırmayın).
3. Alınacak tokenın sözleşme adresi.
4. Fon cüzdanında yeterli pay kalmalı: her yeni adres için fonlama tamponu, alım tutarı, bahşiş, hizmet ücreti ve ağ ücreti; toplama açıksa ayrıca ATA kirası.
5. **Ücretler**: formun altında “ücret 0.001 SOL”; kılavuzda “hizmet ücreti yeni cüzdan başına 0.001 SOL”. Bahşiş kademeleri **varsayılan 0.0001** / **hızlı 0.0003** / **çok hızlı 0.0008** SOL, özel de girilebilir.

## Adımlar

### 1. Yeni adresten alım sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Sayfa başlığı “Yeni adresten alım”. Üst çubukta **Solana Mainnet**’i doğrulayın; bağlantı yokken **Connect** görünür. “Alımdan sonra ana cüzdana geri gönder” varsayılan olarak açıktır.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Yeni adresten alım, bağlantı yokken tam sayfa (toplama açık)"><figcaption><p>Bağlantı yokken tam sayfa: alınacak token, fon cüzdanı, alım parametreleri ve yürütme parametreleri; “alımdan sonra ana cüzdana geri gönder” varsayılan olarak açık</p></figcaption></figure>

### 2. Alınacak tokenı ve DEX’i seçin

“01 Alınacak token” bölümünde “lütfen token adresini seçin veya girin” yer tutucusuna göre tokenı girin. DEX seçimi varsayılan olarak **Pump**’tır (bu rehberde bu açılır liste değiştirilmemiştir).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Alınacak token ve DEX boş formu"><figcaption><p>Alınacak token bölümünde adresi seçin veya girin; DEX seçimi Pump olarak görünür</p></figcaption></figure>

### 3. Fon cüzdanının özel anahtarını girin

“02 Cüzdan” bölümünde “Özel anahtar” alanına “lütfen özel anahtarı girin” ipucuna göre fon cüzdanının özel anahtarını yazın. “Bakiyeyi yenile”ye tıklayarak cüzdan adresini, SOL bakiyesini ve TOKEN bakiyesini kontrol edebilirsiniz (boş durumda -- gösterilir).

{% hint style="warning" %}
Özel anahtarı yalnızca resmi sayfaya girin, başkalarına göndermeyin veya sohbete yapıştırmayın. Girdikten sonra önce bakiyeyi yenilemeniz, sonra devam etmeniz önerilir.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Fon cüzdanı özel anahtarı boş giriş"><figcaption><p>“Özel anahtar” alanına fon cüzdanını girin; doldurulmadığında adres ve bakiye -- olarak görünür</p></figcaption></figure>

### 4. Alım parametrelerini ve bahşişi ayarlayın

“03 Alım parametreleri”nde şunları ayarlayın:

* Alım adresi sayısı: hazır seçenekler **4 / 40 / 100 / 500 / 1000** veya özel cüzdan sayısı.
* “Alım tutarı · Rastgele”: kapalıyken tek tip “Alım tutarı” girilir (sitedeki varsayılan örnek 0.00001 SOL).
* “Alımdan sonra ana cüzdana geri gönder”: bu rehberde **açık** bırakılır. Açıkken açıklama şöyle: alınan tokenlar otomatik olarak ana cüzdana döner, yalnızca işlem hareketliliği ile bağımsız adreslerin alım sayısı artar, token tutan adres sayısı artmaz. Tokenların yeni adreslerde kalmasını ve token tutan adres sayısının artmasını istiyorsanız Pump yeni adresten alım (↑Holders) rehberine bakın (aynı araç, anahtar kapalı).
* Bahşiş: **varsayılan 0.0001** / **hızlı 0.0003** / **çok hızlı 0.0008** seçin veya özel girin.

### 5. Ücretleri kontrol edip başlatın

“04 Yürütme parametreleri”nde tıklanmamış düğme “Başlat”tır. Düğmenin altındaki açıklama (alıntı): ilk tıklamada yeni cüzdanlar oluşturulur ve tablo indirilir, ikinci tıklamada onayladıktan sonra işlem başlar. Ücret satırı **0.001 SOL** gösterir. Bu sayfada ayrı bir “cüzdan oluştur” düğmesi yoktur; eşdeğer işlem tıklanmamış “Başlat”tır.

Aynı sayfadaki kılavuz ayrıca şunu yazıyor: hizmet ücreti yeni cüzdan başına 0.001 SOL; bakiye ön kontrolü “adet × (0.009 veya 0.006 fonlama tamponu + alım tutarı + bahşiş + hizmet ücreti + 0.000005)”, toplama açıksa ayrıca ATA kirası.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Alım parametreleri, başlat düğmesi ve ücret"><figcaption><p>Alım adresi sayısını, tutarı, toplama anahtarını ve bahşişi ayarlayın; “Başlat” yanındaki açıklamayı ve 0.001 SOL ücretini kontrol edin</p></figcaption></figure>

## Sonuç ve önemli notlar

* Alımlar yeni cüzdanlar **sırayla** yürütülür, aynı blokta bundle değildir.
* Toplama varsayılan olarak açıkken tokenlar fon cüzdanına döner; token tutan adres sayısı bu araç yüzünden artmaz.
* “Başlat” ilk kez yeni cüzdanları oluşturur ve tabloyu indirir; işlem ancak ikinci onaydan sonra başlar. İndirilen içeriği güvenle saklayın; bu rehber oluşturulmuş anahtarları veya gönderilmiş sonuçları göstermez.
* Sayfa içi SSS “özel anahtar dosyası dışa aktarılmaz” diyor, düğme yanındaki açıklama ise ilk tıklamada tablonun indirileceğini yazıyor. Yerel olarak indirilen dosyaları kendiniz saklayın.

## Sıkça sorulan sorular (SSS)

### Q: “Alımdan sonra ana cüzdana geri gönder” açık ve kapalıyken ne fark eder?

**A:** Açık (bu sayfanın varsayılanı): tokenlar otomatik olarak ana cüzdana döner, esas olarak hareketliliği ve bağımsız adreslerin alım sayısını artırır. Kapalı: tokenlar yeni adreslerde kalır, token tutan adres sayısı artabilir ve sistem az miktarda SOL ayırır. Kapalı durumun adımları için Holders rehberine bakın.

### Q: Hizmet ücreti ne kadar?

**A:** Formun altında ücret 0.001 SOL yazıyor; kılavuzda hizmet ücreti yeni cüzdan başına 0.001 SOL. Fon cüzdanı bakiyesinin sayfanın bakiye ön kontrolünü geçmesini sağlayın.

### Q: Neden “cüzdan oluştur” düğmesi yok?

**A:** Canlı sitede ayrı bir “cüzdan oluştur” denetimi yok. “Başlat” düğmesinin yanındaki açıklama: ilk tıklamada yeni cüzdanlar oluşturulur ve tablo indirilir, işlem ancak ikinci tıklamada onayladıktan sonra başlar.

### Q: Yeni cüzdanların özel anahtarları dışa aktarılır mı?

**A:** Sayfa içi SSS: hayır; yeni cüzdanlar sayfada anında oluşturulur, günlük yalnızca adres ve hash gösterir, özel anahtar dosyası dışa aktarılmaz. Düğme yanındaki açıklama ise ilk tıklamada tablonun indirileceğini yazıyor. Yerel olarak indirdiğiniz dosyaları kendiniz saklayın.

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
