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

- 📄 [Layihə sənədi](docs/project.md)

## Lokal qurulum

> ⚠️ Layihə hələ scaffold edilməyib. Implementasiya planı hazırlandıqdan sonra bu bölmə yenilənəcək.

```bash
# Yaxın gələcəkdə
npm install
npm run dev
```

## MVP Roadmap

- [ ] **Faza 1:** Auth + Profil
- [ ] **Faza 2:** İnventar + Listing + Foto upload
- [ ] **Faza 3:** Discovery + Search
- [ ] **Faza 4:** Təkliflər
- [ ] **Faza 5:** Match + Chat
- [ ] **Faza 6:** Rating + Safety + Admin
- [ ] **Faza 7:** Bildirişlər
- [ ] **Faza 8:** Polish + Deploy

## Lisenziya

Hələ təyin edilməyib (Private/Proprietary).
