---
description: "Solana’daki yaygın zincir üstü adres türlerini anlayın; mint, ATA, havuz ve işlem imzalarını tarayıcı/araçlarla doğrulayın."
hidden: true
---

# Solana zincir üstü adres aracı eşleme rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/walletAssistant)** <!-- tool-cta -->

Solana’da token çıkarma, havuz açma ve kilit oluşturma işlemleri yaparken çeşitli "adres"lerle karşılaşırsınız: cüzdan adresi, token mint, ilişkili token hesabı (ATA), likidite havuzu, Market ID, işlem imzası vb. Bu eşlemeleri netleştirmek, yanlış hesaba transfer ve yanlış havuz arama gibi sorunları azaltır.

## Video rehberi

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Önkoşullar

1. Tarayıcıda [Solscan](https://solscan.io) veya [Solana Explorer](https://explorer.solana.com) açın.
2. Doğrulamak istediğiniz metni hazırlayın (GTokenTool’un başarı penceresinden veya cüzdan işlemlerinden kopyalayın).
3. Ağ olarak **Mainnet** seçin.

## Adımlar

### 1. Yaygın adres türlerini ayırt edin

| Tür                | Nedir                                | Tipik kullanım                                    |
| ------------------ | ------------------------------------ | ------------------------------------------------- |
| Cüzdan adresi      | Kullanıcı hesabı                     | Ödeme alma, DApp’e bağlanma                       |
| Mint               | Tokenin "sözleşme" kimliği           | Token çıkarma sonucu, havuz açarken token seçimi  |
| ATA                | Bir cüzdan altındaki belirli mint hesabı | Pozisyon tutma, kira geri alma                |
| Havuz / AMM ID     | Likidite havuzu hesabı               | İşlem, havuz kaldırma, yakma                      |
| OpenBook Market ID | Emir defteri marketi (hâlâ görünüyorsa) | Eski resmi AMM; GTokenTool AMM V4’te havuz açarken genellikle otomatik oluşturulur |
| İşlem imzası (signature) | Bir işlemin ID’si              | Tarayıcıda detay sorgulama                        |

### 2. Blok gezgininde yapıştırıp sorgulayın

Adresi veya imzayı Solscan arama kutusuna yapıştırın:

* Mint sayfasında arz, yetkiler ve sahipleri görebilirsiniz.
* İşlem sayfasında talimat listesini ve iç hesapları görebilirsiniz (yeni oluşturulan market veya havuz hesapları genellikle burada bulunur).
* Hesap sayfasında token bakiyesini ve owner bilgisini görebilirsiniz.

### 3. GTokenTool sayfasıyla karşılaştırın

* Token çıkarma başarılı → **mint** adresini kaydedin.
* CreatePool başarılı → **havuz adresi / LP** bilgisini kaydedin (işlem detayında Market hesabı görünüyorsa onu da kaydedebilirsiniz).
* Kilit oluşturma → kilit hesabını kilit yönetimi ve işlem detaylarında doğrulayın.
* Kira geri alma, taşıma gibi araçlar **ATA / token hesapları** üzerinde çalışır; mint’in kendisi üzerinde değil.

### 4. Yerel cüzdan asistanı (isteğe bağlı)

[Yerel cüzdan asistanını](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant) kullanıyorsanız şifrelenmiş özel anahtarları yalnızca güvendiğiniz cihazda saklayın; birden fazla araçtan çağırmayı kolaylaştırır, ancak yine de kendi yedeğinizi almanız gerekir.

## Sonuç ve önemli notlar

* Solana adresleri Base58 ile kodlanır ve uzunlukları çoğunlukla 32–44 karakter aralığındadır; **tek karakter değişse bile adres "geçerli" görünebilir ama kurtarılamaz**, transferden önce mutlaka tamamını doğrulayın. Ayrıntılar için [adres kullanımında dikkat edilecekler](../solana-basic-knowledge/precautions-for-using-solana-addresses.md) sayfasına bakın.
* "Havuz adresine" gelişigüzel token göndererek bakiye yüklemeyin; havuz açma işlemi resmi aracın havuz açma talimatıyla yapılmalıdır.

## Sıkça sorulan sorular

### S: Videodaki girişler neden şu ankiyle aynı değil?

**C:** Ürün yenilendikçe bazı araçlar birleştirildi (örneğin havuz oluşturma CreatePool altında toplandı). Güncel URL’ler ve bu sayfadaki tablo esas alınmalı, video kavramsal referans olarak görülmelidir.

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
