# Veral

> Bakıda foto əsaslı barter marketplace platforması.

**Status:** 🚧 Dizayn fazası (MVP) — implementasiya tezliklə başlayacaq.

---

## Layihə haqqında

**Veral** — istifadəçilərin əşyalarının fotolarını paylaşdığı, qarşılığında foto formatında təkliflər aldığı və mübadilə üçün match olduğu **barter** platformasıdır.

- 📸 Foto əsaslı listing və təkliflər
- 🔄 Yalnız barter (pul yalnız əlavə kimi)
- 💬 Match-dən sonra in-app chat
- ⭐ Razılaşma sonrası rating sistemi
- 🏙️ Bakı şəhərinə fokuslanmış (rayonlar üzrə filter)

## Texnoloji Stack

| Layer | Texnologiya |
|-------|-------------|
| Frontend | Next.js 16 (App Router) + TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Backend | Supabase (Postgres + Auth + Storage + Realtime) |
| Email | Resend |
| Hosting | Vercel |
| Forms | React Hook Form + Zod |
| State | React Query + Zustand |

## Sənədlər

- 📄 [Dizayn sənədi (2026-05-09)](docs/superpowers/specs/2026-05-09-veral-barter-marketplace-design.md)

## Lokal qurulum

> ⚠️ Layihə hələ scaffold edilməyib. Implementasiya planı hazırlandıqdan sonra bu bölmə yenilənəcək.

```bash
# Yaxın gələcəkdə
npm install
npm run dev
```

## MVP Roadmap

- [ ] **Faza 1:** Auth + Profil (1-2 həftə)
- [ ] **Faza 2:** İnventar + Listing + Foto upload (2 həftə)
- [ ] **Faza 3:** Discovery + Search (1 həftə)
- [ ] **Faza 4:** Təkliflər (2 həftə)
- [ ] **Faza 5:** Match + Chat (2 həftə)
- [ ] **Faza 6:** Rating + Safety + Admin (1 həftə)
- [ ] **Faza 7:** Bildirişlər (1 həftə)
- [ ] **Faza 8:** Polish + Deploy (1 həftə)

**Cəmi MVP müddəti:** ~10-11 həftə (2.5-3 ay)

## Lisenziya

Hələ təyin edilməyib (Private/Proprietary).
