<!-- Bu dosya real-app-lab/scripts/build_readme.py ile üretilir, elle düzenlemeyin. -->

[← Hafta 3](../README.md)

# Canva

<img src="cover.png" alt="Canva" width="260" />

**[Mobbin'de tüm akışlar ↗](https://mobbin.com/apps/canva-ios-19609d62-ba5a-47b4-8a0c-11ebd55972a7/7f4592b4-5eb4-4340-b42c-b47633f2085d/flows)** · **Detaylı anlatım:** [YouTube ↗](https://youtu.be/Dg1B-qeZXT8)

- **Ne yapıyor:** Tasarım, fotoğraf ve video düzenleme uygulaması: hazır şablonlar, mobil editör ve AI araçları.
- **Kimin için:** Sosyal medya içeriği ve hızlı tasarım üreten kullanıcılar ve ekipler.
- **Ana döngü:** Şablon seç → editörde düzenle → dışa aktar ya da paylaş.
- **Gelir modeli:** Canva Pro ve Business abonelikleri.

## Videodan notlar

- Canva eskiden beri kullandığım bir uygulama; şimdi sosyal medya ve yapay zeka üretimine yöneliyor.
- Editör mobilde zor bir component çünkü alan dar; Canva bu kısmı başarılı çözmüş.
- Şu an popüler uygulamaların çoğu editör; küçük uygulamalar da benzer mantığı kuruyor.
- Renk seti ve ikonlar göz yormuyor, koyu mod da güzel çalışılmış.

## Önemli akışlar

1. **[Mobil video editörü](https://mobbin.com/flows/1013ad3f-c332-4b70-815e-28e7aac4d46e)**: Dar ekranda tasarım üstte, zaman çizelgesi ve araçlar altta.
   - _Teknik ders (çıkarım):_ Editör durumunu tek modelde tut; araç çubuğu, tuval ve zaman çizelgesi aynı durumu okusun.
2. **[AI ile altyazı üretme](https://mobbin.com/flows/29ff1503-dfa1-4906-8280-121694b5b876)**: Stil seç, üret, ilerlemeyi gör; sonuç toast ile bildiriliyor.
   - _Teknik ders (çıkarım):_ Uzun süren üretimi iptal edilebilir bir arka plan işi olarak ele al.
3. **[Canva Pro paywall'u](https://mobbin.com/apps/canva-ios-19609d62-ba5a-47b4-8a0c-11ebd55972a7/7f4592b4-5eb4-4340-b42c-b47633f2085d/flows)**: Abonelik seçenekleri ana sayfadan birkaç dokunuşla açılıyor.
   - _Teknik ders (çıkarım):_ Abonelik hakkını sunucuda doğrula, istemcide sadece göster.

## AI Prompt: bu mimariyi kendi projene uyarla

Bloğu açın, sağ üstteki kopyala butonuna basın ve kullandığınız AI aracına yapıştırın. Mimari bir **çıkarımdır**, doğrulanmış bilgi değildir.

<details>
<summary><b>Prompt'u göster</b></summary>

````markdown
Aşağıda Canva benzeri bir uygulama için referans bir mimari var. Bu, uygulamanın ekran akışlarından yapılan bir TAHMİNDİR, gerçek altyapısı değildir. Kendi projeme uyarlamak istiyorum. Önce bana hedef platformumu, teknoloji yığınımı ve kapsamımı sor; sonra mimariyi eleştirel değerlendirip bana uygun bir plan çıkar. Marka, tasarım ve metinleri kopyalama.

---

# Canva — Teknik Mimari & Öğrenim / MVP Planı (tahmin)

- **Platform:** iOS
- **Kategori:** Photo & Video (Design)
- **Mobbin URL:** https://mobbin.com/apps/canva-ios-19609d62-ba5a-47b4-8a0c-11ebd55972a7/7f4592b4-5eb4-4340-b42c-b47633f2085d/flows
- **Analiz Tarihi:** 2026-12-22
- **Kaynak:** videoda açılan akışlar (tam flow indirmesi yapılmadı). Mimari ve gelir yorumları tahmindir.

---

## 1. Yüksek Seviye Sistem Mimarisi

```mermaid
flowchart LR
    App["iOS istemci"] --> API["Uygulama API"]
    App --> Editor["Yerel editör motoru"]
    API --> Assets["Şablon ve medya deposu"]
    API --> Jobs["İş kuyruğu"]
    Jobs --> AI["AI üretim servisleri"]
    Jobs --> Render["Render ve export"]
```

## 2. Veri Modeli

```mermaid
erDiagram
    USER ||--o{ DESIGN : owns
    DESIGN ||--o{ PAGE : contains
    PAGE ||--o{ ELEMENT : has
    DESIGN ||--o{ JOB : triggers
    ELEMENT {
        uuid id PK
        string type
        json transform
        int start_ms
    }
    JOB {
        uuid id PK
        string kind
        string status
        int progress
    }
```

## 3. Kritik Akış: AI altyazı üretimi

```mermaid
sequenceDiagram
    participant U as Kullanıcı
    participant A as Uygulama
    participant S as API
    participant J as AI işi
    U->>A: Stil seç ve üret
    A->>S: Altyazı işi başlat
    S->>J: Ses ve stil
    J-->>A: İlerleme
    J-->>A: Altyazı öğeleri
    A->>U: Tasarıma ekle ve bildir
```

## 4. Teknik Dersler

1. Editör değişikliklerini komut olarak sakla; geri al ve yinele bedavaya gelir.
2. Taslağı yerelde otomatik kaydet, sunucuya arkada eşitle.
3. Export'u arka planda çalıştır ve hata olursa kaldığı yerden sürdür.
4. Araç çubuğunu seçili öğeye göre değiştir, tüm araçları aynı anda gösterme.
5. Üretilen altyazıyı düzenlenebilir öğe olarak ekle, videoya gömme.

## 5. 4 Haftalık MVP Planı

- **Hafta 1:** Tuval, metin ve görsel öğeleri
- **Hafta 2:** Zaman çizelgesi, ses ekleme, geri al
- **Hafta 3:** Export ve şablon listesi
- **Hafta 4:** AI altyazı ve abonelik
````

</details>

> Bu çalışma Mobbin ya da incelenen uygulamaların sahipleriyle bağlantılı değildir. Markalar sahiplerine aittir. Yorumlar akışlara bakılarak yapılmıştır; teknik dersler çıkarımdır, uygulamaların gerçek altyapısını göstermez. Her uygulama için yalnızca tanıtım amaçlı tek bir kapak görseli kullanılır (kaynak: Mobbin). Mobbin linkleri üyelik isteyebilir.
