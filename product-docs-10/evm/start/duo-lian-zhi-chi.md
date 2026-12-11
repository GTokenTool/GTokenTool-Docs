---
description: "GTokenTool’un desteklediği 14 EVM ağı ve hangi özelliklerin zincirler arası kullanılabildiği."
---

# Çoklu zincir desteği

GTokenTool’un oluşturma sayfası ve araçlarının çoğu, sayfanın üst kısmındaki ağ değiştiriciyi izler: BNB Chain’de nasıl kullanılıyorsa Ethereum, Base, Arbitrum ve diğer ağlarda da aynı adımlar geçerlidir. Yalnızca belirli zincirlerde açık olan birkaç özelliği aşağıda ayrıca listeledik.

Token çıkarmanın ayrıntıları ve her adımın nasıl yapıldığı için [Standart token](../../chuang-jian-dai-bi/standard-token.md) sayfasına bakın.

## EVM ağları (14)

Ağı üst kısımdaki ağ menüsünden değiştirin; adres çubuğuna `?chainId=` ekleyerek de ilgili ağı doğrudan açabilirsiniz.

| Ağ | chainId | Açıklama |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20; token çıkarma ve araçların çoğu için ana ağ |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | Coinbase’in Ethereum L2 ağı |
| Arbitrum One | 42161 | Ethereum L2 |
| Polygon | 137 | EVM ağı |
| opBNB | 204 | BNB Chain’in L2 ağı |
| Core | 1116 | EVM uyumlu |
| X Layer (OKB zinciri) | 196 | OKX’in EVM ağı |
| Conflux eSpace | 1030 | Conflux’un EVM uyumlu alanı |
| ApeChain | 33139 | EVM ağı |
| Morph | 2818 | EVM ağı |
| ARC | 5042 | EVM ağı |
| Robinhood | 4663 | EVM ağı |
| BNB Chain Testnet | 97 | Test ağı; buradaki tokenlerin gerçek değeri yoktur |

Ortak ağ ücreti (gas) her zincirin kendi yerel coin’iyle ödenir; platformun dağıtım ücreti ağa ve token türüne göre değişir (standart token: BSC 0.05 BNB, ETH/Base/ARB 0.02 ETH, Core 1 CORE, X Layer 0.2 OKB, Conflux 200 CFX). Diğer durumlarda oluşturma sayfasında gösterilen tutar geçerlidir.

## Hangi özellikler çoklu zinciri destekliyor

Üst kısımdaki ağ değiştiriciyi izleyen, ağ değiştirdikten sonra doğrudan kullanılabilen özellikler:

* Token çıkarma ve token yönetimi (7 token türü)
* Havuz oluşturma ve likidite: V2 likidite ekleme/çekme, likidite oluşturup satın alma
* Toplu araçlar: toplu gönderim, çoktan çoğa transfer, toplu NFT, token sahibi adresi ekleme, toplu bakiye kontrolü, toplu toplama
* Kilitleme: token kilidi, LP kilidi, kilit kayıtları
* Cüzdan araçları: toplu cüzdan oluşturma, vanity cüzdan, bakiye sorgulama, gizli transfer, varlık taşıma
* Zincir üstü araçlar: yetki yönetimi, sözleşme vanity adresi, toplu çağrı, yazıt (inscription), token snapshot’ı, görsel yükleme
* Resmi site, IDO, NFT, madencilik, yeni liste alımları

## Yalnızca BNB Chain’de açık özellikler

* **V3 stabil havuz**: yalnızca BNB Chain ana ağı ve test ağı.
* **İç piyasa ve paketleme**: FOUR / Flap üzerinde oluşturma, paket alım ve tek tıkla satış, yalnızca BNB Chain ana ağı.
* **Piyasa değeri botu, copy trading**: botlar ağ menüsünü izler ve her zincirde çalışır; **piyasa değeri aboneliği** yalnızca BNB Chain’de açılabilir, açıldıktan sonra tüm zincirlerde geçerlidir.

Yanlış ağ seçili olsa da sayfayı görüntüleyebilirsiniz, ancak işlemler devre dışı kalır veya ağ değiştirmeniz istenir.

## Sıkça sorulan sorular

### S: Bazı özellikler başka bir ağa geçince neden çalışmıyor?

**C:** V3 stabil havuz ile iç piyasa ve paketleme yalnızca BNB Chain’de açıktır; piyasa değeri aboneliğinin de BNB Chain’de açılması gerekir. Kalan özellikler ağ değişimini izler.

### S: Ağ değiştikten sonra ücretler aynı mı kalıyor?

**C:** Hayır. Platformün dağıtım ücreti ağa ve token türüne göre değişir, zincir üstü gas da her ağda farklıdır. Sayfada ve cüzdan onay ekranında gösterilen tutarlar geçerlidir.
