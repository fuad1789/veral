# Veral — Barter Marketplace Dizayn Sənədi

**Sənəd tarixi:** 2026-05-09
**Versiya:** 1.0 (MVP Dizayn)
**Status:** Brainstorming yekunu — təsdiq gözlənilir
**Müəllif:** Fuad Bagiyev

---

## 1. Layihə Xülasəsi (Executive Summary)

**Veral** — Bakıda fəaliyyət göstərəcək, foto əsaslı barter marketplace platformasıdır. İstifadəçilər istifadə etmədikləri əşyaların şəkillərini paylaşır, qarşılığında digər istifadəçilərdən foto formatında təkliflər alır, bəyəndikləri təkliflə match olur və mübadiləni razılaşdırırlar.

**Əsas fərq:** Sırf pul əsaslı satışdan fərqli olaraq, **yalnız mübadilə (barter)** dəstəklənir. Pul yalnız əşyalar arasında dəyər fərqini balanslamaq üçün **əlavə** kimi istifadə olunur — heç vaxt tək başına təklif kimi göndərilə bilməz.

**MVP məqsəd:** 3-4 ay ərzində Bakı bazarında 500-1000 aktiv istifadəçi və ayda 50+ tamamlanmış barter əldə etmək.

---

## 2. Layihə Vizyonu

### Problem
- İnsanlar istifadə etmədikləri keyfiyyətli əşyaları (kitab, paltar, oyuncaq, elektronika) atmaq istəmir, amma satış üçün vaxt ayırmaq və qiymət təyin etmək çətindir.
- Mövcud marketplace platformaları (Tap.az, Lalafo) pul əsaslıdır — barter dəstəklənmir.
- Sosial mediada (Facebook qrupları) barter qeyri-mütəşəkkildir, etibar və axtarış zəifdir.

### Həll
**Veral** sırf barter üçün qurulmuş platformadır. İstifadəçilər:
1. Əşyalarını fotoları ilə yerləşdirir
2. Nə qarşılığında dəyişdirmək istədiklərini bildirir
3. Foto formatında təkliflər alır
4. Bəyəndiyini seçib in-app chat ilə razılaşırlar
5. Görüşüb mübadilə edir, sonra reytinq verirlər

### Dəyər təklifi
- **İstifadəçilər üçün:** Pulsuz, ekoloji və əyləncəli mübadilə təcrübəsi
- **Cəmiyyət üçün:** Yenidən istifadə (reuse) mədəniyyətinin təşviqi, tullantıların azaldılması

---

## 3. Hədəf İstifadəçilər (Personas)

### Persona 1: "Kitab Sevər Aytac"
- 24 yaş, tələbə
- Çox kitab oxuyur, oxuduqlarını saxlamaq istəmir
- Yeni kitab almaq üçün büdcəsi məhduddur
- Barter ona həm yer qənaəti, həm də pul qənaəti gətirir

### Persona 2: "Ana Lalə"
- 34 yaş, 2 uşaq anası
- Uşaqlar tez böyüyür, paltar və oyuncaqlar 6 ay sonra kiçik gəlir
- Hər il yüzlərlə manatlıq əşya istifadəsiz qalır
- Eyni vəziyyətdəki digər analarla mübadilə edə bilsə, böyük dəyər əldə edər

### Persona 3: "Hobby İnsanı Anar"
- 29 yaş, IT mühəndisi
- Bir hobby qurtaranda (məs. drone) avadanlığı satmaq istəmir, amma yeni hobby (məs. fotoaparat) almaq lazımdır
- Pulla satıb-almaqdansa birbaşa mübadilə daha rahat olar

---

## 4. Əsas Məhsul Qərarları (MVP)

| # | Sahə | Qərar |
|---|------|-------|
| 1 | Platform | Web (mobile-first responsive) |
| 2 | Coğrafiya | Yalnız Bakı şəhəri |
| 3 | Kateqoriyalar | Açıq (bütün — Kitab, Paltar, Elektronika, Mebel, Uşaq əşyaları, Oyun, İdman, Digər) |
| 4 | Match axını | Listing + "Nə istəyirəm?" + foto təklif → seçim → chat |
| 5 | Təklif rejimləri | Birbaşa təklif / Açıq inventar / Pul əlavəsi |
| 6 | Pul siyasəti | Yalnız əlavə kimi (mütləq əşya olmalı) |
| 7 | Chat | In-app: text + şəkil + yer + razılaşma düyməsi |
| 8 | Auth | Email + Google, telefon optional (OTP yox) |
| 9 | Rating | 👍 / 👎 + optional şərh |
| 10 | Safety | Report + Block + Admin panel |
| 11 | Bildirişlər | In-app + Email |
| 12 | Listing | 1-5 foto, başlıq, kateqoriya, vəziyyət, təsvir, want, rayon |
| 13 | Discovery | Feed + tab + axtarış + filtrlər |
| 14 | Dil | Yalnız Azərbaycan (i18n-ready) |

