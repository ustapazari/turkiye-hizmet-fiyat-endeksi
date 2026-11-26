# Yöntem

## İki ayrı sayı
Her satırda iki farklı kaynaktan gelen iki sayı vardır; birbirine karıştırılmamalıdır.

1. **Tahmini aralık** (`tahmini_min_tl` – `tahmini_max_tl`)
   - Usta Pazarı fiyat hesaplayıcısının, `ornek_is` sütununda yazan örnek iş için varsayılan seçimlerle verdiği aralıktır.
   - Başlangıç aralıkları herkese açık piyasa verisinden türetilir: Türkiye'deki büyük bir çevrimiçi hizmet platformunda herkese açık yayımlanan örnek talepler ve kazanan teklifler analiz edilir.
   - Kişi bilgisi kullanılmaz.
2. **Örnek iş medyanı** (`ornek_is_medyan_tl`)
   - Aynı herkese açık örnek işlerde kazanan tekliflerin medyanıdır.
   - Yalnız en az 15 örnek iş varsa yazılır; daha az örnekli satırlarda boş bırakılır.
   - Medyan kategorinin bütün işlerinden hesaplanır; örnek işin kapsamı farklı olduğu için tahmini aralığın dışında kalabilir.

## Sınırlar
- **Tahmin, teklif değil:** Fiyatlar tahmindir. Kesin fiyatı işin ayrıntısı (metrekare, kat, malzeme, aciliyet, şehir) belirler.
- **Şehir ayrımı yok:** Bu dosyada şehir kırılımı yoktur; Türkiye genelini yansıtır.
- **Düşük örnek:** Az örnekli kategoriler daha belirsizdir. `ornek_sayisi` sütununa bak.
- **Eşik altı boş:** Yeterli veri olmayan hiçbir sayı ya da tahmin yazılmaz.

## Güncelleme
Endeks her ay yeni dosya olarak eklenir (`hizmet-fiyat-endeksi-YYYY-AA.csv`). Eski aylar silinmez; zaman içindeki değişim karşılaştırılabilir.

Platformdaki usta sayısı ve tamamlanan iş verisi nasıl hesaplanıyor: https://ustapazari.com/fiyat-hesaplama/nasil-hesaplaniyor
