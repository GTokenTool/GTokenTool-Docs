---
description: "Token holderlarını hızlıca filtreleyip snapshot alın; verileri referans alarak piyasa değeri yönetimini daha iyi yapın veya büyük ölçekli airdrop kampanyaları yürütün"
---

# Token snapshot

**GTokenTool token snapshot aracı**, proje ekipleri, geliştiriciler ve topluluk yöneticileri için tasarlandı; belirli bir blok yüksekliğinde holder adreslerini ve bakiyelerini hassas biçimde çıkarır. **Hızlı ve kararlı çalışma, kolay kullanım, şeffaf veri** özellikleri sunar ve zincir üstü dökümü tek tıkla dışa aktarır. Token airdropu, beyaz liste filtreleme, holder temettüsü ve topluluk yönetişimi oylamaları için vazgeçilmez bir araçtır.

## Önkoşullar

* Token sözleşme adresini hazırlayın.
* Snapshot alınacak bloğu veya zaman noktasını belirleyin (sayfada gösterilen değerler geçerlidir).
* Araç yalnızca okuma yapar, cüzdan bağlamanız gerekmez.

## Adımlar

### 1. Ana ağa bağlanın ve tokenı girin

[Token snapshot](https://gtokentool.com/tool/snapshot?chainId=56) sayfasını açın, cüzdanı bağlayın ve snapshot alınacak tokenın sözleşme adresini girin; geçmiş bir bloğa göre snapshot almak istiyorsanız blok numarasını da yazın.

<figure><img src="../.gitbook/assets/batch2-snap-token.png" alt=""><figcaption><p>Token adresini girin, blok numarası isteğe bağlı</p></figcaption></figure>

### 2. «Sorgula»ya tıklayın

Sorgu, holder adreslerini ve bakiyelerini okur; sonuçlar aşağıdaki listede görünür.

<figure><img src="../.gitbook/assets/batch2-snap-result.png" alt=""><figcaption><p>Sorgu sonucu: holder adresleri ve bakiyeler</p></figcaption></figure>

### 3. Listeyi filtreleyin

Bakiye tutarı, adres gibi koşullara göre filtreleyip gereksiz adresleri çıkarın.

<figure><img src="../.gitbook/assets/batch2-snap-table.png" alt=""><figcaption><p>Holder listesini filtreleyin</p></figcaption></figure>

### 4. Hemen snapshot alın ve dışa aktarın

Listeyi onayladıktan sonra «Hemen snapshot al»a tıklayın; tablo olarak dışa aktarıp sonraki airdrop veya temettü işlemlerinde kullanabilirsiniz.

<figure><img src="../.gitbook/assets/batch2-snap-bottom.png" alt=""><figcaption><p>Hemen snapshot alın ve listeyi dışa aktarın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Snapshot, belirli bir bloğun holder adreslerini ve bakiyelerini dışa aktarır; genelde airdrop listelerinde kullanılır.
* Sonuçlar zincir üstü veridir; yalnızca okuma olduğu için ücret çıkmaz.
* Dışa aktarmadan önce token adresini ve snapshot bloğunu kontrol edin.

## Sıkça sorulan sorular (SSS)

### S: Token snapshot ne işe yarar?

**C:** Belirtilen blok yüksekliğinde tüm holder adreslerinin bakiyesini görüntü alır; airdrop, temettü, beyaz liste istatistikleri gibi işlerde kullanılır.

### S: Hangi tokenlar destekleniyor?

**C:** BSC ağındaki tüm standart BEP20 tokenları desteklenir; sözleşme adresini girin, snapshot alabilirsiniz.

### S: Snapshot için onay veya gas gerekir mi?

**C:** Hayır, zincir üstü okuma sorgusudur; transfer yapmaz, zincire yazmaz, hiçbir işlem ücreti yoktur.

### S: Snapshot sonucu doğru mu?

**C:** Veriler doğrudan zincir üstü blok bilgisinden okunur, sonuç doğrudur; BscScan ile karşılaştırabilirsiniz.

### S: Snapshot sonucu dışa aktarılabilir mi?

**C:** Excel tablosu olarak dışa aktarılabilir; cüzdan adresi, cüzdan bakiyesi, elde tutulan miktar gibi detayları içerir.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
