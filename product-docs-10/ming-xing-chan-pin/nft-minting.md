---
description: "ERC-721 NFT koleksiyonu dağıtın: ad, kısaltma, açıklama, adet ve kapak görseli ayarlayın; oluşturduktan sonra basıma devam edilebilir."
---

# NFT oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/nft?chainId=56)** <!-- tool-cta -->

NFT oluşturma, zincirde bir ERC-721 koleksiyonu dağıtmak demektir. Koleksiyon oluşturulduktan sonra herhangi bir adrese sürekli basım yapılabilir; ad, kısaltma, açıklama ve kapak görseli sonradan konsoldan değiştirilebilir.

Bu sayfa yalnızca koleksiyon oluşturur; ücretli satış ve davet getirisi içermez. Ücretli basım yapmak istiyorsanız [NFT satışı](nft-sale.md) sayfasına bakın.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda dağıtım ücreti ve gas için yerel coin bulunsun.
2. NFT’nin adı, kısaltması ve açıklaması.
3. Bir kapak görseli. Görsel yükleyebilir veya doğrudan `ipfs://` ya da `https://` bağlantısı girebilirsiniz.
4. Basım üst sınırına karar verin; sayfa en fazla 7000 adet destekler.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) sayfasını açın ve cüzdanı bağlayın. Geçerli ağda NFT koleksiyonu fabrikası dağıtılmış olmalıdır; sayfa desteklenip desteklenmediğini doğrudan bildirir.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>NFT koleksiyonu bilgilerini girin</p></figcaption></figure>

### 2. Koleksiyon bilgilerini girin

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Ad, kısaltma, adet, sahiplik adresi ve kapak görselini girin</p></figcaption></figure>

* **NFT adı**: koleksiyonun adı, örneğin `G Token Pass`.
* **NFT kısaltması**: koleksiyonun sembolü, örneğin `GTP`.
* **NFT açıklaması**: sözleşmeye yazılır, boş bırakılabilir.
* **NFT adedi**: koleksiyonun en fazla kaç adet basılabileceği; 7000’i aşamaz.
* **Sahiplik adresi**: varsayılan olarak mevcut cüzdandır, başka bir adres de girilebilir.
* **Logo Url**: kapak görselini yükleyin veya görsel bağlantısını doğrudan yapıştırın.

Sayfa dağıtım sonrası sözleşme adresini önceden hesaplar; oluşturmadan önce kontrol edebilirsiniz.

### 3. Oluşturma

Dağıtım ücretini kontrol ettikten sonra `NFT oluştur`a tıklayın ve cüzdanda ücreti ve gas’ı ödeyin. Oluşturma başarılı olduğunda sayfa NFT sözleşme adresini gösterir.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Dağıtım ücretini kontrol edip «NFT oluştur»a tıklayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* [NFT’lerim](https://www.gtokentool.com/nft/mine?chainId=56) sayfasında oluşturduğunuz tüm koleksiyonları görebilir, «Konsol»a tıklayarak yönetime geçebilirsiniz.
* Konsolda adı ve kapak görselini değiştirebilir, herhangi bir adrese basıma devam edebilirsiniz.
* Fiyat, alım limiti ve davet getirisi istiyorsanız [NFT satışı](nft-sale.md) ile ayrı bir satış sözleşmesi dağıtın.

## Sıkça sorulan sorular (SSS)

### S: NFT oluşturma ile NFT satışı arasındaki fark ne?

**C:** NFT oluşturma yalnızca bir koleksiyon dağıtır, sonrasında ihtiyaca göre basım yaparsınız. NFT satışı ise fiyat, ödeme para birimi, alım limiti ve davet getirisi içeren bir satış sözleşmesi dağıtır; halka satış için uygundur.

### S: Bir koleksiyonda en fazla kaç NFT basılabilir?

**C:** Sayfadaki sınır en fazla 7000 adettir.

### S: Hangi görsel biçimleri destekleniyor?

**C:** Yaygın JPG, PNG, GIF, SVG gibi biçimler kullanılabilir; doğrudan `ipfs://` veya `https://` bağlantısı da girebilirsiniz.

### S: Oluşturduktan sonra adı ve kapak görselini değiştirebilir miyim?

**C:** Evet. Koleksiyon oluşturulduktan sonra ad, kısaltma, açıklama ve kapak görseli konsoldan değiştirilebilir.

### S: Oluşturulan NFT hangi zincirde?

**C:** Seçtiğiniz ağda. Ağı değiştirdiğinizde başka bir zincirde sözleşme oluşturmuş olursunuz.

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