---

## 5. Texnoloji Stack

### Frontend
- **Framework:** Next.js 16 (App Router) + TypeScript
- **Styling:** Tailwind CSS v4
- **UI Components:** shadcn/ui
- **Form & Validation:** React Hook Form + Zod
- **State:** React Query (server state) + Zustand (UI state)
- **Internationalization:** next-intl (i18n-ready, hazırda yalnız `az` locale)

### Backend / Infrastructure
- **BaaS:** Supabase
  - **Database:** Postgres 15 (Row Level Security)
  - **Auth:** Supabase Auth (Email/Password + Google OAuth)
  - **Storage:** Supabase Storage (foto-lar)
  - **Realtime:** Supabase Realtime (WebSocket — chat üçün)
- **Email:** Resend (transactional emails)
- **Hosting:** Vercel (Next.js native, edge deployment)

### Aylıq xərclər (MVP fazası)
| Xidmət | Plan | Aylıq xərc |
|--------|------|-----------|
| Vercel | Hobby (free) | 0 AZN |
| Supabase | Free tier | 0 AZN |
| Resend | Free (3000 email/ay) | 0 AZN |
| Domain | .az və ya .com | ~2 AZN/ay (~25 AZN/il) |
| **Cəmi** | | **~2 AZN/ay** |

İstifadəçi sayı 50K aktiv istifadəçini keçəndə Supabase Pro plan ($25/ay) lazım olacaq.

---

## 6. İstifadəçi Axınları (User Flows)

### 6.1 Qeydiyyat və ilk təcrübə (First-time User Flow)

```
1. İstifadəçi /signup səhifəsinə girir
2. Seçim: "Email ilə qeydiyyat" və ya "Google ilə davam et"
3. (Email seçərsə) Email + parol + ad → "Qeydiyyat"
   (Google seçərsə) → OAuth flow → ad avtomatik gəlir
4. → Onboarding ekranı:
   a. "Hansı rayonda yaşayırsan?" (Bakı rayonları dropdown)
   b. "Profil şəkli yüklə" (optional)
   c. "Kategoriyalar maraqlandığın" (optional, çox seçim — gələcək feed üçün)
5. → Ana səhifə (Feed)
```

### 6.2 Listing yaratma (Create Listing Flow)

```
1. Bottom navbar (mobile) və ya yuxarı düymə "+ Elan əlavə et"
2. Form sahələri:
   a. Foto yüklə (1-5 ədəd, max 5MB hər biri, JPG/PNG/WEBP)
   b. Başlıq (məcburi, min 3 simvol, max 80 simvol)
   c. Kateqoriya (dropdown)
   d. Vəziyyət (radio: Yeni / Əla / Yaxşı / Orta / İşlənmiş)
   e. Təsvir (məcburi, min 10 simvol, max 1000 simvol)
   f. Rayon (dropdown — qeydiyyatda seçdiyi default olur, dəyişə bilər)
   g. "Nə istəyirəm?" sahəsi:
      - Radio: "İstənilən təklif" / "Spesifik kateqoriya"
      - Spesifik seçərsə → kateqoriya dropdown çıxır
      - Optional açıq mətn ("məs: Stephen King kitabları və ya Apple məhsulları")
3. "Yayımla" düyməsi
4. → Listing aktiv olur, feed-də görsənir
```

### 6.3 Təklif göndərmə (Offer Flow)

