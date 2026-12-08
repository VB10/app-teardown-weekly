<!-- Bu dosya real-app-lab/scripts/build_readme.py ile üretilir, elle düzenlemeyin. -->

[← Hafta 2](../README.md)

# Dimensional

<img src="cover.png" alt="Dimensional" width="260" />

**[Mobbin'de tüm akışlar ↗](https://mobbin.com/apps/dimensional-ios-97c23242-a858-46e6-b882-d6c0095dd609/4ce2b623-5dc5-4a43-bb95-e83a276de211/flows)** · **Detaylı anlatım:** Yakında

- **Ne yapıyor:** Kişilik testlerini tek bir sosyal platformda birleştiren uygulama.
- **Kimin için:** Kendini tanımak ve sonuçlarını arkadaşlarıyla karşılaştırmak isteyenler.
- **Ana döngü:** Test çöz → sonucu gör → karşılaştır / paylaş → davet et → yeni içerik açılsın.
- **Gelir modeli:** Dimensional Plus aboneliği.

## Videodan notlar

- Kişilik testi ve astroloji tarzı başlıklar popüler, çok indirilen uygulamalar.
- İlk bakışta biraz karışık gelebilir; kendine özgü bir tema ve yapı kurulmuş.
- Testler sonunda sonuç çıkarılıyor, diğer kullanıcılarla karşılaştırma ve paylaşım var.
- Davet ödülleri ve seviyelerle oyunlaştırma kullanıcıyı içeride tutmak için güzel kullanılmış.
- Hiç bilmediğin bir alanda bile akışları yapay zekaya analiz ettirip ürün fikri çıkarabilirsin.

## Önemli akışlar

1. **[Davet ödül seviyeleri](https://mobbin.com/flows/dae1f6aa-2e8d-4b32-896e-739511c612f1)**: Davet ettikçe seviye açılıyor; kullanıcıyı içeride tutan oyunlaştırma.
   - _Teknik ders (çıkarım):_ Daveti sunucuda doğrula; ödülü kayıt tamamlanınca ver.
2. **[Test çözme](https://mobbin.com/flows/7c88cade-4a63-45c9-b9df-3dc25aab9a52)**: Adım adım ölçek soruları ve sonunda diğer kullanıcılarla karşılaştırma.
   - _Teknik ders (çıkarım):_ Soruları ve puanlama kurallarını sürümlenebilir veri olarak tut.
3. **[İçeriği puanlama ve paylaşma](https://mobbin.com/flows/adeaabe6-33ec-4217-8061-a3279746a1d8)**: Sonuç grafiği paylaşılabiliyor ve içerik puanlanıyor.
   - _Teknik ders (çıkarım):_ Puanı içerik kalitesini iyileştirmek için sinyal olarak sakla.
4. **[Sana özel ana sayfa](https://mobbin.com/flows/1349742a-ccb1-4487-89a5-ab7e182ecc41)**: Devam edilecek testler ve son sonuçlar tek yerde.
   - _Teknik ders (çıkarım):_ Ana sayfayı sunucudan gelen kart listesiyle kur.

## AI Prompt: bu mimariyi kendi projene uyarla

Bloğu açın, sağ üstteki kopyala butonuna basın ve kullandığınız AI aracına yapıştırın. Mimari bir **çıkarımdır**, doğrulanmış bilgi değildir.

<details>
<summary><b>Prompt'u göster</b></summary>

````markdown
Aşağıda Dimensional benzeri bir uygulama için referans bir mimari var. Bu, uygulamanın ekran akışlarından yapılan bir TAHMİNDİR, gerçek altyapısı değildir. Kendi projeme uyarlamak istiyorum. Önce bana hedef platformumu, teknoloji yığınımı ve kapsamımı sor; sonra mimariyi eleştirel değerlendirip bana uygun bir plan çıkar. Marka, tasarım ve metinleri kopyalama.

---

# Dimensional — Teknik Mimari & Öğrenim / MVP Planı (tahmin)

- **Platform:** iOS
- **Kategori:** Lifestyle, Health & Fitness (Personality Tests)
- **Mobbin URL:** https://mobbin.com/apps/dimensional-ios-97c23242-a858-46e6-b882-d6c0095dd609/4ce2b623-5dc5-4a43-bb95-e83a276de211/flows
- **Analiz Tarihi:** 2026-12-08
- **Kaynak:** videoda açılan akışlar (tam flow indirmesi yapılmadı). Mimari ve gelir yorumları tahmindir.

---

## 1. Yüksek Seviye Sistem Mimarisi

```mermaid
flowchart LR
    App["iOS istemci"] --> API["Uygulama API"]
    API --> Content["Test içeriği, sürümlü"]
    API --> Score["Puanlama servisi"]
    API --> Social["Arkadaş, paylaşım, davet"]
    API --> IAP["Abonelik doğrulama"]
```

## 2. Veri Modeli

```mermaid
erDiagram
    USER ||--o{ ATTEMPT : takes
    TEST ||--o{ ATTEMPT : produces
    ATTEMPT ||--o{ TRAIT_SCORE : results
    USER ||--o{ INVITE : sends
    INVITE ||--o| REWARD : unlocks
    INVITE {
        uuid id PK
        string code
        string status
    }
    REWARD {
        uuid id PK
        int level
        string content_key
    }
```

## 3. Kritik Akış: Davetten ödüle

```mermaid
sequenceDiagram
    participant U as Davet eden
    participant S as Sunucu
    participant F as Arkadaş
    U->>S: Davet linki iste
    S-->>U: Kodlu link
    U->>F: Linki paylaş
    F->>S: Kodla kayıt ol
    S->>S: Daveti doğrula, seviyeyi artır
    S-->>U: Yeni ödül bildirimi
```

## 4. Teknik Dersler

1. Davet ve ödül mantığı sunucuda olmalı; istemciye güvenme.
2. Testleri kod yerine veri olarak tanımla, yeni test için güncelleme gerekmesin.
3. Kişilik verisi hassastır; paylaşımı varsayılan olarak kapalı düşün.
4. Paylaşım görselini cihazda üret.
5. Seviye ilerlemesini tek bir kaynaktan hesapla, ekranlarda kopyalama.

## 5. 4 Haftalık MVP Planı

- **Hafta 1:** Test veri modeli ve soru ekranları
- **Hafta 2:** Puanlama ve sonuç grafikleri
- **Hafta 3:** Arkadaş karşılaştırma ve paylaşım
- **Hafta 4:** Davet ödülleri ve abonelik
````

</details>

> Bu çalışma Mobbin ya da incelenen uygulamaların sahipleriyle bağlantılı değildir. Markalar sahiplerine aittir. Yorumlar akışlara bakılarak yapılmıştır; teknik dersler çıkarımdır, uygulamaların gerçek altyapısını göstermez. Her uygulama için yalnızca tanıtım amaçlı tek bir kapak görseli kullanılır (kaynak: Mobbin). Mobbin linkleri üyelik isteyebilir.
