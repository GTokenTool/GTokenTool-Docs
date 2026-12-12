---
description: "Birden fazla eski cüzdandaki yerel coin ve tokenları tek seferde yeni adrese taşıyın: önce tokenlar, en son ana coin."
---

# Cüzdan varlıklarını taşıma

**[Aracı aç](https://www.gtokentool.com/tr/wallet/migrate?chainId=56)** <!-- tool-cta -->

Cüzdan varlıklarını taşıma, eski cüzdanlardaki tokenları ve ana coini yeni bir adrese aktarır: önce varlıklar taranır, liste kontrol edilir, sonra transfer onaylanır. Ana coin en son taşınır ve gas için yeterli pay bırakılır.

## Önkoşullar

1. Bir EVM cüzdan araçları sayfası: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. Kaynak cüzdanların özel anahtarları, her satıra bir tane; tek seferde birden fazla eski cüzdan taşınabilir.
3. Hedef adres: tüm kaynak cüzdanların varlıkları burada toplanır.
4. Kaynak cüzdanda yalnızca token kaldıysa ve ana coin yoksa, gas ücretini karşılayacak bir cüzdan hazırlayın.
5. Hizmet ücreti: token başına 0.0001 BNB, ayrıca zincir üstü gas ücreti.

## Adımlar

### 1. Kaynak cüzdan anahtarlarını ve hedef adresi girin

«Kaynak cüzdan özel anahtarları» alanına her satıra bir özel anahtar yazın; «Hedef adres» alanına yeni cüzdanın adresini girin. Binance çekim sayfasından kopyalanan adres `0x` olmadan da doğrudan yapıştırılabilir.

<figure><img src="../../.gitbook/assets/wallet-migrate-form.png" alt=""><figcaption><p>Kaynak cüzdan özel anahtarlarını ve hedef adresi girin</p></figcaption></figure>

### 2. Gerekirse gas desteğini açın

Kaynak cüzdanda yalnızca token kaldıysa ve gas ödeyecek ana coin yoksa «Gas ücretini destek cüzdanı karşılasın» seçeneğini açın. Destek cüzdanı yalnızca kaynak cüzdana tam yetecek kadar ana coin aktarır; işlemi kaynak cüzdan kendisi imzalar, özel anahtar destek tarafına verilmez.

### 3. Tarama koşullarını ayarlayın ve tarayın

* **Yalnızca değeri ≥ (U) olanları taşı**: 0 girerseniz hepsi taşınır; fiyatı olmayan tokenlar filtreye dahil edilmez.
* **Kaynak cüzdanda ne kadar BNB bırakılsın**: 0 girerseniz hiç bırakılmaz; bozuk para bırakmak istiyorsanız tutar girin.
* **Token sözleşmesi ekle**: Taramada gözden kaçan tokenların sözleşme adresini elle yapıştırıp listeye ekleyebilirsiniz.
* **Yüksek riskli tokenları dahil et**: Varsayılan olarak airdrop çöp tokenları ve honeypot (satışı engellenen) tokenlar taşınmaz; açarsanız hepsi birlikte taşınır.

«Varlıkları tara»ya tıklayın; sayfa tokenları, bakiyeleri, ondalık basamakları ve hizmet ücretini listeler.

<figure><img src="../../.gitbook/assets/wallet-migrate-scan.png" alt=""><figcaption><p>Tarama sonrası varlık listesini kontrol edin</p></figcaption></figure>

### 4. Listeyi kontrol edip taşıyın

Taşınacak varlıkları tek tek onaylayın; yüksek riskli tokenlar varsayılan olarak hariç tutulur, emin olduktan sonra tekrar işaretleyin. Onayladıktan sonra sayfadaki yönergelere göre imzalayın: önce tokenlar, en son ana coin taşınır.

## Sonuç ve önemli notlar

* Her varlık ayrı bir işlemdir; hizmet ücreti token adedine göre alınır. Yerel coin en son gönderilir, böylece önceki işlemlerin her biri gas ücretini karşılayabilir.
* Tarama, adresin temas ettiği tokenları listeler; liste ayrıca her satırda zincir üstünde doğrulanır. Gözden kaçanları sözleşme adresini elle ekleyerek tamamlayabilirsiniz.
* Özel anahtarlar yalnızca tarayıcıda yerel olarak imzalanır, yüklenmez. Taşıma için ayırdığınız cüzdanları kullanın ve işlem bittikten sonra değiştirin.
* Yüksek riskli tokenlar varsayılan olarak taşınmaz; emin olmadığınız tokenlarda önce küçük tutarla test edin.

## Sıkça sorulan sorular (SSS)

### S: Varlıklar nasıl bulunuyor?

**C:** Dizinleme servisi adresin temas ettiği tokenları döndürür, liste her satırda zincir üstünde doğrulanır. Gözden kaçanları sözleşme adresini elle yapıştırarak ekleyebilirsiniz.

### S: Hangi tokenların taşınacağını seçebilir miyim?

**C:** Evet, her satır işaretlenebilir; yüksek riskli tokenlar varsayılan olarak hariç tutulur, emin olduktan sonra tekrar işaretleyin.

### S: Tek işlem mi, birden fazla mı?

**C:** Her varlık için bir işlem; hizmet ücreti token adedine göre alınır, yerel coin en son gönderilir.

### S: Kaynak cüzdanda gas ödeyecek BNB yoksa ne yapmalıyım?

**C:** «Gas ücretini destek cüzdanı karşılasın» seçeneğini açın; bakiyesi olan bir cüzdan, kaynak cüzdana tam yetecek kadar ana coin aktarır.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
