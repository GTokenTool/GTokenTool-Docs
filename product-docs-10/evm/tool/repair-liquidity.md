---
description: "Hedef toplam rezervi girin; sözleşme yalnızca farkı tamamlayıp V2 havuzunu hedefe getirir."
---

# Likidite onarımı: V2 havuzunu hedef rezerve getirme

**[Aracı aç](https://www.gtokentool.com/tr/tool/liquidity?chainId=56)** <!-- tool-cta -->

Likidite onarımında «ne kadar ekleyeceğim» değil, «havuzda sonunda ne kadar olacak» sorulur. Sözleşme zincir üstü rezervi okur, yalnızca «hedef − mevcut» farkını tamamlar ve karşılığında oluşan LP’yi mevcut cüzdana basar. Hedef, mevcut rezervden küçükse işlem doğrudan geri alınır.

## Önkoşullar

1. Likidite onarımı aracını açın: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56), üst çubuktan havuzun bulunduğu ağa geçin.
2. Token adresini hazırlayın ve havuzun fabrikasıyla diğer taraftaki para birimini belirleyin: `V2 fabrikası` için PancakeSwap V2 / FistSwap, `Para birimi` için BNB (yerel coin), USDT, USD1, BUSD, U, DOGE, FIST seçilebilir.
3. Cüzdanda **her iki taraftaki tokenları** (fark kadar) ve gas bulundurun. Yerel coin tarafı `msg.value` ile ödenir; token tarafı işlemden önce otomatik onaylanır ve onay tutarı bu seferki farka göre verilir.

## Adımlar

### 1. Fabrika ve para birimini seçin, token adresi ile hedef rezervi girin

Önce `V2 fabrikası` ve `Para birimi (havuzun diğer tarafı)` seçin, sonra «Token adresi (ERC-20)» alanına havuzdaki diğer tokenın adresini girin. Adresi girdikten sonra kutunun altında token adı, kısaltma ve ondalık basamak görünür; adresi yanlış kopyaladıysanız burada hemen fark edersiniz.

İki `Hedef rezerv` alanına havuzun **nihai toplamı** yazılır, bu sefer eklenecek miktar değil. Giriş kutusunun altındaki «Mevcut …» zincirdeki mevcut rezervdir. Doldurduktan sonra `Havuzu oku ve farkı hesapla`ya tıklayın; bu adımı yeniden tetiklemeniz gerekir, ancak o zaman aşağıdaki «Hesaplama detayı» yeni hedefe göre yenilenir.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Fabrika ve para birimini seçin, hedef toplam rezervi girin</p></figcaption></figure>

### 2. Hesaplama detayını kontrol edin

«Hesaplama detayı» farkı burada netleştirir: işlem çifti adresi, mevcut rezerv, hedef rezerv, bu sefer tamamlanması gereken miktar, tahmini kazanılacak LP ve fiyat (hedef oran mevcut oranla örtüştüğünde fiyat değişmez). Fark zincirdeki `calculateTokenAmount` sonucundan gelir; sayfa bunu yerel olarak bir kez daha hesaplayıp karşılaştırır, iki sonuç uyuşmazsa önce kontrol etmenizi, devam etmemenizi önerir.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Mevcut rezerv, hedef rezerv ve tamamlanacak miktar bir arada</p></figcaption></figure>

### 3. Likidite onarımını çalıştırın

«Yürüt» kartı önce iki taraftaki bakiyeyi listeler; bakiyesi yetmeyen satır kırmızı uyarıyla işaretlenir. `Likidite onarımını çalıştır`a tıklayın; adımlar sırayla ilerler: 1. adımda token onarım sözleşmesine onaylanır, diğer taraf da token ise 2. adımda o para birimi onaylanır ve son olarak likidite onarımı işlemi gönderilir. Yerel coin tarafı `msg.value` ile ödendiği için onay gerekmez.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>Bakiye yetmezse kırmızı görünür; düğmeye basıp başarısız olmayı beklemezsiniz</p></figcaption></figure>

## Sonuç ve önemli notlar

* Onarım başarılı olduğunda sayfa «Onarım başarılı» ifadesini ve işlem hash’ini gösterir, havuzu otomatik olarak yeniden okur; «Mevcut rezerv» değerini bir kez daha kontrol ettiğinizde yeni hedefi görürsünüz.
* `Tahmini kazanılacak LP` tahmini bir değerdir; gerçek miktar işlem ücreti kesintisinden etkilenir, işlem makbuzu ve LP bakiyesi esas alınır.
* Hedef, mevcut rezervden büyük olmalıdır, aksi hâlde sözleşme işlemi geri alır. Yalnızca havuzu kontrol etmek istiyorsanız hedefi doldurmadan doğrudan okuyabilirsiniz; bu durumda fark hesaplanmaz.
* İki tarafın oranı aynı fiyata göre girilmelidir; oranı kaydırmak fiyatı kendi elinizle kaydırmak demektir.
* Onarım sözleşmesinin dağıtılmadığı ağlarda «Bu ağda likidite onarım sözleşmesi dağıtılmamış» uyarısı çıkar; desteklenen bir ağa geçip işlemi tekrarlayın.

## Sıkça sorulan sorular (SSS)

### S: Hedef rezerv eklenecek miktar mı?

**C:** Hayır. Havuz onarıldıktan sonraki toplam tutardır; sayfa «hedef − mevcut» farkını kendisi hesaplar.

### S: Onarım havuz fiyatını değiştirir mi?

**C:** İki taraf aynı oranla tamamlandığı için fiyat esasen değişmez; hedef oran piyasa fiyatıyla örtüşmezse fiyatı bilerek kaydırmış olursunuz.

### S: Önce likiditeyi çekip yeniden mi eklemeliyim?

**C:** Hayır. Sözleşme yalnızca farkı tamamlar ve karşılık gelen LP’yi doğrudan size basar; çekip yeniden kurma gibi iki adıma gerek kalmaz.

### S: Düğme neden gri?

**C:** Havuz okunmadıysa, fark hesaplanmadıysa veya hedef rezerv mevcut rezervden küçükse düğme tıklanamaz. Hedefi düzelttikten sonra `Havuzu oku ve farkı hesapla`ya tekrar basın.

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
