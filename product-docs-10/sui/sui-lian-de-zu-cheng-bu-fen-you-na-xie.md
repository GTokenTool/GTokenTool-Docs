---
description: "Sui ağını oluşturan bileşenler: blok zinciri, token, konsensüs ve ağlar."
---

# Sui ağının bileşenleri nelerdir

Sui, `swē` şeklinde telaffuz edilir ve Japoncada su elementini ifade eden kelimeden gelir; bu etki blok zincirinin adında, tokenlarında (SUI ve MIST) ve marka kimliğinde görülür. Bu rehberde Sui platformunun temel bileşenleri tanıtılır ve yeni başlayanların genel bir bakış kazanması amaçlanır.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Ana içerik

Bu dokümanda Sui’den söz ederken blok zinciri sistemini oluşturan tüm parçalar kastedilir: blok zincirinin kendisi, çeşitli ağlar (örneğin Mainnet), zincir üstü faaliyetler (işlemler ve nesneler), faaliyetleri doğrulayan dağıtık yapılar (doğrulayıcılar) ve işlemleri yürüten tam düğümler.

### Sui blok zinciri

Sui, kendi ağında yerel tokenı SUI ile işlemlerin tutarlılığını doğrulayan bir Layer 1 blok zinciridir. Ethereum (ETH) ve Bitcoin (BTC) de Layer 1’dir; Polygon (MATIC) gibi Layer 1 altyapısına dayanan ağlar Layer 2 olarak sınıflandırılır.

### SUI tokenı

Sui’nin yerel tokenı SUI’dir. Zincir üstü işlemler genellikle çok küçük miktarda SUI içerir; fiyatlandırmayı kolaylaştırmak için Sui MIST’i sunar: **1 SUI = 100,000,000 MIST**. İşlemlerin işlenmesi ve saklanması gas tüketir ve bu gas SUI (veya MIST) ile ödenir.

### Temsili hisse ispatı konsensüsü

Sui, işlemleri doğrulamak için temsili hisse ispatı (DPoS) kullanır. Doğrulayıcıların ana ağda belirli miktarda SUI bulundurması gerekir (kendi fonlarıyla veya Sui Vakfı ile iş birliği içinde); bu, ağ güvenliğine yönelik sorumluluklarını kanıtlar ve erken dönem blok zincirlerindeki gibi yüksek enerji tüketimini önler.

### Sui ağı

Sui’nin farklı amaçlara hizmet eden birden fazla ağı vardır:

* **Mainnet:** Üretim işlemlerini işleyen ağ; gerçek işlemler ve varlıklar ana ağ üzerinde gerçekleşir.
* **Testnet:** Kalite güvencesi için kullanılan aşamalı ağ; geliştiriciler kodlarını yayına almadan önce burada test eder.
* **Devnet:** En son özelliklerin denendiği, daha az kararlı geliştirme ağı.
* **Localnet:** Sui ağını yerel bilgisayarınızda çalıştırır; kontrollü ortamlarda geliştirme ve hata ayıklama için uygundur.

## Özet

* Sui bir Layer 1 blok zinciridir, yerel tokenı SUI’dir ve en küçük birimi MIST’tir (1 SUI = 100 milyon MIST).
* Zincir üstü işlemler için gas ödenmesi gerekir; test için Testnet / Devnet kullanın, gerçek varlıklar yalnızca Mainnet üzerinde bulunur.
* Token oluşturma, toplu transfer gibi gerçek işlemler için ilgili rehberlere bakın; bu sayfa yalnızca kavramları açıklar.

## Sıkça sorulan sorular

### S: SUI ile MIST arasındaki ilişki ne?

**C:** MIST, SUI’nin en küçük birimidir; 1 SUI 100,000,000 MIST’e eşittir.

### S: Test ağındaki SUI’nin değeri var mı?

**C:** Hayır. Testnet / Devnet üzerindeki SUI yalnızca test amaçlıdır ve ana ağda kullanılamaz.

### S: Yeni başlayanlar hangi ağı kullanmalı?

**C:** Gerçek işlemler için Mainnet kullanın; öğrenme ve test için Testnet veya Devnet tercih ederek ana ağda yanlış işlem yapmaktan kaçının.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarını görüntüle](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna git](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu herhangi bir zamanda, herhangi bir nedenle, tamamen kendi takdirine bağlı olarak ve önceden bildirimde bulunmaksızın değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya promosyon için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
