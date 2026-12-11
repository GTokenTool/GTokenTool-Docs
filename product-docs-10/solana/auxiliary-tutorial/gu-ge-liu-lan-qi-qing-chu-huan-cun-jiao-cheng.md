---
description: "Chrome’da tek bir sitenin site verilerini temizleyerek GTokenTool veya cüzdan eklentisi kaynaklı önbellek sorunlarını giderin."
---

# Chrome önbelleğini temizleme rehberi

Sayfa boş açılıyor, eski arayüz görünüyor veya cüzdan bağlantısı sorun çıkarıyorsa önce **sol.gtokentool.com** (ya da ilgili sitenin) site verilerini temizleyip ardından zorla yenileme yapabilirsiniz. Tarayıcının tüm geçmişini silmeniz gerekmez.

## Önkoşullar

1. Google Chrome kullanın (Edge’de adımlar benzerdir).
2. Temizlenecek sitenin alan adını belirleyin (örneğin `sol.gtokentool.com`).
3. Temizlemeden önce kaydedilmemiş form içerikleri varsa yedekleyin; cüzdan eklentisinin kendi verileri genellikle "tek site verisi" temizliğinden etkilenmez, ancak cüzdanınızı yedeklediğinizden emin olun.

## Adımlar

### 1. Ayarlar → Gizlilik ve güvenlik bölümünü açın

Chrome menüsü → **Ayarlar** → **Gizlilik ve güvenlik**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Site ayarları / Çerezler bölümüne girin

**Site ayarları**nı (veya "Çerezler ve site verileri"ni) açın.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. Sitelerin izinlerini ve verilerini görüntüleyin

"Sitelerin izinlerini ve cihazınızda depolanan verilerini görüntüle" listesine girin.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. Hedef siteyi arayın ve silin

`gtokentool` veya ilgili alan adını arayın → siteyi açın → **Verileri sil** / temizle.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. Siteye dönüp zorla yenileyin

GTokenTool’u yeniden açın, `Ctrl+Shift+R` (macOS: `Cmd+Shift+R`) ile zorla yenileyin ve cüzdanı yeniden bağlamayı deneyin.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## Sonuç ve önemli notlar

* Adres çubuğundaki kilit simgesi → Site ayarları → Verileri temizle yolu da kullanılabilir; adımlar Chrome sürümüne göre biraz farklılık gösterebilir.
* Sorun cüzdan eklentisindense `chrome://extensions` sayfasına gidip Phantom’un etkin ve resmi eklenti olduğunu doğrulayın; gerekirse yalnızca o sitenin yetkisini sıfırlayın, gelişigüzel "cüzdanı sıfırlamayın".

## Sıkça sorulan sorular

### S: Önbelleği temizlemek kurtarma ifadesini siler mi?

**C:** Site çerezlerini/yerel depolamayı temizlemek genellikle Phantom eklentisindeki cüzdanı silmez; kurtarma ifadesi yine çevrimdışı yedeğinize göre geçerlidir. Tarayıcı senkronizasyonu kullandıysanız senkronizasyon riskini ayrıca değerlendirin.

## GTokenTool ile iletişim

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve yasal feragat**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, herhangi bir gerekçeyle ve tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen yatırımınızı dikkatle yapın.**
