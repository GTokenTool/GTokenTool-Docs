---
description: "Aynı “yeni adresten alım” aracı; “alımdan sonra ana cüzdana geri gönder” kapatılır, tokenlar yeni adreslerde kalır ve token tutan adres sayısı artar."
---

# Pump yeni adresten alım (↑Holders) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/pumpMakerBuyers)** <!-- tool-cta -->

Bu sayfa “alımdan sonra ana cüzdana geri gönder” **kapalıyken** kullanımı anlatır: alınan tokenlar yeni adreslerde kalır; bu, işlem hareketliliğini ve bağımsız adreslerin alım sayısını artırırken token tutan adres sayısını da yükseltir. Toplamanın açık (varsayılan) olduğu kullanım için Pump yeni adresten alım (↑Makers) rehberine bakın. [Yeni adresten alım](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers) sayfasını açabilirsiniz. Sayfanın altında ücret **0.001 SOL** olarak görünür; kılavuz hizmet ücretini **yeni cüzdan başına 0.001 SOL** olarak yazıyor.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Fon cüzdanının özel anahtarı (yalnızca resmi sayfaya girilir).
3. Alınacak tokenın sözleşme adresi.
4. Fon cüzdanında fonlama tamponu, alım tutarı, bahşiş, hizmet ücreti ve ağ ücreti için yeterli pay; toplama kapalıyken sistem ayrıca yeni adreslerde az miktarda SOL ayırır.
5. **Ücretler**: ücret **0.001 SOL**; kılavuzda “hizmet ücreti yeni cüzdan başına 0.001 SOL”. Bahşiş kademeleri **0.0001 / 0.0003 / 0.0008** SOL.

## Adımlar

### 1. Yeni adresten alımı açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Sayfa başlığı “Yeni adresten alım”. “Alımdan sonra ana cüzdana geri gönder”i kapatmanız bu sayfada anlatılan duruma geçmeniz için yeterlidir.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Yeni adresten alım tam sayfa (toplama kapalı)"><figcaption><p>Burada “alımdan sonra ana cüzdana geri gönder” kapatılmıştır; tokenlar yeni adreslerde kalacak</p></figcaption></figure>

### 2. Alınacak tokenı ve DEX’i seçin

“01 Alınacak token” bölümünde token adresini girin; DEX seçimi varsayılan olarak **Pump**’tır. Bu denetimler toplama anahtarına göre değişmez.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Alınacak token ve DEX"><figcaption><p>Alınacak tokenı girin; DEX seçimi Pump olarak görünür</p></figcaption></figure>

### 3. Fon cüzdanını girin

“02 Cüzdan” bölümünde “Özel anahtar”ı girin; “Bakiyeyi yenile” ile kontrol edebilirsiniz.

{% hint style="warning" %}
Özel anahtarı yalnızca resmi sayfaya girin. Toplama kapalıyken yeni adresler token ve ayrılmış SOL tutacağı için, ilk “Başlat”ta indirilebilecek tabloyu daha da dikkatli saklayın.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Fon cüzdanı boş giriş"><figcaption><p>Fon cüzdanı özel anahtar giriş alanı; boş durumda adres ve bakiye --</p></figcaption></figure>

### 4. Toplamayı kapatıp parametreleri ayarlayın

“03 Alım parametreleri”nde alım adresi sayısını ve alım tutarını ayarlayın, “Alımdan sonra ana cüzdana geri gönder”i **kapalı** yapın. Kapalıyken açıklama (alıntı): alınan tokenlar yeni adreslerde kalır; işlem hareketliliği ile bağımsız adreslerin alım sayısı artarken token tutan adres sayısı da yükselir, sistem sonraki işlemler veya toplama için az miktarda SOL ayırır. Bahşiş kademesini seçin.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Toplama kapalıyken alım parametreleri"><figcaption><p>“Alımdan sonra ana cüzdana geri gönder” kapatıldı; alım tutarını ve bahşişi kontrol edin</p></figcaption></figure>

### 5. “Başlat” ile oluşturup işlemi onaylayın

Canlı sitede “cüzdan oluştur” düğmesi **yoktur**. Eşdeğer denetim tıklanmamış “Başlat”tır. Yan not (alıntı): ilk tıklamada yeni cüzdanlar oluşturulur ve tablo indirilir, işlem ancak ikinci tıklamada onayladıktan sonra başlar. Ücret **0.001 SOL**.

Sayfa içi SSS ayrıca şunu yazıyor: yeni cüzdanların özel anahtarı saklanır mı? / Hayır. Yeni cüzdanlar sayfada anında oluşturulur, günlük yalnızca adres ve hash gösterir, özel anahtar dosyası dışa aktarılmaz. Düğme yanındaki açıklama ise ilk tıklamada tablonun indirileceğini yazıyor.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Tıklanmamış başlat düğmesi ve tablo indirme açıklaması"><figcaption><p>Tıklanmamış “Başlat” düğmesi ve “ilk tıklamada yeni cüzdanlar oluşturulur, tablo indirilir” açıklaması; bu rehberde düğmeye tıklanmadı</p></figcaption></figure>

## Sonuç ve önemli notlar

* Makers rehberinden farkı “alımdan sonra ana cüzdana geri gönder” anahtarıdır.
* Toplamayı kapatmak token tutan adres sayısını artırır; yeni adreslerde sonraki işlemler veya toplama için az miktarda SOL kalmalıdır.
* Sayfa içi SSS özel anahtar dosyası dışa aktarılmadığını söylüyor, düğme açıklaması ise ilk tıklamada tablonun indirileceğini yazıyor; yerel indirmeleri kendiniz saklayın.

## Sıkça sorulan sorular (SSS)

### Q: Makers rehberinden farkı ne?

**A:** Yalnızca toplama anahtarı: Makers’ta varsayılan açıktır (tokenlar ana cüzdana döner); bu sayfada kapalıdır (tokenlar yeni adreslerde kalır). Ücret, DEX ve başlat düğmesi mantığı aynıdır. Ayrıntılar için Makers rehberine bakın.

### Q: “cüzdan oluştur” var mı?

**A:** Yok. “Başlat”ı kullanın: ilk tıklamada oluşturur ve tabloyu indirir, ikinci onaydan sonra işlem yapılır.

### Q: Özel anahtarlar sonunda dışa aktarılıyor mu?

**A:** SSS dışa aktarılmadığını söylüyor; düğme açıklaması ilk tıklamada tablonun indirileceğini yazıyor. Yerel olarak indirilen dosyaları kendiniz saklayın.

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
