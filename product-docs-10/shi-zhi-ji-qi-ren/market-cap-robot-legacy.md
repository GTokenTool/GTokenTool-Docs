---
description: "Piyasa değeri botu (eski sürüm): eski arayüz ve iş akışı"
---

# Piyasa değeri botu (eski sürüm)

> Bu, piyasa değeri botunun eski sürüm rehberidir. Yeni sürüm yayında; arayüz ve özellikler için [Piyasa değeri botu](market-cap-robot.md) sayfasına bakın.

## Piyasa değeri botu video rehberi

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Piyasa değeri botunun desteklediği ağlar ve Swap'lar

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4(CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Piyasa değeri botu adım adım kullanım

### 1. Cüzdanı bağlayın

Piyasa değeri botu: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Piyasa değeri botu sayfasına girin, sağ üstteki cüzdan bağlama düğmesine tıklayın (MetaMask’ı seçin) ve ardından ağı seçin; örnekte BSC test ağını kullanıyorum. Cüzdandaki ağın seçtiğiniz ağla aynı olmasına dikkat edin, aksi hâlde gereksiz kayıp yaşarsınız.

<mark style="color:purple;">Abonelik olmayan ücret: işlem başına 0.0001 BNB; ağa göre değişir, sayfada yazan tutar geçerlidir.</mark> `Üyelik avantajlarını aç`a tıklayarak abonelik sayfasına geçebilirsiniz.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Cüzdanı bağlayın</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Ağı seçin</p></figcaption></figure>

### 2. Temel ayarlar

Borsayı seçin, token adresini girin ve ilgili havuz türünü seçin veya yazın. PancakeSwap V3 seçerseniz ilgili havuz ücret kademesini de seçmeniz gerekir.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Token bilgilerini yapılandırın</p></figcaption></figure>

Ayarları tamamladıktan sonra `Havuzu sorgula`ya tıklayıp havuz bilgilerinin doğru olduğunu onaylayın. Sorgu başarısız olursa havuz bilgilerinde hata olup olmadığını kontrol edin.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Havuzu sorgula</p></figcaption></figure>

### 3. İşlem modunu seçin ve parametreleri ayarlayın

Dört mod arasından seçim yapabilirsiniz: fiyat yükseltme, fiyat düşürme, hacim üretme, düşükten alıp yüksekten satma.

#### Fiyat yükseltme modu:

* **Alım hesaplama yöntemi:** tutar, miktar (iki tarafa aynı değer girilirse sabit değer olur)
* **Zaman aralığı:** varsayılan 8\~15 saniye, kendiniz değiştirebilirsiniz
* **Kayma (slippage):** zorunlu, ihtiyacınıza göre ayarlayın
* **Gelişmiş ayarlar:** zorunlu değil
* **Cüzdan kullanım sırası:** sıralı, rastgele
* **Hedef fiyat:** hedef fiyata ulaşıldığında program durur (<mark style="color:purple;">fiyat yükseltme modunda hedef fiyat mevcut fiyattan büyük olmalıdır</mark>)
* **gasLimit / gasPrice / cüzdanların eşzamanlı işlemi:** çok cüzdanla aynı anda alım satım (<mark style="color:purple;">fiyat yükseltme modu yalnızca tek tıkla alımı destekler, alım hesaplama yönteminde tutar seçilmelidir</mark>), yürütme sayısı ayarlanabilir (varsayılan bir kez)

Cüzdanların eşzamanlı işlem yapmasını kullanacaksanız önce `Onayla`ya, sonra `Tek tıkla al`a tıklayın.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Fiyat yükseltme modu parametreleri</p></figcaption></figure>

#### Fiyat düşürme modu:

* **Satım hesaplama yöntemi:** yüzde, tutar, miktar (iki tarafa aynı değer girilirse sabit değer olur)
* **Zaman aralığı:** varsayılan 8\~15 saniye, kendiniz değiştirebilirsiniz
* **Kayma (slippage):** zorunlu, ihtiyacınıza göre ayarlayın
* **Gelişmiş ayarlar:** zorunlu değil
* **Cüzdan kullanım sırası:** sıralı, rastgele
* **Hedef fiyat:** hedef fiyata ulaşıldığında program durur (<mark style="color:purple;">fiyat düşürme modunda hedef fiyat mevcut fiyattan küçük olmalıdır</mark>)
* **gasLimit / gasPrice / cüzdanların eşzamanlı işlemi:** çok cüzdanla aynı anda alım satım (<mark style="color:purple;">fiyat düşürme modu yalnızca tek tıkla satımı destekler, satım hesaplama yönteminde miktar veya yüzde seçilmelidir</mark>), yürütme sayısı ayarlanabilir (varsayılan bir kez)

Cüzdanların eşzamanlı işlem yapmasını kullanacaksanız önce `Onayla`ya, sonra `Tek tıkla sat`a tıklayın.

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Fiyat düşürme modu parametreleri</p></figcaption></figure>

#### Hacim üretme modu:

* **Alım olasılığı:** girdiğinizde satım olasılığı otomatik hesaplanır (alım olasılığı %40 ise satım olasılığı %60 olur)
* **Alım hesaplama yöntemi:** tutar, miktar (iki tarafa aynı değer girilirse sabit değer olur)
* **Satım hesaplama yöntemi:** yüzde, tutar, miktar (iki tarafa aynı değer girilirse sabit değer olur)
* **Zaman aralığı:** varsayılan 8\~15 saniye, kendiniz değiştirebilirsiniz
* **En düşük fiyat:** çalışma sırasında güncel fiyat bu değerin altına düşerse yürütme durur, varsayılan 0 (zorunlu değil)
* **En yüksek fiyat:** çalışma sırasında güncel fiyat bu değerin üstüne çıkarsa yürütme durur, varsayılan sonsuz (zorunlu değil)
* **Kayma (slippage):** zorunlu, ihtiyacınıza göre ayarlayın
* **Gelişmiş ayarlar:** zorunlu değil
* **Cüzdan kullanım sırası:** sıralı, rastgele
* **gasLimit / gasPrice / cüzdanların eşzamanlı işlemi:** çok cüzdanla aynı anda alım satım (<mark style="color:purple;">hacim üretme modu desteklemez</mark>), yürütme sayısı ayarlanabilir (varsayılan bir kez)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Hacim üretme modu parametreleri</p></figcaption></figure>

#### Düşükten alıp yüksekten satma modu:

* **Alım hesaplama yöntemi:** tutar, miktar (iki tarafa aynı değer girilirse sabit değer olur)
* **Satım hesaplama yöntemi:** yüzde, tutar, miktar (iki tarafa aynı değer girilirse sabit değer olur)
* **Zaman aralığı:** varsayılan 8\~15 saniye, kendiniz değiştirebilirsiniz
* **En düşük fiyat:** bu fiyatın altında alıma geçer, piyasa değeri yönetiminde fiyat tabanı oluşturmak için kullanılır
* **En yüksek fiyat:** bu fiyatın üstünde satışa geçer, piyasa değeri yönetiminde üst fiyat sınırı için kullanılır
* **Kayma (slippage):** zorunlu, ihtiyacınıza göre ayarlayın
* **Gelişmiş ayarlar:** zorunlu değil
* **Cüzdan kullanım sırası:** sıralı, rastgele
* **gasLimit / gasPrice / cüzdanların eşzamanlı işlemi:** çok cüzdanla aynı anda alım satım (<mark style="color:purple;">düşükten alıp yüksekten satma modu desteklemez</mark>), yürütme sayısı ayarlanabilir (varsayılan bir kez)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Düşükten alıp yüksekten satma modu parametreleri</p></figcaption></figure>

### 4. Cüzdanları içe aktarın

`Cüzdanları içe aktar`a tıklayın, cüzdan özel anahtarını girin ve `İçe aktar`a basın.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Cüzdanı içe aktarın</p></figcaption></figure>

İçe aktarma başarılı olduğunda altında cüzdan bakiyesi, havuzdaki token bakiyesi ve token bakiyesi görünür. Görünmüyorsa «Yenile»ye tıklayıp güncel bakiyeleri alın. <mark style="color:purple;">Her işlemden önce bir kez yenilemeniz önerilir; bakiye yetersizliği yüzünden işlem başarısız olmasın.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Cüzdan başarıyla içe aktarıldı</p></figcaption></figure>

### 5. İşleme başlayın

`Başla`ya tıklayın, işlemler yürütülmeye başlar. Hedef fiyat ayarlamadıysanız veya cüzdanların eşzamanlı işlemi açıksa işlemi kendiniz `Durdur`a basarak durdurmanız gerekir. İşlem başarılı olduğunda işlem hash’i gösterilir. Hash’e tıklayıp ilgili blok gezginine geçebilir ve işlemin ayrıntılarını görebilirsiniz.

#### Fiyat yükseltme modu:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Fiyat yükseltme modu işlem günlüğü</p></figcaption></figure>

`Yenile`ye tıklayarak alımın başarılı olup olmadığını görebilirsiniz.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Fiyat yükseltme modu işlem sonucu</p></figcaption></figure>

#### Fiyat düşürme modu:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Fiyat düşürme modu işlem günlüğü</p></figcaption></figure>

`Yenile`ye tıklayarak satışın başarılı olup olmadığını görebilirsiniz.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Fiyat düşürme modu işlem sonucu</p></figcaption></figure>

#### Hacim üretme modu:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Hacim üretme modu işlem günlüğü</p></figcaption></figure>

`Yenile`ye tıklayarak işlemin başarılı olup olmadığını görebilirsiniz.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Hacim üretme modu işlem sonucu</p></figcaption></figure>

#### Düşükten alıp yüksekten satma modu:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Düşükten alıp yüksekten satma modu işlem günlüğü</p></figcaption></figure>

`Yenile`ye tıklayarak işlemin başarılı olup olmadığını görebilirsiniz.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Düşükten alıp yüksekten satma modu işlem sonucu</p></figcaption></figure>

### 6. Diğer özellikler

#### Cüzdan oluşturma:

`Cüzdan oluştur`a tıklayın, oluşturulacak cüzdan sayısını girin ve `Onayla`ya basın. <mark style="color:purple;">Dikkat: cüzdan oluşturma var olan cüzdanların üzerine yazar ve geri getirilemez. Var olan cüzdanların özel anahtarlarını mutlaka saklayın.</mark> <mark style="color:purple;background-color:purple;">Ücretsizdir.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Cüzdan oluştur</p></figcaption></figure>

Oluşturma başarılı olduktan sonra `Özel anahtarları dışa aktar`a tıklayın. <mark style="color:purple;">Cüzdan bilgilerinin eksiksiz indiğini mutlaka kontrol edin, gereksiz kayıp yaşamayın.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Özel anahtarları dışa aktar</p></figcaption></figure>

#### Transfer:

İlgili tokenın yanındaki `Transfer` düğmesine tıklayarak bağlı cüzdandaki tokenları her cüzdana dağıtabilirsiniz. <mark style="color:purple;">Transfer başına ücret 0.02 BNB’dir, bağlı cüzdan öder; abonelerde yarıya iner.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Toplu transfer</p></figcaption></figure>

Transfer başarılı olduğunda bir bildirim çıkar; `Yenile`ye tıklayarak transfer durumunu da görebilirsiniz.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Toplu transfer başarılı</p></figcaption></figure>

#### Tek cüzdanla satış:

İlgili cüzdanın yanındaki `Sat` düğmesine tıklayarak o cüzdandaki tüm tokenları tek başına satabilirsiniz. <mark style="color:purple;">Ücret fiyat düşürme moduyla aynıdır,</mark> <mark style="color:purple;background-color:purple;">aboneler için ücretsizdir.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Tek cüzdanla satış</p></figcaption></figure>

#### Tek tıkla tümünü boşaltma:

`Tek tıkla tümünü boşalt`a tıklayarak tüm cüzdanlardaki tokenları satabilirsiniz. <mark style="color:purple;">Ücret fiyat düşürme moduyla aynıdır,</mark> <mark style="color:purple;background-color:purple;">aboneler için ücretsizdir.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Tek tıkla tümünü boşaltma</p></figcaption></figure>

#### Toplama:

İlgili tokenın yanındaki toplama düğmesine tıklayarak tüm cüzdanlardaki tokenları belirlediğiniz cüzdanda toplayabilirsiniz. <mark style="color:purple;background-color:purple;">Ücretsizdir.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Toplu toplama</p></figcaption></figure>

## Sıkça sorulan sorular (SSS)

### S: Toplu alım/satım yapan cüzdanlar sandviç botu veya bot olarak tanınır mı?

**C:** Hayır. Sandviç botları ve botlar blok önüne geçme (front-running) mantığıyla çalışır ve kolayca ayırt edilir. Piyasa değeri yönetim sistemindeki alım satımların tamamı normal işlemlerdir, bot olarak tanınmaz.

### S: Platform özel anahtarımı ele geçirir mi?

**C:** Kesinlikle hayır. Özel anahtarlarınız platformda saklanmaz; tüm işlemler ön uçta yürütülür, gönül rahatlığıyla kullanabilirsiniz.

### S: En fazla kaç cüzdan içe aktarabilirim?

**C:** İşlemlerin kararlı ve akıcı olması için tek seferde içe aktarılan cüzdan sayısının 100’ün altında olması önerilir.

### S: Ağa göre transfer ücreti (abonelerde yarıya iner)?

**C:** Transfer ücreti ağa göre değişir; sayfada yazan tutar geçerlidir.

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 BSAE
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### S: Abonelik olmayanlar için ağa göre ücretler?

**C:** Abonelik olmayanların ücreti ağa göre değişir; sayfada yazan tutar geçerlidir.

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 BSAE
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### S: Sık karşılaşılan hatalar neler?

* Gas var ama havuzdaki token yetersiz

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Havuzdaki token yeterli ama gas yetersiz

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Hem gas hem havuzdaki token yetersiz

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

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
