# Veral — Layihə Sənədi

**Tarix:** 2026-05-09
**Status:** Dizayn fazası

---

## Konsept

**Veral** — Bakıda fəaliyyət göstərəcək, **foto əsaslı barter platformasıdır**.

İstifadəçilər istifadə etmədikləri əşyaları platformaya yükləyir, qarşılığında digər istifadəçilərdən foto formatında təkliflər alırlar. Bəyəndikləri təklifi seçib, platforma daxili chat ilə razılaşırlar və mübadilə edirlər.

Sırf pul əsaslı satışdan fərqli olaraq, **yalnız barter** dəstəklənir. Pul yalnız əşyalar arasında dəyər fərqini balanslamaq üçün **əlavə** kimi işlənir — heç vaxt tək başına təklif kimi göndərilə bilməz.

---

## Niyə Veral?

### Problem
- İnsanların evlərində istifadə etmədikləri keyfiyyətli əşyalar (kitab, paltar, oyuncaq, elektronika) çoxdur
- Satmaq üçün vaxt ayırıb qiymət təyin etmək çətindir
- Mövcud marketplace-lər (Tap.az, Lalafo) sırf pul əsaslıdır
- Sosial media barter qrupları qarışıqdır, etibar zəifdir

### Həll
Veral barter üçün xüsusi qurulmuş platformadır:
- Sadə foto əsaslı listing
- Foto təkliflər və match sistemi
- In-app chat və razılaşma izləməsi
- Reytinq sistemi ilə etibar yaradılır

---

## Hədəf istifadəçilər

**1. Aytac (24, tələbə)** — Çox kitab oxuyur, oxuduqlarını saxlamaq istəmir, yenisini almaq üçün büdcəsi məhduddur.

**2. Lalə (34, 2 uşaq anası)** — Uşaqlar tez böyüyür, paltar/oyuncaqlar 6 ay sonra istifadəsiz qalır.

**3. Anar (29, IT mühəndisi)** — Hobby əşyalarını (drone, kamera) satmaqdansa birbaşa mübadilə etmək istəyir.

---

## Əsas Funksiyalar (MVP)

### Qeydiyyat və Profil
- Email və ya Google ilə qeydiyyat
- Profil: ad, foto, rayon, qısa bio, telefon (optional)
- Reytinq göstəricisi (👍 / 👎 statistikası)

### İnventar və Listing
- "İnventarım" — istifadəçinin sahib olduğu bütün əşyalar (private)
- Hər əşyanı **listing**-ə çevirə bilərsən (hamı görür)
- Listing: 1-5 foto, başlıq, kateqoriya, vəziyyət, təsvir, rayon
- "Nə qarşılığında istəyirəm?" sahəsi (istənilən və ya spesifik kateqoriya)

### Discovery
- Ana səhifədə listing-lər feed kimi (xronoloji)
- Kateqoriya tabları (Kitab, Paltar, Elektronika, Mebel, Uşaq əşyaları, Oyun, İdman, Digər)
- Axtarış (başlıq və təsvir üzrə)
- Filtrlər: rayon, vəziyyət
- "Mənim üçün" tab-ı — sənin istəklərinə uyğun listing-lər

### Təklif sistemi (3 rejim)

**Rejim 1 — Birbaşa təklif:**
İnventarından 1-3 əşya seçirsən və ya yeni foto çəkirsən, listing sahibinə göndərirsən.

**Rejim 2 — Açıq inventar:**
İnventarını listing sahibinə açırsan, o, sənin əşyalarından 1-3-ünü seçir və "bunları istəyirəm" deyir.

**Rejim 3 — Pul əlavəsi:**
Hər iki rejimdə optional — dəyər fərqini balanslamaq üçün üzərinə pul əlavə edə bilərsən. **Lakin pul tək başına təklif kimi göndərilə bilməz** — mütləq əşya olmalıdır.

### Match və Chat
- Listing sahibi təklifi qəbul edəndə match yaranır
- In-app chat açılır (text + şəkil + yer paylaşımı)
- "Razılaşmanı təsdiqlə" düyməsi — hər iki tərəf təsdiqləyəndə barter tamamlandı sayılır
- Tamamlanma sonrası 24 saat ərzində reytinq xatırlatması

