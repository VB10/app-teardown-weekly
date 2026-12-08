<!-- Bu dosya real-app-lab/scripts/build_readme.py ile üretilir, elle düzenlemeyin. -->

[← Hafta 2](../README.md)

# Avec

<img src="cover.png" alt="Avec" width="260" />

**[Mobbin'de tüm akışlar ↗](https://mobbin.com/apps/avec-ios-b416fbbe-fcfb-4307-9526-4fb670cacd86/1dfb988a-363a-5d9a-a6b9-30222bcc42b3/flows)** · **Detaylı anlatım:** Yakında

- **Ne yapıyor:** Gmail için ses öncelikli e-posta uygulaması: kart kart gelen kutusu, sesle yanıt, AI desteği.
- **Kimin için:** Çok e-posta alan ve yönetmesi uzun süren kullanıcılar.
- **Ana döngü:** Kartı gör → kaydır (Later / Done) → gerekirse sesle yanıtla.
- **Gelir modeli:** AI özellikleri üzerinden gelir (tahmin; videoda fiyat ekranı incelenmedi).

## Videodan notlar

- Gmail için ses öncelikli e-posta; mailleri alışılmışın dışında, daha esnek yönetme imkanı.
- AI asistan bağlanmış; uygulama simgesi, kaydırma yönü ve koyu tema gibi kişiselleştirmeler var.
- Later / Done kaydırma hareketi, kart yapısı ve alt bardaki yönetim paneli güzel düşünülmüş.
- Sesli uygulamalar popüler; benzeri ya da farklı bir çözüm Türkiye'de de iş yapabilir.
- Mail hesabı bağlandığı için veri güvenliği önemli bir soru. Girişte yalnızca Google görülüyor.

## Önemli akışlar

1. **[Sesle e-posta yazma](https://mobbin.com/apps/avec-ios-b416fbbe-fcfb-4307-9526-4fb670cacd86/1dfb988a-363a-5d9a-a6b9-30222bcc42b3/flows)**: Basılı tutup anlat, uygulama metni üretsin. Sesli uygulamalar popüler.
   - _Teknik ders (çıkarım):_ Ses kaydı, metne çevirme ve taslak üretimini ayrı adımlar olarak ele al.
2. **[Kart ve swipe ile ayıklama](https://mobbin.com/flows/86ebe43b-8122-4718-a168-b0332a459655)**: Later ve Done kaydırmayla; alışılmış liste yerine kart yapısı.
   - _Teknik ders (çıkarım):_ Eylemleri yerelde hemen uygula, Gmail'e arkada eşitle.
3. **[Yalnızca Google ile giriş](https://mobbin.com/apps/avec-ios-b416fbbe-fcfb-4307-9526-4fb670cacd86/1dfb988a-363a-5d9a-a6b9-30222bcc42b3/flows)**: Tek sosyal giriş seçeneği görülüyor; mail verisinin güvenliği asıl soru.
   - _Teknik ders (çıkarım):_ En dar OAuth kapsamını iste ve veri saklama politikasını açık yaz.

## AI Prompt: bu mimariyi kendi projene uyarla

Bloğu açın, sağ üstteki kopyala butonuna basın ve kullandığınız AI aracına yapıştırın. Mimari bir **çıkarımdır**, doğrulanmış bilgi değildir.

<details>
<summary><b>Prompt'u göster</b></summary>

````markdown
Aşağıda Avec benzeri bir uygulama için referans bir mimari var. Bu, uygulamanın ekran akışlarından yapılan bir TAHMİNDİR, gerçek altyapısı değildir. Kendi projeme uyarlamak istiyorum. Önce bana hedef platformumu, teknoloji yığınımı ve kapsamımı sor; sonra mimariyi eleştirel değerlendirip bana uygun bir plan çıkar. Marka, tasarım ve metinleri kopyalama.

---

# Avec — Teknik Mimari & Öğrenim / MVP Planı (tahmin)

- **Platform:** iOS
- **Kategori:** Productivity (Email)
- **Mobbin URL:** https://mobbin.com/apps/avec-ios-b416fbbe-fcfb-4307-9526-4fb670cacd86/1dfb988a-363a-5d9a-a6b9-30222bcc42b3/flows
- **Analiz Tarihi:** 2026-12-08
- **Kaynak:** videoda açılan akışlar (tam flow indirmesi yapılmadı). Mimari ve gelir yorumları tahmindir.

---

## 1. Yüksek Seviye Sistem Mimarisi

```mermaid
flowchart LR
    App["iOS istemci"] --> Auth["Google OAuth"]
    App --> API["Uygulama API"]
    API --> Gmail["Gmail API"]
    App --> STT["Konuşmayı metne çevirme"]
    API --> LLM["Taslak ve analiz için LLM"]
```

## 2. Veri Modeli

```mermaid
erDiagram
    ACCOUNT ||--o{ THREAD : syncs
    THREAD ||--o{ MESSAGE : contains
    THREAD ||--o| TRIAGE : has
    MESSAGE ||--o| DRAFT : answered_by
    TRIAGE {
        uuid id PK
        string state
        timestamp due_at
    }
    DRAFT {
        uuid id PK
        text transcript
        text body
        string status
    }
```

## 3. Kritik Akış: Sesle yanıt

```mermaid
sequenceDiagram
    participant U as Kullanıcı
    participant A as Uygulama
    participant T as Metne çevirme
    participant L as LLM
    participant G as Gmail
    U->>A: Basılı tut ve konuş
    A->>T: Ses
    T-->>A: Metin
    A->>L: Metin ve yazışma bağlamı
    L-->>A: Taslak
    U->>A: Kontrol et ve gönder
    A->>G: Gönder
```

## 4. Teknik Dersler

1. Gönderim öncesi kullanıcı onayı şart; ses tanıma hata yapar.
2. OAuth jetonlarını güvenli depoda tut, kapsamı daralt.
3. Gmail eşitlemesinde artımlı geçmiş kullan, her seferinde tüm kutuyu çekme.
4. Kaydırma eylemlerinde geri alma ver.
5. Mail içeriği LLM'e gidiyorsa bunu açıkça söyle ve saklama süresini sınırla.

## 5. 4 Haftalık MVP Planı

- **Hafta 1:** Google OAuth ve gelen kutusu listesi
- **Hafta 2:** Kart arayüzü, swipe, yerel kuyruk
- **Hafta 3:** Ses kaydı, metne çevirme, taslak
- **Hafta 4:** Gizlilik ekranları, hata durumları
````

</details>

> Bu çalışma Mobbin ya da incelenen uygulamaların sahipleriyle bağlantılı değildir. Markalar sahiplerine aittir. Yorumlar akışlara bakılarak yapılmıştır; teknik dersler çıkarımdır, uygulamaların gerçek altyapısını göstermez. Her uygulama için yalnızca tanıtım amaçlı tek bir kapak görseli kullanılır (kaynak: Mobbin). Mobbin linkleri üyelik isteyebilir.
