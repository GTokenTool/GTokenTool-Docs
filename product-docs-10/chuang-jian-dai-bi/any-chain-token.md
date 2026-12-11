---
description: "Herhangi bir EVM zincirinde token oluşturma: bytecode doğrudan cüzdan tarafından dağıtılır; ana sitede yer almayan yeni ve az bilinen zincirler için uygundur."
---

# Herhangi bir zincirde token oluşturma

Ana sitenin oluşturma sayfası yalnızca yaygın ağları kapsar. Hedef zincir ana sitenin listesinde yoksa [token.gtokentool.com](https://token.gtokentool.com/) adresini kullanın: platform sözleşmesi devreye girmez, bytecode doğrudan cüzdanınıza teslim edilir ve cüzdanınızın geçiş yapabildiği her EVM zinciri çalışır.

## Ana sitenin oluşturma sayfasından farkı

| | Herhangi bir zincirde token oluşturma | Ana sitenin oluşturma sayfası |
| --- | --- | --- |
| Desteklenen ağlar | Cüzdanın geçiş yapabildiği her EVM zinciri | Ana sitenin entegre ettiği yaygın zincirler |
| Token modu | Standart token, yalnızca işlem vergili token | 7 token türü |
| Dağıtım yöntemi | Bytecode doğrudan cüzdan tarafından dağıtılır | Platform sayfasından dağıtım |
| Kimler için | Yeni zincirler, az bilinen zincirler, test ağları | Yaygın zincirlerdeki standart projeler |

## Önkoşullar

1. Bir EVM cüzdanı ve cüzdanda hedef ağın RPC ile chainId bilgilerinin eklenmiş olması.
2. Hedef ağın yerel coin’i; dağıtım ücretini ve zincir üstü gas’ı ödemek için. Sayfanın üst kısmındaki FEE, bu dağıtımın ücretini gösterir ve cüzdan bağlandıktan sonra görünür.
3. Token bilgileri: ad, sembol, ondalık basamak (varsayılan 18), toplam arz ve yönetici adresi.

## Adımlar

### 1. Sayfayı açın ve cüzdanı bağlayın

[token.gtokentool.com](https://token.gtokentool.com/) adresini açın, sağ üstteki «Cüzdanı bağla»ya tıklayın ve cüzdanda dağıtım yapacağınız ağa geçin. Sayfanın üst kısmındaki «Geçerli ağ», cüzdanın bulunduğu ağı gösterir.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Cüzdan bağlandıktan sonra üst kısımda adres, FEE ve geçerli ağ oluşturma alanının üzerinde görünür</p></figcaption></figure>


### 2. Token modunu seçin

- **Standart token**: yalnızca ad, sembol, ondalık basamak, toplam arz ve sahip bilgisi vardır, sözleşme temizdir.
- **Yalnızca işlem vergili token**: standart tokena pazarlama vergisi, yakma vergisi ve pazarlama cüzdanı eklenir.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>«Yalnızca işlem vergili token» seçildiğinde pazarlama vergisi, yakma vergisi ve pazarlama cüzdanı alanları açılır</p></figcaption></figure>


### 3. Token bilgilerini doldurun

Sırasıyla token adını, sembolünü, ondalık basamağını, toplam arzı ve yönetici adresini girin. Yalnızca işlem vergili tokenı seçtiyseniz pazarlama vergisini, yakma vergisini ve vergileri alacak pazarlama cüzdanını da doldurun.

«Açık kaynak parametreleri» varsayılan olarak kapalıdır; birlikte ayarlamak isterseniz açıp doldurun.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Token adını, sembolünü, ondalık basamağını, toplam arzı ve yönetici adresini doldurun</p></figcaption></figure>


### 4. Ücreti kontrol edin ve dağıtın

Sayfa, FEE alanında bu dağıtımın ücretini gösterir; zincir üstü gas ayrıca ödenir. Bilgileri doğruladıktan sonra «Token oluştur»a tıklayın, cüzdan penceresinde ağı ve tutarı kontrol edip işlemi onaylayın.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Dağıtımdan sonra «Token araçları» bölümünden sözleşme sahipliğinden vazgeçebilirsiniz</p></figcaption></figure>


## Dağıtım tamamlandıktan sonra

1. Sözleşme adresini kopyalayın ve hedef ağın blok gezgininde token adını ve toplam arzı doğrulayın.
2. Cüzdanda elle «Token içe aktar» seçeneğini kullanın; sözleşme adresini yapıştırdığınızda bakiye görünür.
3. Fiyat takip araçlarında simgenin görünmesi için [Tokena nasıl logo eklenir](../dai-bi-zen-me-shang-tou-xiang-logo.md) sayfasındaki adımlarla bilgi gönderin.
4. Sayfanın alt kısmındaki «Token araçları» bölümüne token adresini girerek bu sözleşmenin sahipliğinden vazgeçebilirsiniz.
5. Alım satım yapmak için önce likidite oluşturun; bkz. [Likidite ve havuz oluşturma](../evm/liquidity/README.md).

## Sonuç ve önemli notlar

* Sayfa işlemi verdikten sonra hedef ağın blok gezgininde sözleşme adresini görüyorsanız dağıtım tamamlanmıştır.
* FEE platformun dağıtım ücretidir; zincir üstü gas’ı ağ ayrıca alır. Farklı zincirlerdeki FEE için sayfada gösterilen tutar geçerlidir.
* Ad, sembol, ondalık basamak ve toplam arz sözleşmeye yazıldıktan sonra değiştirilemez.
* Sahiplikten vazgeçme geri alınamaz; artık değişiklik yapmayacağınızdan emin olduktan sonra uygulayın.
* Token çıkarmak yalnızca ilk adımdır; alım satımdan önce ayrıca havuz oluşturup likidite eklemeniz gerekir.

## Sıkça sorulan sorular

### S: Hangi zincirler kullanılabilir?

Cüzdanınıza ekleyip geçiş yapabildiğiniz tüm EVM ağları; ana sitenin entegre etmediği yeni ve az bilinen zincirler dahil. EVM dışı zincirler (Solana, TON, Sui, Tron) bu sayfada yer almaz, kendi sitelerini kullanın.

### S: Ana sitenin oluşturma sayfasından farkı ne?

Ana site entegre edilmiş ağlara ve 7 token türüne göre düzenlenmiştir ve dağıtım platform sayfasından yapılır. Herhangi bir zincir sayfasında yalnızca standart token ile yalnızca işlem vergili token modları vardır; bytecode doğrudan cüzdan tarafından dağıtıldığı için yeni zincirler için daha uygundur.

### S: Ücret ne kadar?

Sayfanın FEE alanında bu dağıtımın ücreti görünür; cüzdan bağlandıktan sonraki tutar geçerlidir. Zincir üstü gas’ı ağ ayrıca alır ve ek olarak hesaplanır.

### S: Dağıtımdan sonra adı veya toplam arzı değiştirebilir miyim?

Hayır. Ad, sembol, ondalık basamak ve toplam arz sözleşmeye yazıldıktan sonra değiştirilemez; göndermeden önce kontrol edin.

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
