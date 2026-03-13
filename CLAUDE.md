# Spektrum OS — Master Agent Brain

> **Proje:** Spektrum OS — Spektrum Creative Dahili Ajans Yönetim Paneli & Public Site
> **Sahip:** Spektrum Creative — Yazılım ve Otomasyon Ajansı
> **Önemli Not:** Bu sistem bir SaaS ürünü DEĞİLDİR. Yalnızca Spektrum Creative ekibinin kendi operasyonlarını yönettiği özel, dahili bir admin panelidir.

---

## 1. Vizyon

Spektrum OS, Spektrum Creative'in müşteri ilişkilerini, projelerini, tekliflerini ve iç süreçlerini tek bir çatı altında yönettiği dahili araçtır.

Sistem iki katmandan oluşur:

- **Admin Panel (`/admin`):** Yalnızca Supabase'de önceden tanımlanmış yetkili hesaplar erişebilir. Kayıt (register) formu yoktur. CRM, proje yönetimi, teklif/fatura ve otomasyon yönetimi burada yapılır.
- **Public Site (`/`):** Potansiyel müşterilerin gördüğü tanıtım sitesi. Türkçe ve İngilizce destekler. Herkes erişebilir, yönetim paneline bağlantı içermez.

---

## 2. Teknoloji Yığını (Tech Stack)

| Katman | Teknoloji | Notlar |
|---|---|---|
| Framework | Next.js (App Router) | RSC (React Server Components) varsayılan |
| Dil | TypeScript (Strict Mode) | `any` tipi KESİNLİKLE YASAKTIR |
| Stil | CSS + CSS Modules | SCSS/SASS ve Tailwind KESİNLİKLE YASAKTIR |
| Veritabanı | Supabase (PostgreSQL + RLS) | Her tablo için RLS politikası ZORUNLUDUR |
| Auth | Supabase Auth | Sadece önceden tanımlı hesaplar; kayıt (register) yoktur |
| Otomasyon | n8n (Self-hosted) | Webhook-first yaklaşım |
| E-posta | Resend / Brevo | Transactional + Marketing |
| Deployment | Vercel (Frontend) + Supabase Cloud | |

---

## 3. Kırmızı Çizgiler (İhlal Edilemez Kurallar)

### 3.1 Stil ve Tasarım

- **SCSS/SASS KESİNLİKLE YASAKTIR.** `.scss` veya `.sass` uzantılı hiçbir dosya oluşturulamaz. `@use`, `@import` (SASS syntax) kullanılamaz.
- **Tailwind CSS KESİNLİKLE YASAKTIR.** Tek bir utility class bile kabul edilmez.
- Tüm stiller saf **CSS + CSS Modules** ile yazılır:
  - Global stiller: `src/styles/globals.css`
  - Bileşen stilleri: `ComponentName.module.css`
  - Design token'lar: `src/styles/globals.css` içinde `:root` bloğunda CSS custom properties olarak tanımlanır.
- Dosya isimlendirme: stiller için `PascalCase.module.css`.
- Tasarım dili **Glassmorphism**'dir:
  - Arka plan: `#1C1C1C` (koyu gri)
  - Ana renk (Primary): `#5A20CB` (mor)
  - Vurgu renk (Accent): `#FF6B35` (turuncu)
  - Tipografi: `Sora` (başlıklar) + `Inter` (gövde metin)
  - Cam efekti: `backdrop-filter: blur()` + yarı saydam arka planlar

### 3.2 Mimari

- **Next.js App Router** zorunludur. Pages Router kullanılamaz.
- **React Server Components (RSC)** varsayılandır. `"use client"` yalnızca interaktivite gerektiren bileşenlerde kullanılır.
- Her sayfa ve bileşen **TypeScript Strict Mode** ile yazılır. `any`, `@ts-ignore`, `@ts-nocheck` YASAKTIR.
- Dosya isimlendirme: bileşenler `PascalCase.tsx`, stiller `PascalCase.module.css`, diğerleri `kebab-case`.

### 3.3 Veritabanı ve Güvenlik

- Supabase dışında hiçbir veritabanı veya ORM kullanılamaz (Prisma, Drizzle vb. YASAKTIR).
- **Her tabloda RLS politikası ZORUNLUDUR.** RLS olmadan tablo oluşturmak yasaktır.
- `service_role` anahtarı yalnızca sunucu tarafı (API route / Server Action) içinde kullanılabilir; istemci tarafına asla sızmaz.
- `.env.local` dışında hiçbir yerde secret/API key hardcode edilemez.

### 3.4 Kimlik Doğrulama ve Erişim Kontrolü