```
1. İstifadəçi feed-də və ya axtarışda bir listing tapır
2. Listing detallarına klik edir → tam səhifə açılır
3. "Təklif göndər" düyməsinə basır
4. Modal açılır — 3 rejim seçimi (tab-larla):

   TAB 1: "İnventarımdan seç"
   - İstifadəçinin əvvəlcədən yüklədiyi əşyalar grid şəklində göstərilir
   - 1-3 əşya seçə bilər (multi-select)
   - Optional: "+ Pul əlavə et" sahəsi (rəqəm, AZN)
   
   TAB 2: "Yeni foto çək / yüklə"
   - Foto upload (1-3 foto)
   - Qısa təsvir
   - Optional: "+ Pul əlavə et"
   
   TAB 3: "İnventarımı aç"
   - Mətn: "İnventarım listing sahibinə açılır, o, 1-3 əşya seçə bilər"
   - "Pul əlavə et" sahəsi (optional)
   - "Göndər" → A-ya bildiriş, A B-nin inventarını brawse edir

5. "Göndər" düyməsi → Listing sahibinə bildiriş gedir (in-app + email)
```

### 6.4 Təklifləri idarə etmə (Manage Offers — Listing Owner)

```
1. Listing sahibinə bildiriş gəlir: "Yeni təklif: Anar M."
2. → "Təkliflərim" səhifəsi açılır (listing üzrə)
3. Bütün təkliflər kart şəklində göstərilir (yeni → köhnə):
   - Təklif sahibi (avatar + ad + rating: 4 barter, 100% 👍)
   - Təklif fotoları (1-3 ədəd) + qısa təsvir
   - Optional pul əlavəsi
   - Düymələr: [Qəbul et] [Rədd et] [İnventarına bax] (əgər rejim 3 isə)
4a. "İnventarına bax" → B-nin bütün public + permission-əsaslı əşyaları
    - A 1-3 əşya seçir → "Bunları istəyirəm" → B-yə təsdiq bildirişi gedir
4b. "Qəbul et" → Match yaranır, chat thread açılır
5. → Chat səhifəsinə avtomatik yönləndirilir
```

### 6.5 Chat və razılaşma (Chat & Agreement Flow)

```
1. Match → chat thread yaranır (iki tərəfli)
2. Chat sahibləri:
   - Text mesaj göndərə bilər
   - Şəkil göndərə bilər
   - Yer paylaşa bilər (modal: "Görüş yerini seç" — Bakı xəritəsi)
3. Tərəflər razılaşdıqda:
   - Hər iki tərəf "Razılaşmanı təsdiqlə" düyməsinə basır
   - Hər iki təsdiq olduqda chat-də sistem mesajı: "✓ Barter tamamlandı"
   - Status: "Tamamlanıb"
4. 24 saat sonra hər iki tərəfə bildiriş: "Anar M.-i qiymətləndir"
   - 👍 / 👎 + optional şərh
   - Submit → profilin rating-i yenilənir
```

### 6.6 Discovery axını

```
1. Ana səhifə (/) → Feed:
   - Yuxarıda kateqoriya tabları (Hamısı / Kitab / Paltar / ...)
   - Axtarış bar-ı (sticky)
   - Filtrlər icon-u → drawer açır (Rayon, Vəziyyət)
   - Listing-lər grid şəklində (mobile: 2 sütun, desktop: 4 sütun)
2. "Mənim üçün" tab-ı:
   - İstifadəçinin listing-lərinin "want" sahəsinə uyğun listing-lər
   - Sadə Postgres query (kateqoriya match)
3. Listing kartı:
   - Foto (hovers ilə)
   - Başlıq
   - Rayon ikonu
   - "Nə istəyir" badge (məs: "Kitab istəyir")
4. Klik → Listing detalı səhifəsi
```

---

## 7. Data Model (Database Schema)

### 7.1 Əsas cədvəllər

