# Türkiye Hizmet Fiyat Endeksi (Usta Pazarı)

Türkiye'de ev ve işyeri hizmetleri için **tahmini fiyat aralıkları** ve **örnek işlerin medyan fiyatları**. Veri, [Usta Pazarı](https://ustapazari.com) fiyat hesaplama sayfalarının kullandığı veridir ve her ay güncellenir.

**Kapsam:** 67 hizmet kategorisi (nakliyat, boya badana, temizlik, elektrik, doğalgaz tesisatı, kombi bakımı, parke, fayans, tadilat ve diğerleri). Para birimi Türk lirası (TL).

## Dosyalar

| Dosya | İçerik |
|---|---|
| `veri/hizmet-fiyat-endeksi-2027-01.csv` | Ocak 2027 endeksi (CSV, UTF-8) — güncel |
| `veri/hizmet-fiyat-endeksi-2027-01.json` | Aynı veri (JSON) |
| `veri/hizmet-fiyat-endeksi-2026-12.csv` | Aralık 2026 endeksi (CSV) — arşiv |
| `veri/hizmet-fiyat-endeksi-2026-12.json` | Aralık 2026 (JSON) — arşiv |
| `veri/hizmet-fiyat-endeksi-2026-11.csv` | Kasım 2026 endeksi (CSV) — arşiv |
| `veri/hizmet-fiyat-endeksi-2026-11.json` | Kasım 2026 (JSON) — arşiv |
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

## Değişiklikler

- **Ocak 2027 (2027-01-01):** Yedi hizmet eklendi: Beyaz Eşya Servisi (çamaşır makinesi tamirinin tahmini aralığı 550–1.300 TL); Camcı & Cam Değişimi (eni 80 cm'ye kadar bir pencere ısıcamını değiştirmenin tahmini aralığı 3.000–4.500 TL); Elektrikli Araç Şarj Kurulumu (müstakil eve araç şarj cihazı kurdurmanın tahmini aralığı 5.000–15.000 TL); Mobilya Kurulum & Ufak Montaj (bir büyük mobilyayı kurdurmanın tahmini aralığı 1.500–2.500 TL); Moloz, Hafriyat & Eski Eşya Atma (30 çuvala kadar moloz attırmanın tahmini aralığı 3.000–5.000 TL); Tıkanıklık & Gider Açma (tuvalet tıkanıklığı açmanın tahmini aralığı 2.000–4.000 TL); Yerden Isıtma (80–120 m² eve yerden ısıtma döşetmenin tahmini aralığı 48.000–72.000 TL). Diğer 60 kategori Aralık ile aynı.
- **Aralık 2026 (2026-12-01):** Organizasyon & Davet (20–50 kişilik nişan, söz ya da kına organizasyonu: 6.000–15.000 TL) ve Su Arıtma Sistemleri (bir dairede içme suyu arıtma cihazı kurulumu: 5.600–8.000 TL) için tahmini aralık eklendi. Diğer 58 kategori Kasım ile aynı.

## Kullanım ve atıf

Veri [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) lisanslıdır. Atıf vererek her amaçla kullanabilir, paylaşabilir ve uyarlayabilirsin.

Atıf örneği:

> Kaynak: Usta Pazarı, Türkiye Hizmet Fiyat Endeksi, Ocak 2027 — https://ustapazari.com/fiyat-endeksi

Fiyatlar tahmindir, teklif değildir. Kesin fiyat işin ayrıntısına göre değişir; ustalardan ücretsiz teklif almak için [ustapazari.com](https://ustapazari.com).

---

## English summary

**Turkey Home Services Price Index** by Usta Pazarı: estimated price ranges and median winning-quote prices for 67 home and business service categories in Turkey (in TRY), updated monthly. Data: `veri/*.csv` and `veri/*.json`; methodology: `YONTEM.md`. License: CC BY 4.0. Attribution: "Usta Pazarı, Türkiye Hizmet Fiyat Endeksi — https://ustapazari.com".