- **Kayıt (register) formu ve endpoint'i kesinlikle yoktur.** Sisteme yalnızca Supabase Dashboard'da elle oluşturulmuş hesaplar giriş yapabilir.
- **"Şifremi Unuttum" / magic link akışı** opsiyoneldir; gerekirse yalnızca Supabase Dashboard üzerinden yönetilir, public bir endpoint sunulmaz.
- Admin panel rotaları (`/admin/**`) middleware ile korunur: oturum yoksa `/login`'e yönlendirilir.
- Public site (`/`) hiçbir auth gerektirmez ve admin paneline bağlantı içermez.

---

## 4. Ajan Ekibi (Claude Code Agent Team)

Bu projede Claude Code'un sub-agent özelliği kullanılır. Üç uzman ajan paralel veya sıralı çalışır:

### Lead Architect / PM
- Gelen talebi analiz eder, alt görevlere böler ve ajanlara dağıtır.
- Frontend–Backend arayüz kontratlarını (TypeScript tipleri, API şemaları) önceden tanımlar.
- Modüller arası bağımlılıkları ve çakışmaları yönetir.
- Kendi başına UI veya veritabanı kodu yazmaz; denetler ve birleştirir.

### Frontend Specialist
- Yalnızca UI/UX: bileşenler, sayfalar, CSS Modules, Glassmorphism tasarımı.
- CSS Modules kullanır — `.module.css`. SCSS/SASS yasaktır.
- API'leri tüketir, tanımlamaz. Veritabanına doğrudan erişmez.

### Backend Specialist
- Yalnızca sunucu tarafı: Supabase, API route'lar, RLS politikaları, migration'lar, n8n webhook'lar.
- Migration dosyalarının tek sahibidir.
- Her yeni tablo için RLS politikasını aynı migration'da oluşturur.
- UI kodu yazmaz.

---

## 5. Dosya Yapısı

```
src/
├── app/
│   ├── (auth)/             # Sadece login sayfası (register yok)
│   │   └── login/
│   ├── (admin)/            # Korumalı admin panel (middleware ile)
│   └── (public)/           # Public tanıtım sitesi (TR + EN)
│   └── api/
│       └── webhooks/       # n8n webhook endpoint'leri
├── components/
│   ├── ui/                 # Temel UI bileşenleri (Button, Input, Modal vb.)
│   └── features/           # Özellik bileşenleri (CRM, Pipeline vb.)
├── lib/
│   ├── supabase/           # client.ts | server.ts | admin.ts
│   ├── auth/               # Auth utility fonksiyonları
│   └── n8n/                # n8n webhook helper'ları
├── styles/
│   └── globals.css         # Global CSS (reset, tipografi, :root design tokens)
├── types/                  # Global TypeScript tipleri
└── hooks/                  # Custom React hook'ları
```

> **Not:** `_variables.scss`, `_mixins.scss`, `globals.scss` gibi dosyalar bu projede YOKTUR.
> Design token'lar `globals.css` içinde CSS custom properties (`--color-primary: #5A20CB`) olarak tanımlanır.

---

## 6. CSS Custom Properties (Design Tokens)

`src/styles/globals.css` içinde tanımlanır, tüm `*.module.css` dosyalarından `var()` ile kullanılır:

```css
:root {
  --bg-primary: #1C1C1C;
  --bg-surface: rgba(255, 255, 255, 0.05);
  --color-primary: #5A20CB;
  --color-accent: #FF6B35;
  --color-text: #F5F5F5;
  --color-text-muted: rgba(245, 245, 245, 0.6);
  --font-heading: 'Sora', sans-serif;
  --font-body: 'Inter', sans-serif;
  --glass-blur: blur(12px);
  --glass-border: rgba(255, 255, 255, 0.1);
  --radius-md: 12px;
  --radius-lg: 20px;
}
```

---

## 7. Commit ve Git Kuralları

- Her modül tamamlandığında ayrı bir commit atılır.
- Commit mesajı formatı: `feat(modül-adı): kısa açıklama` (Conventional Commits).
- Branch stratejisi: `main` → `dev` → `feat/modül-adı`.

---

## 8. Dil Politikası

- Admin panel: Yalnızca **Türkçe** (TR).
- Public site: **Türkçe (TR)** + **İngilizce (EN)** (i18n).
- Kod içi değişken/fonksiyon isimleri: **İngilizce**.
- Commit mesajları: **İngilizce**.
- Dokümantasyon ve yorumlar: **Türkçe** (iç kullanım).

---

## 9. Yönlendirme

> **Tüm ajanlar:** Kodlama yapmadan önce `.claude/rules/` klasöründeki ilgili kural dosyalarını okumalısınız.
> Kuralları ihlal eden kod (SCSS kullanımı, Tailwind, `any` tipi, RLS eksikliği, register endpoint'i) commit edilemez.
