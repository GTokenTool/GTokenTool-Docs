---
description: "Birden fazla cüzdandaki BNB veya BEP20 tokenını tek tıkla belirlediğiniz ana adreste toplayın; varlıkları tek noktadan yönetin."
---

# Toplu toplama

**GTokenTool**’un **toplu toplama aracı**, birden fazla cüzdandaki varlığı tek tıkla hızlıca bir araya getirmek için tasarlanmış güçlü bir fon birleştirme aracıdır. **Belirli bir varlığa odaklı toplama, birden fazla adresin özel anahtarını içe aktarma ve tam otomatik çalışma** özelliklerini sunar; dağınık varlıkları anında tek yerde toplar. Fon yönetimini basitleştirmesi, birleştirme verimliliğini ciddi ölçüde artırması ve kullanım eşiğinin çok düşük olması en büyük avantajıdır. Çok sayıda küçük hesapla çalışan **Web3 yatırımcıları, airdrop uzmanları ve varlık yönetimi ekipleri** için idealdir; cüzdan matrisini düzenlemek ve fonları verimli şekilde geri toplamak isteyenler için vazgeçilmez bir araçtır.

## Video rehberi

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Önkoşullar

* Toplanacak kaynak cüzdanların özel anahtarlarını hazırlayın, her satıra bir tane.
* Alıcı adresi ve toplanacak varlığı belirleyin.
* Her kaynak cüzdanda gas için az miktarda yerel coin bırakın.

## Adımlar

### 1. Toplama ayarlarını girin

[Toplu toplama](https://gtokentool.com/collection?chainId=56) sayfasını açın. Token adresini boş bırakırsanız yerel coin toplanır. «Toplanacak adres» alanına hedef adresi, «Her cüzdandan ne kadar» alanına tutar yazın; bu alanı boş bırakırsanız gas payı ayrıldıktan sonra kalan tutarın tamamı aktarılır.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Token adresi, toplama hedefi ve cüzdan başına tutar</p></figcaption></figure>

### 2. Kaynak cüzdanları içe aktarın

Her cüzdanın özel anahtarını bir satıra yazın veya virgül/boşlukla ayırın. Özel anahtarlar yalnızca yerel imzalama için sayfa belleğinde tutulur; yüklenmez, diske yazılmaz. İçe aktardıktan sonra tanınan cüzdanlar ve bakiyeler listelenir.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>İçe aktarma sonrası tanınan cüzdanlar ve bakiyeler</p></figcaption></figure>

### 3. Toplamayı başlatın ve cüzdanda onaylayın

Hedef adresi ve cüzdan sayısını kontrol edip «Toplamayı başlat»a tıklayın. Her cüzdan gas ücretini kendi öder; bakiyesi yetmeyenler atlanır ve nedeni belirtilir.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Kontrol ettikten sonra toplamayı başlatın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Araç, birden fazla kaynak cüzdandaki varlığı tek bir alıcı adreste toplar.
* Özel anahtarlar yalnızca yerel olarak imzalanır; toplama için ayırdığınız küçük hesapları kullanın, uzun vadeli varlık cüzdanlarınızı kullanmayın.
* Toplamadan önce küçük tutarla deneme yapın; varlığın ve adresin doğru olduğunu doğrulayın.

## Sıkça sorulan sorular (SSS)

### S: Toplu toplama hangi varlıkları destekliyor?

**C:** BSC ağındaki BNB ile her türlü BEP20 standardındaki tokenı toplayabilirsiniz; tek seferde yalnızca bir varlık türü seçilebilir.

### S: Adres yanlış girilirse varlık geri alınabilir mi?

**C:** Zincir üstü işlemler geri alınamaz; adres zincire gönderildikten sonra iptal edilemez veya değiştirilemez. Kullanmadan önce alıcı adresi mutlaka dikkatle kontrol edin.

### S: İşlem ücreti ne kadar?

**C:** EVM sitelerinde (BNB Chain, Ethereum, Base vb.) toplu toplama için şu an platform hizmet ücreti alınmıyor; yalnızca her cüzdanın zincir üstü gas ücretini ödersiniz. Bu yüzden her cüzdanda biraz yerel coin bırakın, aksi hâlde işlem başarısız olur. Solana, TON, Sui ve Tron sitelerinde toplama kendi standart tarifelerine göre ücretlendirilir; [Hizmet ücretleri](../fu-wu-fei-yong.md) sayfasına bakın.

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

