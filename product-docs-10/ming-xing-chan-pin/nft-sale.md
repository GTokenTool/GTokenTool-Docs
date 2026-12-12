---
description: "Ücretli basım ve en fazla 8 seviyeli davet getirisi içeren NFT satış sözleşmesi dağıtın; fiyat, ödeme para birimi ve adres başına limit belirleyin."
---

# NFT satışı

**[Aracı aç](https://www.gtokentool.com/tr/nft/sale?chainId=56)** <!-- tool-cta -->

NFT satışı, zincirde ücretli basım içeren bir sözleşme dağıtmaktır: kullanıcılar sizin belirlediğiniz fiyattan ve ödeme para birimiyle NFT basar, davet edenler kademeye göre getiri alır. Fiyat, ödeme para birimi, en fazla adet ve adres başına limit oluşturma sırasında ayarlanır; oluşturduktan sonra konsoldan düzenlenebilir.

Yalnızca sürekli basım yapılabilen bir NFT koleksiyonu istiyor, fiyat ve getiri istemiyorsanız [NFT oluşturma](nft-minting.md) yeterlidir.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda dağıtım ücreti ve gas için yerel coin bulunsun.
2. Satışın adı, kısaltması ve açıklaması.
3. Bir NFT görseli; yükleyebilir veya `ipfs://` / `https://` bağlantısı girebilirsiniz.
4. Basım fiyatı, ödeme para birimi, en fazla basım adedi ve adres başına üst sınırı belirleyin.
5. Davet getirisini açacaksanız en fazla 8 seviyenin oranlarını önceden planlayın.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) sayfasını açın ve cüzdanı bağlayın. Sayfa, geçerli ağda NFT satış fabrikasının dağıtılmış olup olmadığını kontrol eder.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>NFT satış parametrelerini girin</p></figcaption></figure>

### 2. Temel bilgileri girin

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Satış adını, NFT sözleşmesini ve ödeme para birimini girin</p></figcaption></figure>

* **Satış adı**: örneğin `G Token Pass`.
* **Satış kısaltması**: örneğin `GTP`.
* **Satış açıklaması**: basım sayfasında gösterilir.

### 3. Görsel malzemeleri girin

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Kapak ve tanıtım görsellerini yükleyin</p></figcaption></figure>

* **NFT görseli**: basım sayfasında gösterilecek görsel; yükleyebilir veya bağlantı yapıştırabilirsiniz.
* **Grup bağlantısı**: Telegram grup bağlantısı, örneğin `https://t.me/gtoken`; katılımcılara gösterilir.

### 4. Satış kurallarını ayarlayın

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Fiyat, alım limiti ve zamanı ayarlayın</p></figcaption></figure>

* **Basım fiyatı**: kullanıcının bir NFT basmak için ne kadar ödeyeceği.
* **Ödeme para birimi**: ağın yaygın ödeme coinlerinden biri seçilebilir veya ERC-20 adresi elle girilebilir.
* **En fazla basım adedi**: bu turda en fazla kaç NFT satılacağı.
* **Alıcı adres**: kullanıcıların ödediği tutar anında buraya gelir; varsayılan olarak mevcut cüzdandır.
* **Adres başına basım üst sınırı**: her adresin en fazla kaç NFT basabileceği; boş bırakılırsa sınır yoktur.

### 5. Davet getirisini ayarlayın (isteğe bağlı)

En fazla 8 seviye; her seviye basım tutarının yüzdesi olarak o seviyedeki davet edene verilir. `Yeni seviye ekle`ye tıklayarak eklemeye devam edebilir, sağdaki `✕` ile silebilirsiniz.

### 6. Ücretleri kontrol edip oluşturun

Sayfanın altında şunlar gösterilir:

* **Dağıtım hizmet ücreti**: geçerli ağa göre fiyatlandırılır, sayfada gösterilen değer geçerlidir.
* **Platform işlem ücreti**: NFT satış tutarı üzerinden %2 alınır.

Onayladıktan sonra `NFT satışı oluştur`a tıklayın ve cüzdanda ücreti ve gas’ı ödeyin. Oluşturma başarılı olduğunda sayfa satış sözleşmesi adresini gösterir.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Ücretleri kontrol edip satışı oluşturun</p></figcaption></figure>

## Sonuç ve önemli notlar

* [NFT satışlarım](https://www.gtokentool.com/nft/sales?chainId=56) sayfasında oluşturduğunuz tüm satış sözleşmelerini görebilir, «Konsol»a tıklayarak yönetime geçebilirsiniz.
* Konsolda basım fiyatını, davet getirisini ve basım kotasını değiştirebilir, basıma devam edebilirsiniz.
* Satış bağlantısını kullanıcılara gönderdiğinizde, belirlediğiniz kurallara göre basıma katılabilirler.

## Sıkça sorulan sorular (SSS)

### S: NFT satışı ile NFT oluşturma arasındaki fark ne?

**C:** NFT oluşturma yalnızca bir koleksiyon dağıtır; NFT satışı ise fiyat, ödeme para birimi, alım limiti ve davet getirisi içeren bir satış sözleşmesi dağıtır; halka satış için uygundur.

### S: Kendi tokenımla ödeme alabilir miyim?

**C:** Evet. Ödeme para birimi olarak ağın yaygın coinleri seçilebilir veya herhangi bir ERC-20 token adresi elle girilebilir.

### S: Getiri en fazla kaç seviye?

**C:** En fazla 8 seviye; her seviye basım tutarının yüzdesi olarak o seviyedeki davet edene verilir.

### S: Oluşturduktan sonra fiyat ve limitler değiştirilebilir mi?

**C:** Evet. Basım fiyatı, davet getirisi ve basım kotası konsoldan düzenlenebilir.

### S: Platform işlem ücreti nasıl alınıyor?

**C:** NFT satış tutarı üzerinden %2 alınır ve kullanıcının basım ödemesi sırasında tahsil edilir; dağıtım sırasında ayrıca bir dağıtım hizmet ücreti alınır.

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