### Reytinq və Etibar
- 👍 / 👎 + optional şərh
- Profil səhifəsində: "12 barter • 92% tövsiyə"
- Report düyməsi (saxta əşya, təhqir, spam)
- Block düyməsi (istifadəçini bloklamaq)
- Admin panel — report-ları idarə etmək

### Bildirişlər
- In-app bildirişlər (zınq + qırmızı badge)
- Email bildirişləri (vacib hadisələr — yeni təklif, match, razılaşma gözləntisi)

---

## Tipik istifadəçi səyahəti

```
Aytac evdə oxuduğu kitabları toplayır
   ↓
Veral-a daxil olur, hər birinin foto + adını yükləyir → İnventar
   ↓
"Stephen King - It" kitabını listing-ə çıxarır
   "Nə istəyirəm?" sahəsində: "İstənilən kitab"
   ↓
2 saat sonra Anar adlı istifadəçi təklif göndərir:
   "Mənim 'Sapiens' kitabım var" + foto
   ↓
Aytac təklifi görür, qəbul edir → Match
   ↓
In-app chat açılır
   "Salam, sabah Yasamalda görüşə bilərikmi?"
   "Bəli, saat 6-da Genclik metro?"
   ↓
Görüşürlər, kitabları dəyişdirirlər
   ↓
Hər ikisi "Razılaşmanı təsdiqlə" düyməsinə basır → ✓ Tamamlandı
   ↓
24 saat sonra hər ikisinə bildiriş: 👍 verirlər
   ↓
Profil reytinqləri yenilənir
```

---

## Texnologiya yığımı (qısa)

- **Frontend:** Next.js + Tailwind + shadcn/ui (mobile-first responsive)
- **Backend:** Supabase (DB + Auth + Storage + Realtime)
- **Hosting:** Vercel (pulsuz tier)
- **Email:** Resend (pulsuz tier)
- **Dil:** Yalnız Azərbaycan (gələcəkdə əlavə olunacaq)

**MVP aylıq xərc:** ~2 AZN (yalnız domain)

---

## Roadmap

### MVP (10-11 həftə, 2.5-3 ay)

| Faza | İş | Müddət |
|------|-----|--------|
| 1 | Auth + Profil | 1-2 həftə |
| 2 | İnventar + Listing + Foto upload | 2 həftə |
| 3 | Discovery + Search | 1 həftə |
| 4 | Təkliflər | 2 həftə |
| 5 | Match + Chat | 2 həftə |
| 6 | Reytinq + Safety + Admin | 1 həftə |
| 7 | Bildirişlər | 1 həftə |
| 8 | Polish + Deploy | 1 həftə |

### V2 (MVP-dən sonra)
- Tinder-vari swipe match (auto-match modeli)
- Web push notifications
- Telefon OTP təsdiqi
- Recommendation algorithm
- Trending / Popular listings
- Map view
- Voice mesajlar
- Mobile native app

### V3+
- Şəhərlər arası genişlənmə
- ID təsdiqi
- Premium hesablar
- Kargo inteqrasiyası

---

## Uğur metrikaları (3 ay sonra)

- **Aktiv istifadəçilər:** 500-1000 MAU
- **Aktiv listing-lər:** 300+
- **Tamamlanmış barter/ay:** 50+
- **Reytinq:** ortalama 85%+ 👍

---

## Risklər və açıq məsələlər

### Əsas risklər
- **Density problemi:** İlk dövrdə az istifadəçi → az listing → az təklif. **Həll:** İlk istifadəçiləri kiçik bir icmadan (məs. universitet) cəlb etmək.
- **WhatsApp-a keçid:** İstifadəçilər platformanı tərk edib WhatsApp-da razılaşa bilər. **Həll:** In-app chat keyfiyyətli olmalı, telefon nömrəsi gizli.
- **Saxta əşyalar:** Foto ilə fırıldaq. **Həll:** Report sistemi + manual moderasiya, görüş təşviqi (kargo deyil).

### Açıq məsələlər (sonra qərar veriləcək)
- Layihə adı "Veral" qalsın? Domain seçimi (.az / .com)
- Logo və brending
- Listing müddəti — aktiv elan neçə gündən sonra avtomatik bağlansın? (tövsiyə: 60 gün)
- PWA (Progressive Web App) MVP-də yoxsa V2-də?

---

**Sənədin sonu**

*Bu sənəd canlı sənəddir — implementasiya zamanı yaranacaq qərarlar buraya əlavə ediləcək.*
