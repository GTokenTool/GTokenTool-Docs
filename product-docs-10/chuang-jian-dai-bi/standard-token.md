---
description: "Standart token oluşturma akışı: ağı seçin, cüzdanı bağlayın, ad ve toplam arzı girin, dağıtın; sözleşmede işlem vergisi yoktur."
---

# Standart token

**[Aracı aç](https://www.gtokentool.com/tr/tokenfactory?chainId=56)** <!-- tool-cta -->

Standart token en çok kullanılan türdür: sözleşme temizdir, işlem vergisi ve ek mekanizma yoktur, dağıtım tamamlandıktan sonra cüzdanda, DEX’lerde ve blok gezginlerinde sorunsuz çalışır. 14 EVM ağını destekler; form ve adımlar her ağda birebir aynıdır, tek fark token standardı ve platformun dağıtım ücretidir.

## Video rehberi

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

İşlem vergisi veya temettü mekanizması istiyorsanız önce [Token türlerinin karşılaştırması](dai-bi-lei-xing.md) sayfasına bakın; ağ listesi ve ücretler için [Çoklu zincirde tek tıkla token çıkarma](../evm/start/duo-lian-zhi-chi.md).

## Önkoşullar

1. Bir EVM cüzdanı: MetaMask veya hedef ağı destekleyen herhangi bir tarayıcı cüzdanı. Kurulum adımları için [MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Hedef ağın yerel coin’i: platformun dağıtım ücretini ve zincir üstü gas’ı ödemek için. BSC’de BNB, Ethereum / Base / Arbitrum’da ETH, diğer ağlarda o ağın kendi yerel coin’i.
3. Token bilgileri: ad, sembol, ondalık basamak sayısı (0–18, varsayılan 18) ve toplam arz. Ondalık basamak sayısı ile toplam arz zincire yazıldıktan sonra değiştirilemez.
4. Sahip adresi: varsayılan olarak bağlı cüzdanınızdır, başka bir adres de girebilirsiniz; bu adres tokenın sahibi olur.
5. Sözleşme adresi: varsayılan sözleşme adresi dağıtımdan önce sayfada görünür; daha akılda kalıcı bir adres istiyorsanız dağıtmadan önce vanity adresle değiştirebilirsiniz.

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

[Token oluşturma sayfasını](https://www.gtokentool.com/tokenfactory?chainId=56) açın, üst kısımdaki ağ menüsünden dağıtım yapacağınız ağı seçin; adres çubuğuna `?chainId=` ekleyerek ilgili ağı doğrudan da açabilirsiniz.

Sağ üstteki «Cüzdanı bağla»ya tıklayın, açılan pencerede **Injected** seçeneğini (MetaMask gibi tarayıcı eklentisi cüzdanları) seçin ve cüzdanın o anki ağının sayfayla aynı olduğunu kontrol edin.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Ağı üst kısımdaki ağ menüsünden seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. Standart tokenı seçin ve bilgileri girin

«Token türünü seç» bölümünde **Standart token** seçeneğine tıklayın, ardından temel bilgileri doldurun:

* **Token adı**: tam ad; cüzdanlarda ve fiyat takip sitelerinde görünen isim, örneğin `GToken Örnek`.
* **Token sembolü**: kısa ad, örneğin `GTD`; genellikle 3–5 büyük harf.
* **Ondalık basamak**: virgülden sonraki hane sayısı, varsayılan 18; en iyi uyumluluk için 18 girin.
* **Toplam arz**: dağıtım sırasında sahip adresine bir defada basılan miktar.
* **Sahip adresi**: varsayılan olarak bağlı cüzdanınızdır, başka bir adres de girebilirsiniz.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Token bilgilerini doldurun</p></figcaption></figure>

### 3. Ücreti kontrol edin ve dağıtın

Sayfada «Dağıtım» bölümüne inin:

* **Sözleşme adresi** varsayılan olarak hazırdır, doğrudan kullanabilirsiniz; daha akılda kalıcı bir adres istiyorsanız «Vanity adres ister misiniz?» seçeneğine tıklayıp değiştirin.
* «Bu dağıtımın platform hizmet ücreti» tutarının seçtiğiniz ağla uyumlu olduğunu doğrulayın; cüzdanın ağ ücreti ayrıca hesaplanır ve imza anındaki tutar geçerlidir.

«Token oluştur»a tıklayın, cüzdanınızda ağı, platform ücretini ve gas’ı kontrol edip işlemi onaylayın ve zincire yazılmasını bekleyin. Cüzdan bağlı değilse düğme sizi önce bağlantı kurmaya yönlendirir.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Platform ücretini kontrol edip «Token oluştur»a tıklayın</p></figcaption></figure>

### 4. Dağıtım tamamlandıktan sonra

İşlem onaylandığında sayfa yeni tokenın sözleşme adresini ve «Token yönetimi» girişini gösterir; sonraki ad değiştirme, ek basım gibi yönetim işlemlerini buradan yaparsınız.

Sözleşme adresini kopyalayıp ilgili ağın blok gezgininde aratın; tokenı ve dağıtım işlemini görürsünüz. Yeni token cüzdanınızın varlık listesinde kendiliğinden görünmez; cüzdanda «Token ekle / Token içe aktar» seçeneğini kullanıp sözleşme adresini yapıştırmanız gerekir.

## Sonuç ve önemli notlar

* Sayfa sözleşme adresini veriyor ve bu adres ilgili ağın blok gezgininde görünüyorsa dağıtım tamamlanmıştır.
* Platformün dağıtım ücreti ağa ve token türüne göre alınır, zincir üstü gas ayrıca ödenir; kesin tutar için cüzdan onay ekranı esas alınır.
* Ad, sembol, ondalık basamak, toplam arz ve sözleşme adresi zincire yazıldıktan sonra değiştirilemez; doldurmadan önce kontrol edin.
* Başarısız dağıtımda platform ücreti alınmaz: parametrelerde sorun varsa cüzdan imzasından önce uyarı görürsünüz, işlem hiç başlatılmaz.
* Token çıkarmak yalnızca ilk adımdır; tokenın alınıp satılabilmesi için ayrıca havuz oluşturup likidite eklemeniz gerekir.

## Sıkça sorulan sorular

### S: BSC’de standart token çıkarmak ne kadar tutuyor?

**C:** Platformün dağıtım ücreti 0.05 BNB’dir, zincir üstü gas ayrıca ödenir; toplam tutar için cüzdan onay ekranı esas alınır. Diğer ağların ücretleri için [Çoklu zincirde tek tıkla token çıkarma](../evm/start/duo-lian-zhi-chi.md) sayfasına bakın.

### S: Ondalık basamak ve toplam arzı nasıl girmeliyim?

**C:** Tokenların büyük çoğunluğunda ondalık basamak 18’dir; bu değer cüzdanlar, DEX’ler ve borsalarla uyumludur. Toplam arzı planınıza göre girin; her ikisi de dağıtımdan sonra değiştirilemez.

### S: Dağıtım başarısız olursa platform ücreti kesilir mi?

**C:** Hayır. Parametrelerde sorun varsa cüzdan imzasından önce uyarı görürsünüz, işlem başlatılmaz.

### S: Oluşturduktan hemen sonra alım satım yapılabilir mi?

**C:** Hayır. Standart tokenda yalnızca dağıtım tamamlanır; alım satım için DEX’te likidite havuzu oluşturmanız gerekir.

### S: Tokena logo eklemek veya açık kaynak yapmak istersem?

**C:** Logo için [Tokena nasıl logo eklenir](../dai-bi-zen-me-shang-tou-xiang-logo.md), açık kaynak doğrulaması için [Sözleşmeyi açık kaynağa açma](open-source.md) sayfasına bakın.

## GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda ve herhangi bir gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**

