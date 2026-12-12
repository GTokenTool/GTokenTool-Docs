---
description: "Solana’da token çıkarma ve havuz açmaya başlayanların önce netleştirmesi gereken havuz türleri, yetkiler, iç piyasa ve tek tıkla token oluşturma farkları."
---

# Solana’ya yeni başlayanlar için temel bilgiler

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Solana’da token ve likidite işlemlerine başlamadan önce havuz türlerini, yetkilerin ne anlama geldiğini ve "iç piyasa" ile "tek tıkla token oluşturma" arasındaki farkı ayırt etmek, pek çok sorundan kaçınmanızı sağlar.

## Önkoşullar

1. Kurulu bir cüzdan ([Phantom kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Cüzdanda ağ ücreti ve araç hizmet ücretleri için az miktarda SOL.
3. Neyi yapacağınızın net olması: standart token çıkarma + kendi havuzunuzu açma mı, yoksa Pump gibi iç piyasa akışları mı.

## Temel noktalar

### Yaygın havuz türleri (Raydium bağlamında)

* **AMM / AMM V4 (sıkça V2 standart havuz olarak anılır)**: OpenBook marketiyle ilişkilidir; GTokenTool CreatePool’da AMM V4 seçildiğinde market otomatik oluşturulabilir. Geleneksel yol Token-2022 desteğinde zayıftır.
* **CPMM**: daha yeni sabit çarpım havuzu; genellikle kendi OpenBook marketinizi oluşturmanız **gerekmez**, Token-2022 için daha uygundur.
* **CLMM**: yoğunlaştırılmış likidite (Uniswap V3 yaklaşımına benzer); fiyat aralığı belirlenebilir, parametreleri daha karmaşıktır ve daha "stabil" piyasa yapma aralıkları kurulabilir.

GTokenTool’da bu girişlerin tümü [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) sayfasındadır.

### Yetkiler ne işe yarar

* **Güncelleme yetkisinden vazgeçme**: artık ad, logo gibi meta verileri değiştiremezsiniz.
* **Dondurma yetkisinden vazgeçme**: artık sahiplerin token hesaplarını donduramazsınız; birçok DEX havuz oluştururken dondurma yetkisinden vazgeçilmiş olmasını şart koşar.
* **Basım (mint) yetkisinden vazgeçme**: artık yeni token basamazsınız, toplam arz sabit kalır.

Vazgeçtikten sonra genellikle **geri alınamaz**; token çıkarmadan önce planınızı yapın.

### İç piyasa ile tek tıkla token oluşturma

| Tür                          | Likidite havuzu                                                                         | Tokenin sahipliği                    | Kontrol düzeyi                |
| ---------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------ | ----------------------------- |
| İç piyasa token çıkarma (Pump gibi) | Genellikle protokol eğrisi/iç piyasa mekanizması yönetir                            | Proje ekibi dolaşımdaki arzın tamamına başlangıçta sahip olmayabilir | Mekanizma kısıtları fazla     |
| Tek tıkla token oluşturma (SPL)     | Kendiniz [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) yapmalısınız | Tokenler genellikle önce sizin cüzdanınıza gelir | Yetkiler ve havuz açma daha serbest |

### Havuz açarken toplam arzın tamamını koymak zorunlu mu?

Hayır. İlk likidite toplam arzın bir kısmı olabilir; ne kadar ayıracağınıza siz karar verirsiniz (cüzdan bakiyesini ve toplam arz sınırını aşmayın).

### Havuz sıfıra kadar satın alınabilir mi?

Sabit çarpım formülünde havuzdaki token miktarı alımlarla azalır ve fiyat yükselir; teorik olarak sıfıra yaklaşır ama "tamamen tükenmez". Havuz adresine **doğrudan** token göndererek bakiye yüklemeyin; hatalı transfer kayba yol açabilir.

### Başkalarının alım parası kimin cüzdanına gider?

Alım tutarları **havuz rezervine** girer, otomatik olarak proje ekibinin adresine geçmez. Proje ekibi likidite üzerinden nakde çıkmak istiyorsa kurallara uygun şekilde [likidite kaldırmalıdır](../liquidity-management/remove-liquidity.md) (LP’nin bulunması ve yakılmamış/kilitlenmemiş olması koşuluyla).

## Sıkça sorulan sorular

### S: Havuzdan çekimi engellemek için ne yapabilirim?

**C:** [Likiditeyi yakabilir](../liquidity-management/burn-liquidity.md) veya [LP’yi kilitleyebilirsiniz](../lock/create-lock.md). İkisi farklı anlamlara gelir: yakma hakkı kalıcı olarak bırakmaktır, kilitleme ise süre dolmadan dokunamamaktır.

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
