<!-- Bu dosya real-app-lab/scripts/build_readme.py ile üretilir, elle düzenlemeyin. -->

[← Hafta 2](../README.md)

# Turo

<img src="cover.png" alt="Turo" width="260" />

**[Mobbin'de tüm akışlar ↗](https://mobbin.com/apps/turo-ios-b9d90dd9-bd92-4915-80f7-d5c7c34f133f/0196cee5-d93e-43d7-b3e1-1dd43bcb5ab9/flows)** · **Detaylı anlatım:** Yakında

- **Ne yapıyor:** Araç sahiplerinden günlük ya da aylık araç kiralatan pazar yeri.
- **Kimin için:** Seyahat eden ya da kısa süre araca ihtiyaç duyanlar; aracını kiraya verenler.
- **Ana döngü:** Ara → araç detayı → rezervasyon → doğrulama → teslim al.
- **Gelir modeli:** Kiralama işlemi üzerinden gelir (komisyon modeli tahmindir).

## Videodan notlar

- 2018'den 2026'ya karşılama ekranı çok daha profesyonel hale gelmiş.
- Bildirim izni doğrudan sorulmuyor: önce açıklama ekranı ve "Later" butonu.
- Araç detayı dolu dolu; devam butonu sabit, fiyat dökümü baştan görülebiliyor.
- Önce ödeme alınıyor, telefon ve ehliyet sonraki adımlara kalıyor. Bazı uygulamalar tersini yapıyor.
- Renk ve tasarım seti tutarlı. Araç kiralama için bitmiş ve güzel bir referans.

## Önemli akışlar

1. **[Önce ödeme, sonra doğrulama](https://mobbin.com/flows/695f8736-f48e-4331-a4ec-08c05b06f087)**: Ödeme tamamlanınca telefon ve ehliyet 'Next steps' listesine son tarihle yazılıyor.
   - _Teknik ders (çıkarım):_ Rezervasyonu durum makinesi olarak modelle; eksik adımları ve son tarihi sakla.
2. **[İzinden önce açıklama](https://mobbin.com/flows/236f42ef-04be-4dba-b1d0-59dd5862733f)**: Bildirim izni doğrudan istenmiyor; önce faydası anlatılıyor ve 'Later' seçeneği var.
   - _Teknik ders (çıkarım):_ Sistem izin penceresini yalnızca kullanıcı onay butonuna basınca aç.
3. **[Sabit devam butonu](https://mobbin.com/flows/d2f3cc52-03fb-4c27-be85-48d71c9e4ff0)**: Uzun detay sayfasında toplam fiyat ve Continue hep görünür.
   - _Teknik ders (çıkarım):_ Fiyat özetini sayfa içeriğinden bağımsız bir bileşen yap.
4. **[Fiyat dökümü](https://mobbin.com/flows/92054645-2c82-48ae-b5b5-825db57fa4da)**: Günlük fiyat ve vergiler baştan gösteriliyor; ileride sürpriz azalıyor.
   - _Teknik ders (çıkarım):_ Fiyatı sunucuda hesapla, teklifi bir süre sabitle.
5. **[Ehliyet ekleme](https://mobbin.com/flows/f91b3b95-162c-4f60-b0b5-5d1057357c2f)**: Tarama ya da elle giriş; standart iOS form bileşenleri.
   - _Teknik ders (çıkarım):_ Belge verisini ayrı ve şifreli sakla.

## AI Prompt: bu mimariyi kendi projene uyarla

Bloğu açın, sağ üstteki kopyala butonuna basın ve kullandığınız AI aracına yapıştırın. Mimari bir **çıkarımdır**, doğrulanmış bilgi değildir.

<details>
<summary><b>Prompt'u göster</b></summary>

````markdown
Aşağıda Turo benzeri bir uygulama için referans bir mimari var. Bu, uygulamanın ekran akışlarından yapılan bir TAHMİNDİR, gerçek altyapısı değildir. Kendi projeme uyarlamak istiyorum. Önce bana hedef platformumu, teknoloji yığınımı ve kapsamımı sor; sonra mimariyi eleştirel değerlendirip bana uygun bir plan çıkar. Marka, tasarım ve metinleri kopyalama.

---

# Turo — Teknik Mimari & Öğrenim / MVP Planı (tahmin)

- **Platform:** iOS
- **Kategori:** Travel & Transportation (Car Rental)
- **Mobbin URL:** https://mobbin.com/apps/turo-ios-b9d90dd9-bd92-4915-80f7-d5c7c34f133f/0196cee5-d93e-43d7-b3e1-1dd43bcb5ab9/flows
- **Analiz Tarihi:** 2026-12-08
- **Kaynak:** videoda açılan akışlar (tam flow indirmesi yapılmadı). Mimari ve gelir yorumları tahmindir.

---

## 1. Yüksek Seviye Sistem Mimarisi

```mermaid
flowchart LR
    App["Mobil istemci"] --> API["Pazar yeri API"]
    API --> Search["Araç arama, konum ve tarih"]
    API --> Booking["Rezervasyon durum makinesi"]
    Booking --> Pay["Ödeme sağlayıcı"]
    Booking --> Verify["Telefon ve ehliyet doğrulama"]
    Booking --> Notify["Push ve SMS"]
```

## 2. Veri Modeli

```mermaid
erDiagram
    USER ||--o{ BOOKING : makes
    CAR ||--o{ BOOKING : reserved_in
    BOOKING ||--o{ BOOKING_STEP : requires
    BOOKING ||--|| PRICE_QUOTE : priced_by
    BOOKING {
        uuid id PK
        string status
        timestamp pickup_at
        timestamp return_at
        timestamp steps_due_at
    }
    BOOKING_STEP {
        uuid id PK
        string type
        string status
    }
```

## 3. Kritik Akış: Rezervasyon ve sonraki adımlar

```mermaid
sequenceDiagram
    participant U as Kiracı
    participant A as Uygulama
    participant S as Sunucu
    participant P as Ödeme
    U->>A: Continue
    A->>S: Teklif iste
    S->>P: Ödeme al
    P-->>S: Başarılı
    S-->>A: Rezervasyon, eksik adımlar, son tarih
    U->>A: Telefon doğrula, ehliyet ekle
    A->>S: Adımları tamamla
    S-->>A: Rezervasyon onaylı
```

## 4. Teknik Dersler

1. Rezervasyon durumunu açıkça modelle: ödendi, adım bekliyor, onaylı, iptal.
2. Son tarih geçince otomatik iptal ve iade için zamanlanmış iş.
3. Ödeme çağrılarında idempotency anahtarı.
4. İzin isteklerinden önce kendi açıklama ekranın.
5. Para önce alınacaksa iade koşulu ve doğrulama başarısızlığı baştan tasarlanmalı.

## 5. 4 Haftalık MVP Planı

- **Hafta 1:** Araç listesi, arama, detay sayfası
- **Hafta 2:** Fiyat teklifi ve ödeme (test modu)
- **Hafta 3:** Doğrulama adımları ve durum makinesi
- **Hafta 4:** Bildirimler, iptal ve iade
````

</details>

> Bu çalışma Mobbin ya da incelenen uygulamaların sahipleriyle bağlantılı değildir. Markalar sahiplerine aittir. Yorumlar akışlara bakılarak yapılmıştır; teknik dersler çıkarımdır, uygulamaların gerçek altyapısını göstermez. Her uygulama için yalnızca tanıtım amaçlı tek bir kapak görseli kullanılır (kaynak: Mobbin). Mobbin linkleri üyelik isteyebilir.
