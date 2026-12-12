---
description: "Tek adresten birden fazla alıcıya aynı anda token gönderin. CSV dosyası içe aktarma ve eşit ya da değişken dağıtım desteklenir. Birden fazla transferi tek işlemde tamamlayarak ağ ücretinden 90%’a kadar tasarruf edin."
---

# Toplu transfer / airdrop

Toplu transfer aracı, token dağıtımını yüksek sıklıkta ve büyük hacimde yapması gereken geliştiriciler ve proje ekipleri için tasarlanmıştır. Sade bir arayüz sayesinde adres içe aktarmadan transferi onaylamaya kadar tüm akışı bir dakika içinde tamamlayabilirsiniz.

## Video rehberi

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Önkoşullar

* Cüzdanı bağlayın ve ağı doğrulayın; cüzdanda ağ ücreti ve hizmet ücreti için yerel coin hazır olsun.
* Göndereceğiniz varlığı belirleyin: token adresini boş bırakırsanız yerel coin, ERC-20 / BEP-20 adresi girerseniz ilgili token gönderilir.
* Adresleri ve tutarları hazırlayın: CSV / TXT dosyası veya doğrudan «adres,tutar» biçiminde satır satır yapıştırma.
* Hizmet ücreti 200 adreslik parti başına 0.01 yerel coindir ve parti bazında alınır.

## Adımlar

### 1. Cüzdanı bağlayın

[Toplu airdrop](https://gtokentool.com/sendertoken?chainId=56) sayfasını açın, cüzdanı bağlayın ve ağı doğrulayın.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Cüzdanı bağlayın ve ağı doğrulayın</p></figcaption></figure>

### 2. Airdrop hedeflerini ve listeyi girin

Token adresini boş bırakırsanız yerel coin airdropu yapılır; ERC-20 adresi girerseniz önce toplam tutar kadar tek seferlik onay alınır. Adresler ve tutarlar CSV/TXT olarak yüklenebilir veya doğrudan satır satır yapıştırılabilir.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Adresleri ve tutarları girdiğinizde sağ tarafta geçerli satır sayısı görünür</p></figcaption></figure>

### 3. Hizmet ücretini kontrol edin ve gönderin

200 adresi aşan listeler otomatik olarak partilere bölünür ve hizmet ücreti parti bazında alınır; tutarı kontrol ettikten sonra gönder düğmesine tıklayın ve cüzdanda her partiyi onaylayın.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Hizmet ücretini kontrol ettikten sonra gönderin</p></figcaption></figure>

## Sonuç ve önemli notlar

* Her partide en fazla 200 adres bulunur; fazlası otomatik olarak bölünür ve her parti için bir kez onay verirsiniz.
* ERC-20 tokenları yalnızca 1. partide bir kez onaylanır, sonraki partiler bu onayı kullanır; yerel coin onay gerektirmez.
* Hizmet ücreti parti bazında alınır ve adres sayısından bağımsızdır; ağ ücreti ayrıca ödenir.
* Göndermeden önce adresler ve tutarlar doğrulanır; biçimi hatalı satırlar ödeme öncesinde işaretlenir.

## Sıkça sorulan sorular

### S: Toplu transfer nedir?

**C:** Birden fazla adrese aynı anda token gönderme işlemidir; hızlıdır ve ağ ücretinden tasarruf sağlar.

### S: İşlem ücreti nasıl hesaplanır?

**C:** Her 200 adres için 0.01 BNB gerekir; tek tek transferden daha ucuza gelir.

### S: BNB transfer edilebilir mi?

**C:** Hem tokenlar hem BNB ile toplu transfer desteklenir.

### S: Gönderim başarısız olursa iade edilir mi?

**C:** Başarısız tutarlar otomatik olarak iade edilir; başarıyla tamamlanan kısım geri alınmaz.

GTokenTool, Solana zincirinde çalışan verimli ve güvenli bir otomasyon aracıdır; kod yazmadan SOL ve SPL tokenlarında büyük ölçekli airdrop ve çok adresli dağıtımı hızlıca yapmanızı sağlar.

### GTokenTool ile bağlantı kurun <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [Gitbook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve sorumluluk reddi
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**

