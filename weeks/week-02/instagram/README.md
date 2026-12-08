<!-- Bu dosya real-app-lab/scripts/build_readme.py ile üretilir, elle düzenlemeyin. -->

[← Hafta 2](../README.md)

# Instagram

<img src="cover.png" alt="Instagram" width="260" />

**[Mobbin'de tüm akışlar ↗](https://mobbin.com/apps/instagram-ios-3aa6c4a6-7200-43f0-81c2-397c22fa1596/c859e2b7-3ce2-470f-abf8-3554c03d0f7f/flows)** · **Detaylı anlatım:** Yakında

- **Ne yapıyor:** Fotoğraf, video ve hikaye paylaşımına dayalı sosyal ağ; bu haftada onboarding ve yorum akışlarına bakıldı.
- **Kimin için:** Genel kullanıcılar, içerik üreticileri ve markalar.
- **Ana döngü:** Paylaş → etkileşim al → bildirimle dön → akışta gez.
- **Gelir modeli:** Akış içi reklam (ekranlarda sponsorlu içerik görülüyor).

## Videodan notlar

- Herkesin bildiği bir uygulama; burada ekranlardan çok akışlara bakmak öğretici.
- Onboarding sade: bir karşılama ekranı eklenmiş ama fazla uzatılmamış.
- Yorum tarafı zengin: genişleyen alt sayfa, emoji satırı, GIF, mention, yanıt ve düzenleme.
- Yorum silmede Undo var; çoğu yerde silme yapılıyor ama geri alma yapılmıyor.
- Öneri: birkaç arkadaş toplanıp akışları tek tek inceleyin. Bitmiş bir uygulamadan referans almak çok değerli.

## Önemli akışlar

1. **[Yorum silmede Undo](https://mobbin.com/flows/4e1c7639-4e86-4515-9394-e571a9c94290)**: Silme menüsü overlay açılır, altta toast ile geri alma sunulur. Birçok uygulamada silme var, geri alma yok.
   - _Teknik ders (çıkarım):_ Silmeyi hemen kalıcı yapma; kısa süreli soft delete ile geri al.
2. **[Yorum yazma ve yanıtlar](https://mobbin.com/flows/0c257641-b25d-4cf5-944d-421e74b7a9b6)**: Alt sayfa tam ekrana çekilebiliyor; emoji satırı, GIF ve yanıtları açma hazır.
   - _Teknik ders (çıkarım):_ Yorumları sayfalı yükle, yanıtları istenince getir.
3. **[Yorum düzenleme](https://mobbin.com/flows/87a8f9b5-681a-46e4-85b4-1f12f9683f90)**: Her projede ihtiyaç olan, sade kurulmuş bir akış.
   - _Teknik ders (çıkarım):_ Düzenlendi bilgisini ayrı bir alanda tut.
4. **[Sade onboarding](https://mobbin.com/flows/48dd26ab-8d6c-47ff-92dc-232073a225d7)**: Karşılama ekranı eklenmiş ama akış kısa ve tanıdık kalmış.
   - _Teknik ders (çıkarım):_ Onboarding adımlarını sunucudan yönetilebilir tasarla.

## AI Prompt: bu mimariyi kendi projene uyarla

Bloğu açın, sağ üstteki kopyala butonuna basın ve kullandığınız AI aracına yapıştırın. Mimari bir **çıkarımdır**, doğrulanmış bilgi değildir.

<details>
<summary><b>Prompt'u göster</b></summary>

````markdown
Aşağıda Instagram benzeri bir uygulama için referans bir mimari var. Bu, uygulamanın ekran akışlarından yapılan bir TAHMİNDİR, gerçek altyapısı değildir. Kendi projeme uyarlamak istiyorum. Önce bana hedef platformumu, teknoloji yığınımı ve kapsamımı sor; sonra mimariyi eleştirel değerlendirip bana uygun bir plan çıkar. Marka, tasarım ve metinleri kopyalama.

---

# Instagram — Teknik Mimari & Öğrenim / MVP Planı (tahmin)

- **Platform:** iOS
- **Kategori:** Social Networking
- **Mobbin URL:** https://mobbin.com/apps/instagram-ios-3aa6c4a6-7200-43f0-81c2-397c22fa1596/c859e2b7-3ce2-470f-abf8-3554c03d0f7f/flows
- **Analiz Tarihi:** 2026-12-08
- **Kaynak:** videoda açılan akışlar (tam flow indirmesi yapılmadı). Mimari ve gelir yorumları tahmindir.

---

## 1. Yüksek Seviye Sistem Mimarisi

```mermaid
flowchart LR
    App["iOS istemci"] --> API["Yorum API"]
    API --> DB[("Yorumlar, soft delete")]
    API --> Queue["Silme kuyruğu"]
    Queue --> DB
    API --> Push["Bildirim servisi"]
```

## 2. Veri Modeli

```mermaid
erDiagram
    POST ||--o{ COMMENT : has
    COMMENT ||--o{ COMMENT : replies
    COMMENT ||--o{ COMMENT_LIKE : receives
    COMMENT {
        uuid id PK
        uuid post_id FK
        uuid parent_id FK
        text body
        timestamp edited_at
        timestamp deleted_at
    }
```

## 3. Kritik Akış: Yorum silme ve geri alma

```mermaid
sequenceDiagram
    participant U as Kullanıcı
    participant A as Uygulama
    participant S as Sunucu
    U->>A: Delete
    A->>A: Yorumu listeden gizle, Undo toast göster
    alt Undo seçilirse
        A->>A: Yorumu geri getir
    else Süre dolarsa
        A->>S: DELETE yorum
        S-->>A: Onay
    end
```

## 4. Teknik Dersler

1. Soft delete + zaman penceresi: kullanıcı hatasını sunucuya gitmeden geri alabilirsin.
2. İyimser güncelleme: arayüz hemen değişir, hata gelirse geri sarılır.
3. Yorum ağacında sayfalama ve yanıtları tembel yükleme.
4. Mention ve GIF girişi için tek bir zengin metin bileşeni.
5. Uygulama içi toast'ı yeniden kullanılabilir bir tasarım sistemi parçası yap.

## 5. 4 Haftalık MVP Planı

- **Hafta 1:** Gönderi ve yorum veri modeli, sayfalı liste
- **Hafta 2:** Yanıtlar, düzenleme, iyimser güncelleme
- **Hafta 3:** Silme + Undo, hata durumları
- **Hafta 4:** Mention, GIF, bildirimler
````

</details>

> Bu çalışma Mobbin ya da incelenen uygulamaların sahipleriyle bağlantılı değildir. Markalar sahiplerine aittir. Yorumlar akışlara bakılarak yapılmıştır; teknik dersler çıkarımdır, uygulamaların gerçek altyapısını göstermez. Her uygulama için yalnızca tanıtım amaçlı tek bir kapak görseli kullanılır (kaynak: Mobbin). Mobbin linkleri üyelik isteyebilir.
