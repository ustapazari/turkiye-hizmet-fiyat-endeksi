# Türkiye Hizmet Fiyat Endeksi (Usta Pazarı)

Türkiye'de ev ve işyeri hizmetleri için **tahmini fiyat aralıkları** ve **örnek işlerin medyan fiyatları**. Veri, [Usta Pazarı](https://ustapazari.com) fiyat hesaplama sayfalarının kullandığı veridir ve her ay güncellenir.

**Kapsam:** 60 hizmet kategorisi (nakliyat, boya badana, temizlik, elektrik, doğalgaz tesisatı, kombi bakımı, parke, fayans, tadilat ve diğerleri). Para birimi Türk lirası (TL).

## Dosyalar

| Dosya | İçerik |
|---|---|
| `veri/hizmet-fiyat-endeksi-2026-11.csv` | Kasım 2026 endeksi (CSV, UTF-8) |
| `veri/hizmet-fiyat-endeksi-2026-11.json` | Aynı veri (JSON) |
| `YONTEM.md` | Verinin nasıl üretildiği, eşikler ve sınırlar |

## Sütunlar

| Sütun | Açıklama |
|---|---|
| `hizmet` | Hizmet kategorisinin adı |
| `hizmet_kodu` | Kategorinin kısa kodu (Usta Pazarı adresindeki ad) |
| `ornek_is` | Aralığın hangi örnek işe ait olduğu (ör. "2+1 bir evin tek seferlik genel temizliğinin") |
| `tahmini_min_tl`, `tahmini_max_tl` | Fiyat hesaplayıcısının o örnek iş için verdiği tahmini aralık |
| `ornek_is_medyan_tl` | Herkese açık yayımlanan örnek işlerde kazanan teklifin medyanı. Yalnız en az 15 örnek varsa yazılır. |
| `ornek_sayisi` | Medyanın dayandığı örnek iş sayısı |
| `ornek_donem_baslangic`, `ornek_donem_bitis` | Örnek işlerin tarih aralığı |
| `kaynak_sayfa` | Hizmetin Usta Pazarı fiyat hesaplama sayfası |

Tahmini aralık belirli bir örnek işe aittir. Medyan ise o kategorideki bütün örnek işlerden hesaplanır; kapsamları farklı olduğu için medyan aralığın dışında kalabilir. Ayrıntı `YONTEM.md` dosyasında.

## Kullanım ve atıf

Veri [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) lisanslıdır. Atıf vererek her amaçla kullanabilir, paylaşabilir ve uyarlayabilirsin.

Atıf örneği:

> Kaynak: Usta Pazarı, Türkiye Hizmet Fiyat Endeksi, Kasım 2026 — https://ustapazari.com/fiyat-endeksi

Fiyatlar tahmindir, teklif değildir. Kesin fiyat işin ayrıntısına göre değişir; ustalardan ücretsiz teklif almak için [ustapazari.com](https://ustapazari.com).

---

## English summary

**Turkey Home Services Price Index** by Usta Pazarı: estimated price ranges and median winning-quote prices for 60 home and business service categories in Turkey (in TRY), updated monthly. Data: `veri/*.csv` and `veri/*.json`; methodology: `YONTEM.md`. License: CC BY 4.0. Attribution: "Usta Pazarı, Türkiye Hizmet Fiyat Endeksi — https://ustapazari.com".