```sql
-- USERS (Supabase Auth tərəfindən idarə olunur, biz profil əlavə edirik)
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  full_name TEXT NOT NULL,
  avatar_url TEXT,
  district TEXT NOT NULL, -- Bakı rayonu (enum: 'yasamal', 'nesimi', ...)
  phone TEXT, -- optional, OTP yox, yalnız contact üçün
  bio TEXT,
  total_barters INT DEFAULT 0,
  thumbs_up_count INT DEFAULT 0,
  thumbs_down_count INT DEFAULT 0,
  is_blocked BOOLEAN DEFAULT FALSE, -- admin tərəfindən
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- ITEMS (istifadəçinin inventarındakı əşyalar)
-- Hər əşya ya "listed" (aktiv elan), ya "private" (inventarda gizli)
CREATE TABLE items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  category TEXT NOT NULL, -- 'book' | 'clothing' | 'electronics' | ...
  condition TEXT NOT NULL, -- 'new' | 'excellent' | 'good' | 'fair' | 'used'
  district TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'private',
    -- 'private' (yalnız sahibi görür)
    -- 'listed' (aktiv listing, hamı görür)
    -- 'in_offer' (təklifin bir hissəsi, kilidlənib)
    -- 'bartered' (mübadilə tamamlanıb)
    -- 'archived' (sahibi arxivləşdirib)
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- ITEM_PHOTOS
CREATE TABLE item_photos (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  item_id UUID NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  url TEXT NOT NULL,
  position INT NOT NULL DEFAULT 0, -- 0..4 (1-5 foto)
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- LISTINGS (aktiv elan — item-in "listed" halında metadata)
-- Bir item bir vaxtda yalnız bir aktiv listing-də ola bilər
CREATE TABLE listings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  item_id UUID NOT NULL UNIQUE REFERENCES items(id) ON DELETE CASCADE,
  owner_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  want_type TEXT NOT NULL, -- 'any' | 'specific_category'
  want_category TEXT, -- want_type='specific_category' olduqda
  want_description TEXT, -- açıq mətn ("məs: Apple məhsulları")
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  closed_at TIMESTAMPTZ -- match olub closed olduqda
);

-- OFFERS (təkliflər — listing-ə qarşı)
CREATE TABLE offers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  listing_id UUID NOT NULL REFERENCES listings(id) ON DELETE CASCADE,
  offerer_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  mode TEXT NOT NULL, -- 'direct' | 'open_inventory'
  cash_addition NUMERIC(10, 2) DEFAULT 0, -- AZN
  message TEXT, -- qısa təsvir (optional)
  status TEXT NOT NULL DEFAULT 'pending',
    -- 'pending' (gözləyir)
    -- 'accepted' (qəbul olunub → match)
    -- 'rejected' (rədd edilib)
    -- 'withdrawn' (təklif sahibi geri çəkdi)
    -- 'expired' (30 gün hərəkətsiz)
  created_at TIMESTAMPTZ DEFAULT NOW(),
  responded_at TIMESTAMPTZ
);

-- OFFER_ITEMS (junction — bir təklifdə 1-3 əşya ola bilər)
CREATE TABLE offer_items (
  offer_id UUID NOT NULL REFERENCES offers(id) ON DELETE CASCADE,
  item_id UUID NOT NULL REFERENCES items(id) ON DELETE CASCADE,
  selected_by_owner BOOLEAN DEFAULT FALSE, -- open_inventory rejimində listing sahibi seçdi mi
  PRIMARY KEY (offer_id, item_id)
);

-- INVENTORY_ACCESS (open_inventory rejimi üçün icazə)
-- B (offerer) öz inventarını A (listing owner)-a açır
CREATE TABLE inventory_access (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  offer_id UUID NOT NULL REFERENCES offers(id) ON DELETE CASCADE,
  inventory_owner_id UUID NOT NULL REFERENCES profiles(id),
  viewer_id UUID NOT NULL REFERENCES profiles(id),
  expires_at TIMESTAMPTZ NOT NULL, -- adətən offer status-undan asılı
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- MATCHES (qəbul olunmuş təkliflər)
CREATE TABLE matches (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  offer_id UUID NOT NULL UNIQUE REFERENCES offers(id) ON DELETE CASCADE,
  listing_id UUID NOT NULL REFERENCES listings(id),
  user_a_id UUID NOT NULL REFERENCES profiles(id), -- listing owner
  user_b_id UUID NOT NULL REFERENCES profiles(id), -- offerer
  status TEXT NOT NULL DEFAULT 'active',
    -- 'active' (chat aktiv, razılaşma gözlənilir)
    -- 'agreed' (hər iki tərəf təsdiqlədi)
    -- 'completed' (rating-lər verilib)
    -- 'cancelled' (hər hansı tərəf ləğv etdi)
  agreed_by_a BOOLEAN DEFAULT FALSE,
  agreed_by_b BOOLEAN DEFAULT FALSE,
  agreed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- CHAT_THREADS (1 match → 1 thread)
CREATE TABLE chat_threads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  match_id UUID NOT NULL UNIQUE REFERENCES matches(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  last_message_at TIMESTAMPTZ DEFAULT NOW()
);

-- CHAT_MESSAGES
CREATE TABLE chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  thread_id UUID NOT NULL REFERENCES chat_threads(id) ON DELETE CASCADE,
  sender_id UUID NOT NULL REFERENCES profiles(id),
  type TEXT NOT NULL, -- 'text' | 'image' | 'location' | 'system'
  content TEXT, -- text üçün
  image_url TEXT, -- image üçün
  location_lat NUMERIC(10, 6), -- location üçün
  location_lng NUMERIC(10, 6),
  location_label TEXT,
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RATINGS (barter tamamlandıqdan sonra)
CREATE TABLE ratings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  match_id UUID NOT NULL REFERENCES matches(id) ON DELETE CASCADE,
  rater_id UUID NOT NULL REFERENCES profiles(id),
  ratee_id UUID NOT NULL REFERENCES profiles(id),
  thumbs TEXT NOT NULL, -- 'up' | 'down'
  comment TEXT, -- optional
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (match_id, rater_id) -- bir match-də bir nəfər bir dəfə
);

-- REPORTS (şikayətlər)
CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reporter_id UUID NOT NULL REFERENCES profiles(id),
  target_type TEXT NOT NULL, -- 'profile' | 'listing' | 'item'
  target_id UUID NOT NULL,
  reason TEXT NOT NULL, -- 'fake_item' | 'abusive' | 'spam' | 'other'
  description TEXT,
  status TEXT NOT NULL DEFAULT 'pending', -- 'pending' | 'reviewed' | 'dismissed' | 'action_taken'
  reviewed_by UUID REFERENCES profiles(id),
  reviewed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- BLOCKS (istifadəçi bloklamaları)
CREATE TABLE blocks (
  blocker_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  blocked_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (blocker_id, blocked_id)
);

-- NOTIFICATIONS (in-app)
CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  type TEXT NOT NULL,
    -- 'new_offer' | 'offer_accepted' | 'offer_rejected'
    -- 'match_created' | 'new_message' | 'agreement_pending'
    -- 'rating_request' | 'inventory_opened'
  payload JSONB NOT NULL, -- {offer_id, listing_id, ...}
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 7.2 Indekslər (performance üçün)

```sql
CREATE INDEX idx_listings_active ON listings (is_active, created_at DESC) WHERE is_active = TRUE;
CREATE INDEX idx_items_owner_status ON items (owner_id, status);
CREATE INDEX idx_offers_listing_status ON offers (listing_id, status);
CREATE INDEX idx_offers_offerer_status ON offers (offerer_id, status);
CREATE INDEX idx_chat_messages_thread ON chat_messages (thread_id, created_at DESC);
CREATE INDEX idx_notifications_user_unread ON notifications (user_id, is_read, created_at DESC);

