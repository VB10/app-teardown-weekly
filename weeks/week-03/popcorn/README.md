<!-- Bu dosya real-app-lab/scripts/build_readme.py ile üretilir, elle düzenlemeyin. -->

[← Hafta 3](../README.md)

# Popcorn

<img src="cover.png" alt="Popcorn" width="260" />

**[Mobbin'de tüm akışlar ↗](https://mobbin.com/apps/popcorn-ios-183c2f86-94e1-454b-a1ca-3837f60ce31b/697acfa4-4a7f-4611-a50c-716343c730b5/flows)** · **Detaylı anlatım:** [YouTube ↗](https://youtu.be/Dg1B-qeZXT8)

- **Ne yapıyor:** eSIM tabanlı küresel telefon hattı: hat ve cihaz yönetimi, arama ekranı ve gelen arama asistanı.
- **Kimin için:** Seyahat eden ve birden fazla ülkede hat kullanan kişiler.
- **Ana döngü:** Hesap aç → eSIM ekle → ülkelerde kullan → hat ve kullanımı yönet.
- **Gelir modeli:** Aylık plan; deneme süresi var (ana sayfada "Trial ends in 7 days" görülüyor).

## Videodan notlar

- Onboarding'i stepper yerine videoyla yapması güzel; insanlar boş tanıtım ekranlarından sıkılıyor.
- Kod girme ekranında hata ve yükleme durumları tek tek düşünülmüş.
- Baştan sona aynı renk ve ikon dili var; projenin bir amaçla çalışıldığı belli oluyor.
- Yapay zekaya doğru tarif verilmezse gizlenen e-posta, stepper ya da pasif buton gibi detaylar kaçar.
- Rehber izni için önce göster, sonra iste yaklaşımı değer katıyor.

## Önemli akışlar

1. **[Videolu onboarding](https://mobbin.com/flows/65bd66ec-23a1-42b0-8aa6-f30a568b3e65)**: Stepper ekranları yerine kurucunun kısa videosu var, Skip ile geçilebiliyor.
   - _Teknik ders (çıkarım):_ Videoyu önceden yükle, altyazı göster ve yavaş bağlantıda akışı bekletme.
2. **[E-posta uygulamasını bottom sheet ile açma](https://mobbin.com/flows/b78a6bd7-cdbe-42d0-b72c-8efa90e81b1c)**: Mail ya da Gmail seçimi parmağa yakın açılıyor; dialog'da el yukarı uzanmak zorunda.
   - _Teknik ders (çıkarım):_ Yalnızca cihazda yüklü olan e-posta uygulamalarını listele.
3. **[Rehber iznini bağlamında isteme](https://mobbin.com/flows/8263e9d5-59d4-41f2-9f7a-4b7a273782ef)**: Önce neden gerektiği anlatılıyor, Later seçeneği var.
   - _Teknik ders (çıkarım):_ Sistem iznini açıklama ekranından sonra iste; reddedilirse özelliği sınırlı çalıştır.

## AI Prompt: bu mimariyi kendi projene uyarla

Bloğu açın, sağ üstteki kopyala butonuna basın ve kullandığınız AI aracına yapıştırın. Mimari bir **çıkarımdır**, doğrulanmış bilgi değildir.

<details>
<summary><b>Prompt'u göster</b></summary>

````markdown
Aşağıda Popcorn benzeri bir uygulama için referans bir mimari var. Bu, uygulamanın ekran akışlarından yapılan bir TAHMİNDİR, gerçek altyapısı değildir. Kendi projeme uyarlamak istiyorum. Önce bana hedef platformumu, teknoloji yığınımı ve kapsamımı sor; sonra mimariyi eleştirel değerlendirip bana uygun bir plan çıkar. Marka, tasarım ve metinleri kopyalama.

---

# Popcorn — Teknik Mimari & Öğrenim / MVP Planı (tahmin)

- **Platform:** iOS
- **Kategori:** Travel & Transportation (eSIM)
- **Mobbin URL:** https://mobbin.com/apps/popcorn-ios-183c2f86-94e1-454b-a1ca-3837f60ce31b/697acfa4-4a7f-4611-a50c-716343c730b5/flows
- **Analiz Tarihi:** 2026-12-22
- **Kaynak:** videoda açılan akışlar (tam flow indirmesi yapılmadı). Mimari ve gelir yorumları tahmindir.

---

## 1. Yüksek Seviye Sistem Mimarisi

```mermaid
flowchart LR
    App["iOS istemci"] --> API["Uygulama API"]
    API --> Auth["E-posta kodu ile giriş"]
    API --> Carrier["Operatör / eSIM sağlayıcı"]
    API --> Billing["Abonelik"]
    API --> Assistant["Gelen arama asistanı"]
    App --> CDN["Onboarding videosu (CDN)"]
```

## 2. Veri Modeli

```mermaid
erDiagram
    USER ||--o{ LINE : owns
    LINE ||--o{ ESIM : installed_as
    USER ||--o| SUBSCRIPTION : has
    LINE ||--o{ CALL : receives
    ESIM {
        uuid id PK
        string label
        string status
    }
    CALL {
        uuid id PK
        string caller
        string handled_by
        text summary
    }
```

## 3. Kritik Akış: Hesap açma ve kod doğrulama

```mermaid
sequenceDiagram
    participant U as Kullanıcı
    participant A as Uygulama
    participant S as API
    participant M as E-posta
    U->>A: Ad, telefon, e-posta
    A->>U: Kurucu videosu (Skip var)
    A->>S: Kod iste
    S->>M: Kodu gönder
    U->>A: Kodu gir
    A->>S: Doğrula
    alt Kod hatalı
        S-->>A: Invalid code
        A->>U: Hata alanını göster
    else Kod doğru
        S-->>A: Oturum
        A->>U: Sorulara geç
    end
```

## 4. Teknik Dersler

1. Onboarding sorularını sunucudan yönet; sıra ve içerik güncelleme gerektirmeden değişsin.
2. Kod ekranında boş, hatalı, yükleniyor ve yeniden gönder durumlarını baştan çiz.
3. eSIM kurulumunu durum makinesi olarak tut, yarım kalırsa devam ettir.
4. İzinleri ihtiyaç anında ve açıklamayla iste.
5. Kısa formları yan tarafa aç; klavye açılınca bottom sheet yukarı zıplar.

## 5. 4 Haftalık MVP Planı

- **Hafta 1:** E-posta kodu ile giriş ve onboarding
- **Hafta 2:** Hat listesi, eSIM ekleme
- **Hafta 3:** Abonelik ve kullanım ekranı
- **Hafta 4:** Arama ekranı ve gelen arama ayarları
````

</details>

> Bu çalışma Mobbin ya da incelenen uygulamaların sahipleriyle bağlantılı değildir. Markalar sahiplerine aittir. Yorumlar akışlara bakılarak yapılmıştır; teknik dersler çıkarımdır, uygulamaların gerçek altyapısını göstermez. Her uygulama için yalnızca tanıtım amaçlı tek bir kapak görseli kullanılır (kaynak: Mobbin). Mobbin linkleri üyelik isteyebilir.
