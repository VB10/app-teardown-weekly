<!-- Bu dosya real-app-lab/scripts/build_readme.py ile üretilir, elle düzenlemeyin. -->

[← Hafta 3](../README.md)

# Microsoft Copilot

<img src="cover.png" alt="Microsoft Copilot" width="260" />

**[Mobbin'de tüm akışlar ↗](https://mobbin.com/apps/microsoft-copilot-ios-41112141-1baa-4daf-95a2-f4ae8c6a6753/490171d8-32b1-4784-94e9-a78ea9b12270/flows)** · **Detaylı anlatım:** [YouTube ↗](https://youtu.be/Dg1B-qeZXT8)

- **Ne yapıyor:** Microsoft'un AI sohbet asistanı: metin ve sesle soru, görev otomasyonu ve not defterleri.
- **Kimin için:** Microsoft hesabı kullanan bireysel ve kurumsal kullanıcılar.
- **Ana döngü:** Sor → cevabı oku ya da dinle → kopyala, düzenle ya da devam ettir.
- **Gelir modeli:** Microsoft 365 abonelikleri; videodaki ekranda 1 aylık ücretsiz deneme var.

## Videodan notlar

- Açılış videosu güzel ama Microsoft'un klasik giriş ekranından artık vazgeçmesi lazım.
- Bu ekranların arkasında authentication ve güvenlik katmanları olduğu için değiştirmek kolay değil.
- Cevap formatını backend ile konuşmak gerekiyor: HTML render performans kaybettirebilir, Markdown ya da ortak bir format daha iyi.
- Ayarlar ekranı biraz old school duruyor.
- Mesajı düzenleme, yeniden deneme ve paylaşma seçenekleri bottom sheet içinde güzel çalışıyor.

## Önemli akışlar

1. **[Videolu açılış ve hesap formu](https://mobbin.com/flows/58a3ff8f-185c-4169-bd6e-08af150d75be)**: Açılış videosu güzel, ardından klasik Microsoft hesap formu geliyor.
   - _Teknik ders (çıkarım):_ Kimlik akışı web görünümündeyse renk, yazı tipi ve yükleme durumunu uygulamaya yaklaştır.
2. **[Sesli sohbet](https://mobbin.com/apps/microsoft-copilot-ios-41112141-1baa-4daf-95a2-f4ae8c6a6753/490171d8-32b1-4784-94e9-a78ea9b12270/flows)**: Sesle başlayıp aynı yazışmada devam ediyor, konuşma hızı ayarlanabiliyor.
   - _Teknik ders (çıkarım):_ Ses ve metni aynı mesaj modelinde tut.
3. **[Abonelik ekranı](https://mobbin.com/apps/microsoft-copilot-ios-41112141-1baa-4daf-95a2-f4ae8c6a6753/490171d8-32b1-4784-94e9-a78ea9b12270/flows)**: Paketler Copilot'un yanında bulut depolama da veriyor.
   - _Teknik ders (çıkarım):_ Paket içeriğini uzaktan yönet, uygulama güncellemesi gerektirmesin.

## AI Prompt: bu mimariyi kendi projene uyarla

Bloğu açın, sağ üstteki kopyala butonuna basın ve kullandığınız AI aracına yapıştırın. Mimari bir **çıkarımdır**, doğrulanmış bilgi değildir.

<details>
<summary><b>Prompt'u göster</b></summary>

````markdown
Aşağıda Microsoft Copilot benzeri bir uygulama için referans bir mimari var. Bu, uygulamanın ekran akışlarından yapılan bir TAHMİNDİR, gerçek altyapısı değildir. Kendi projeme uyarlamak istiyorum. Önce bana hedef platformumu, teknoloji yığınımı ve kapsamımı sor; sonra mimariyi eleştirel değerlendirip bana uygun bir plan çıkar. Marka, tasarım ve metinleri kopyalama.

---

# Microsoft Copilot — Teknik Mimari & Öğrenim / MVP Planı (tahmin)

- **Platform:** iOS
- **Kategori:** AI (Assistant)
- **Mobbin URL:** https://mobbin.com/apps/microsoft-copilot-ios-41112141-1baa-4daf-95a2-f4ae8c6a6753/490171d8-32b1-4784-94e9-a78ea9b12270/flows
- **Analiz Tarihi:** 2026-12-22
- **Kaynak:** videoda açılan akışlar (tam flow indirmesi yapılmadı). Mimari ve gelir yorumları tahmindir.

---

## 1. Yüksek Seviye Sistem Mimarisi

```mermaid
flowchart LR
    App["iOS istemci"] --> Auth["Microsoft hesabı / OAuth"]
    App --> API["Sohbet API"]
    API --> LLM["Dil modeli"]
    API --> Tools["Bağlı kaynaklar ve görevler"]
    App --> Voice["Ses servisi"]
    API --> Store["Sohbet ve not deposu"]
```

## 2. Veri Modeli

```mermaid
erDiagram
    USER ||--o{ CONVERSATION : owns
    CONVERSATION ||--o{ MESSAGE : contains
    USER ||--o{ NOTEBOOK : owns
    USER ||--o{ TASK : schedules
    MESSAGE {
        uuid id PK
        string role
        text markdown
        string source
    }
    TASK {
        uuid id PK
        string prompt
        string schedule
    }
```

## 3. Kritik Akış: Soru sorma ve akan cevap

```mermaid
sequenceDiagram
    participant U as Kullanıcı
    participant A as Uygulama
    participant S as Sohbet API
    participant L as LLM
    U->>A: Yaz ya da konuş
    A->>S: Mesaj ve sohbet kimliği
    S->>L: Bağlam
    L-->>S: Parça parça cevap
    S-->>A: Markdown akışı
    A->>U: Metni ekle, eylemleri göster
```

## 4. Teknik Dersler

1. Cevabı Markdown olarak akıt ve native bileşenlerle çiz.
2. Akış kesilirse yarım cevabı sakla, yeniden dene seçeneği ver.
3. Giriş ekranı web ise markayla uyumunu ve yükleme durumunu test et.
4. Zamanlanmış görevleri istemcide değil sunucuda çalıştır.
5. Kopyala, düzenle ve paylaş eylemlerini tek menüde topla.

## 5. 4 Haftalık MVP Planı

- **Hafta 1:** Giriş ve metin sohbeti
- **Hafta 2:** Akan cevap, Markdown, sohbet geçmişi
- **Hafta 3:** Sesli mod ve mesaj eylemleri
- **Hafta 4:** Abonelik ve zamanlanmış görev
````

</details>

> Bu çalışma Mobbin ya da incelenen uygulamaların sahipleriyle bağlantılı değildir. Markalar sahiplerine aittir. Yorumlar akışlara bakılarak yapılmıştır; teknik dersler çıkarımdır, uygulamaların gerçek altyapısını göstermez. Her uygulama için yalnızca tanıtım amaçlı tek bir kapak görseli kullanılır (kaynak: Mobbin). Mobbin linkleri üyelik isteyebilir.