-- Full-text search (Postgres GIN indeksi)
CREATE INDEX idx_items_search ON items USING GIN (to_tsvector('simple', title || ' ' || COALESCE(description, '')));
```

### 7.3 Row Level Security (RLS) Siyasətləri

Supabase RLS — istifadəçilər yalnız öz məlumatlarına və ya açıq məlumatlara baxa bilər.

**Nümunələr:**

```sql
-- Items: hər kəs 'listed' əşyaları görə bilər, sahibi öz hamısını görə bilər
ALTER TABLE items ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Public listings are visible" ON items
  FOR SELECT USING (status = 'listed');

CREATE POLICY "Owners see all their items" ON items
  FOR SELECT USING (auth.uid() = owner_id);

CREATE POLICY "Owners modify their items" ON items
  FOR ALL USING (auth.uid() = owner_id);

-- Inventory access: offerer əşyalarını listing owner görə bilər (icazə müddətində)
CREATE POLICY "Inventory access via permission" ON items
  FOR SELECT USING (
    EXISTS (
      SELECT 1 FROM inventory_access ia
      WHERE ia.inventory_owner_id = items.owner_id
        AND ia.viewer_id = auth.uid()
        AND ia.expires_at > NOW()
    )
  );

-- Chat: yalnız match iştirakçıları
CREATE POLICY "Match participants see chat" ON chat_messages
  FOR SELECT USING (
    thread_id IN (
      SELECT ct.id FROM chat_threads ct
      JOIN matches m ON m.id = ct.match_id
      WHERE m.user_a_id = auth.uid() OR m.user_b_id = auth.uid()
    )
  );
```

---

## 8. UI / UX Strukturu

### 8.1 Səhifə xəritəsi (Routes)

```
/ ........................... Ana səhifə (Feed)
/auth/signin ................. Giriş
/auth/signup ................. Qeydiyyat
/auth/onboarding ............. İlk qurulum
/listing/[id] ................ Listing detalı
/listing/new ................. Yeni listing yarat
/listing/edit/[id] ........... Listing redaktə et
/inventory ................... Mənim inventarım
/inventory/item/new .......... Yeni əşya əlavə et
/offers/sent ................. Göndərdiyim təkliflər
/offers/received ............. Aldığım təkliflər
/offers/[id] ................. Təklif detalı
/matches ..................... Match-lərim (chat siyahısı)
/chat/[match_id] ............. Chat
/profile/me .................. Mənim profilim
/profile/[user_id] ........... Başqasının profili
/notifications ............... Bütün bildirişlər
/settings .................... Profil ayarları
/admin ....................... Admin panel (yalnız admin)
```

### 8.2 Mobile-first naviqasiya

**Mobile (sm/md breakpoint):**
- Bottom tab bar (5 ikon):
  1. 🏠 Ana səhifə (Feed)
  2. 🔍 Axtarış
  3. ➕ Yeni listing (vurğulanmış, ortada)
  4. 💬 Chat
  5. 👤 Profil

**Desktop (lg+ breakpoint):**
- Top navbar:
  - Logo (sol)
  - Axtarış bar (mərkəz, geniş)
  - Linklər: Feed | Mənim üçün | İnventar | Bildirişlər | Profil
  - "+ Elan əlavə et" düyməsi

### 8.3 Dizayn prinsipləri

- **Mobile-first:** Bütün ekran ölçüləri 375px-dən başlayaraq dizayn edilir
- **Dark mode dəstəyi:** Tailwind `dark:` prefix-i ilə (V2-də user toggle)
- **Foto dominantlıq:** Listing kartlarında foto 70% sahə tutur
- **Aşağı friksiyа:** Kritik aksiyalar 1-2 click-də olmalıdır
- **Etibar siqnalları görünməlidir:** Hər user adının yanında rating (12 barter • 92% 👍)

### 8.4 Komponent kitabxanası (shadcn/ui üzərində)

- Button, Input, Textarea, Select, Checkbox, Radio
- Dialog, Drawer, Sheet (modallar)
- Card, Badge, Avatar
- Tabs, Accordion
- Toast (notifications)
- DropdownMenu, ContextMenu
- Form (React Hook Form integration)
- ImageUploader (custom — 1-5 foto, drag & drop)
- ListingCard (custom)
- OfferCard (custom)
- ChatBubble (custom)
- RatingBadge (custom)

---

## 9. Təhlükəsizlik və Etibarlılıq

### 9.1 Authentication
- Supabase Auth: bcrypt parol hash, JWT session token
- OAuth: Google (Supabase native dəstək)
- Session: HTTPOnly cookies, 7 gün
- "Forget password" — email link əsaslı reset

### 9.2 Data Protection
- Row Level Security (RLS) bütün cədvəllərdə aktivdir
- Foto upload: file type validation (magic bytes), max 5MB
- Foto URL-ləri public (CDN), amma upload yalnız authenticated user
- SQL Injection: Supabase client parameterized queries
- XSS: React default escape + DOMPurify məlumat çıxışında

### 9.3 Rate Limiting
- Listing yaratma: 5/saat per user
- Təklif göndərmə: 20/saat per user
- Chat mesaj: 60/dəqiqə per user
- Auth: 5 uğursuz cəhd / 15 dəq → IP block

### 9.4 Spam və saxta hesab müdafiəsi
- MVP-də: report-əsaslı (manual)
- Email verifikasiyası: Supabase default (email link)
- V2: AI moderation (OpenAI Moderation API), telefon OTP

### 9.5 Foto moderasiyası
- MVP-də manual (report → admin baxır)
- Listing yaradanda heç bir avtomatik check yox (sürət üçün)

### 9.6 Privacy
- Telefon nömrəsi profilcə default gizli
- Match olmadan istifadəçi tam adı görünmür ("Anar M.")
- Match olduqdan sonra tam ad + chat aktiv

---

## 10. Bildiriş Strategiyası

### 10.1 Hadisələr və kanallar

| Hadisə | In-app | Email | Səbəb |
|--------|--------|-------|-------|
| Yeni təklif gəldi | ✅ | ✅ | Kritik — istifadəçi bilmək istəyir |
| Təklif qəbul/rədd edildi | ✅ | ✅ | Vacib geri-bildirim |
| Match yarandı (chat açıldı) | ✅ | ✅ | Yüksək engagement anı |
| Yeni chat mesajı | ✅ | ❌ | Email spam olar |
| Razılaşma təsdiqlənməsi gözlənilir (24s sonra) | ✅ | ✅ | Rating üçün vacib |
| Rating xatırlatması (24s sonra) | ✅ | ✅ | Reytinq sistemini canlı saxlayır |
| İnventarına icazə açıldı | ✅ | ✅ | open_inventory rejimi üçün |

### 10.2 Email şablonları (Resend ilə)

- Hər email: marka logo + qısa mətn + CTA düyməsi
- Footer: "Bildirişləri ayarlardan idarə et"
- Hər istifadəçi profil ayarlarında hansı email-ləri istədiyini toggle edə bilər

---

## 11. MVP Əhatə (Scope)

### MVP-də OLAN (V1.0)

#### Auth & Profil
- ✅ Email/parol qeydiyyat
- ✅ Google OAuth
- ✅ Profil səhifəsi (foto, ad, rayon, bio, telefon)
- ✅ Profil redaktə

#### Listing & Inventar
- ✅ İnventar səhifəsi (private əşyalar)
- ✅ Listing yaratma (1-5 foto, başlıq, kateqoriya, vəziyyət, təsvir, want)
- ✅ Listing redaktə / silmə / bağlama
- ✅ Listing detal səhifəsi

#### Discovery
- ✅ Feed (xronoloji)
- ✅ Kateqoriya tab-ları
- ✅ Axtarış (full-text)
- ✅ Filtrlər (rayon, vəziyyət)
- ✅ "Mənim üçün" tab-ı (sadə match)

#### Təkliflər
- ✅ 3 təklif rejimi (direct / open_inventory / cash addition)
- ✅ Təklifləri görüntüləmə (sent / received)
- ✅ Qəbul / Rədd / Geri çəkmə

#### Chat
- ✅ Realtime chat (text, şəkil, yer, sistem mesajları)
- ✅ Razılaşma təsdiqlə düyməsi
- ✅ Chat siyahısı

#### Rating
- ✅ 👍 / 👎 + optional şərh
- ✅ Profil rating göstərici

#### Safety
- ✅ Report (listing, profile)
- ✅ Block
- ✅ Admin panel (sadə dashboard)

#### Bildirişlər
- ✅ In-app notification center
- ✅ Email notifications (vacib hadisələr)
- ✅ Notification settings

### MVP-də OLMAYAN (V2+)

#### Növbəti versiya (V2)
- 🔜 Tinder-vari swipe match (Auto-match modeli — A wants what B has, B has what A wants)
- 🔜 Web push notifications
- 🔜 Telefon OTP təsdiqi (real verified badge)
- 🔜 SMS bildirişləri
- 🔜 Recommendation algorithm (gerçək smart feed)
- 🔜 Trending / Popular listings
- 🔜 Saved searches / xəbərdarlıqlar
- 🔜 Map view (Bakı xəritəsində listing-lər)
- 🔜 Voice mesajlar
- 🔜 Çoxdilli interfeys (RU, EN)
- 🔜 Mobile native app (React Native / Expo)
- 🔜 AI foto moderasiyası
- 🔜 Disputes (mübahisə) həll sistemi

#### Sonraki versiyalar (V3+)
- 🔜 Şəhərlər arası genişlənmə (Gəncə, Sumqayıt və s.)
- 🔜 ID təsdiqi (passport)
- 🔜 Premium hesablar (boost listing, daha çox foto)
- 🔜 Kargo inteqrasiyası
- 🔜 Saxla / wishlist
- 🔜 Listing analytics (görüntü sayı, click rate)

---

## 12. Uğur Metrikaları (Success Metrics)

### MVP fazasında izləniləcək KPI-lar (3 ay sonra)

#### Engagement
- **Aktiv istifadəçi:** 500-1000 MAU (monthly active users)
- **DAU/MAU ratio:** >15% (real engagement göstəricisi)
- **Ortalama session:** >5 dəqiqə

#### Marketplace fəaliyyəti
- **Aktiv listing-lər:** >300 (eyni anda)
- **Yeni listing/gün:** >10
- **Təklif/listing ratio:** >1.5 (hər listing-ə ortalama 1.5+ təklif)
- **Qəbul olunan təkliflər:** >40%
- **Tamamlanmış barter/ay:** >50

#### Retention
- **D1 retention:** >40%
- **D7 retention:** >20%
- **D30 retention:** >10%

#### Keyfiyyət
- **Ortalama rating:** >85% 👍
- **Report nisbəti:** <5% listing-lər
- **Saxta hesab nisbəti:** <2%

---

## 13. Risklər və Açıq Məsələlər

### Risklər

| Risk | Təsir | Ehtimal | Azaldıcı tədbir |
|------|-------|---------|-----------------|
| Density problemi (az istifadəçi → az listing → az təklif) | Yüksək | Orta | İlk 100 istifadəçini Bakının kiçik bir icmasından (məs. universitet) cəlb et |
| Saxta əşyalar / fırıldaq | Orta | Orta | Report sistemi + manual moderasiya, görüş təşviqi (kargo deyil) |
| İstifadəçilər WhatsApp-a keçir, platformu tərk edir | Orta | Yüksək | In-app chat keyfiyyətli olmalıdır, telefon nömrəsi ilkin paylaşılmamalıdır |
| Spam hesab yaradan və ya təhqir | Orta | Orta | Email verifikasiyası + report + block + admin panel |
| Coğrafi məhdudiyyətdən çıxmaq istəyi | Aşağı | Aşağı | V2-də şəhər seçimi əlavə et |
| Hosting xərcləri istifadəçi sayı ilə artır | Aşağı | Aşağı | MVP-də pulsuz tier, sonra Pro plan ($25/ay) — bir neçə premium feature ilə qarşılana bilər |

### Açıq Məsələlər (Open Questions)

1. **Layihə adı:** "Veral" işləyir, amma rəsmi marka olaraq qalsın? Domain: veral.az / veral.com?
2. **Logo / brand:** İlk versiya sadə text logo (Tailwind ilə) olsun, sonra dizayner?
3. **Admin necə login olur?** Supabase profil-də `is_admin` flag-i + `/admin` route-da check
4. **Listing müddəti:** Aktiv listing-in son istifadə tarixi varmı? (məs. 60 gün sonra avtomatik bağlansın?) Tövsiyəm: bəli, 60 gün.
5. **Daimi bağlanmış listing-lər saxlanılır?** Bəli — istatistika və profil tarixçəsi üçün.
6. **Foto sıxlaşdırması (compression) tərəfindən?** Client-side (browser) olsun? Yoxsa Supabase Edge Function ilə server-side?
7. **PWA (Progressive Web App) MVP-yə daxildirmi?** Tövsiyəm: hə — sadə manifest.json + service worker + icon = istifadəçi telefonun ana ekranına quraşdıra bilər. 1-2 saatlıq iş.

---

## 14. Növbəti Addımlar

1. **✅ Bu sənəd yaradıldı və təsdiq gözlənilir**
2. **🔜 Spec review:** Spec-document-reviewer subagent ilə yoxla
3. **🔜 İstifadəçi təsdiqi:** Bu sənədi nəzərdən keçir, dəyişikliklər tələb et
4. **🔜 Implementation plan:** Writing-plans skill ilə tam implementasiya planı yarat
   - Faza 1: Auth + Profil (1-2 həftə)
   - Faza 2: İnventar + Listing + Foto upload (2 həftə)
   - Faza 3: Discovery + Search (1 həftə)
   - Faza 4: Təkliflər (2 həftə)
   - Faza 5: Match + Chat (2 həftə)
   - Faza 6: Rating + Safety + Admin (1 həftə)
   - Faza 7: Bildirişlər (1 həftə)
   - Faza 8: Polish + Deploy (1 həftə)
   - **Cəmi: ~10-11 həftə (2.5-3 ay)**

---

**Sənədin sonu**

*Bu sənəd canlı sənəddir — implementasiya zamanı yaranacaq qərarlar buraya əlavə ediləcək.*
