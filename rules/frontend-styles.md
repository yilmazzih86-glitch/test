---
paths:
  - "src/**/*.module.css"
  - "src/styles/**"
---

# Frontend Stil Kuralları — CSS ve Glassmorphism

Bu kurallar tüm CSS dosyaları ve stil tanımları için geçerlidir.

> **KRİTİK:** Bu projede SCSS/SASS KULLANILMAZ. `.scss`, `.sass` uzantılı dosya oluşturmak ve `@use`, `@import` (SASS syntax) yazmak kesinlikle yasaktır.

---

## 1. CSS Dosya Yapısı

```
src/styles/
└── globals.css     # Global reset, tipografi ve tüm design token'lar (:root)
```

Bileşen stilleri:

```
src/components/ui/
├── Button.tsx
├── Button.module.css       ✅ Doğru uzantı
src/components/features/
├── LeadCard.tsx
└── LeadCard.module.css     ✅ Doğru uzantı
```

- Global stil dosyası yalnızca `globals.css`'dir. `_variables.scss`, `_mixins.scss`, `globals.scss` gibi dosyalar bu projede **yoktur ve oluşturulamaz.**
- Bileşen stilleri `ComponentName.module.css` formatındadır.
- `@import` ile başka CSS dosyası dahil etme — her modül bağımsızdır, token'lar `:root`'tan gelir.

---

## 2. Design Token'lar — CSS Custom Properties

Tüm görsel değerler `src/styles/globals.css` içindeki `:root` bloğunda tanımlı CSS custom properties'tir. Bileşen CSS Module'lerinde `var()` ile kullanılır. **Hardcode değer YASAKTIR.**

```css
/* src/styles/globals.css */
:root {
  /* Arka planlar */
  --bg-primary: #1C1C1C;
  --bg-secondary: #252525;
  --bg-elevated: #2A2A2A;

  /* Ana renkler */
  --color-primary: #5A20CB;
  --color-primary-hover: #7B3FE4;
  --color-accent: #FF6B35;
  --color-accent-hover: #FF8555;

  /* Durum renkleri */
  --color-success: #22C55E;
  --color-warning: #F59E0B;
  --color-error: #EF4444;

  /* Metin */
  --color-text: #FFFFFF;
  --color-text-secondary: rgba(255, 255, 255, 0.7);
  --color-text-muted: rgba(255, 255, 255, 0.4);

  /* Glassmorphism */
  --glass-bg: rgba(255, 255, 255, 0.05);
  --glass-bg-hover: rgba(255, 255, 255, 0.08);
  --glass-border: rgba(255, 255, 255, 0.1);
  --glass-blur: 12px;

  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;

  /* Border Radius */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  /* Tipografi */
  --font-heading: 'Sora', sans-serif;
  --font-body: 'Inter', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;

  /* Geçişler */
  --transition-fast: 150ms ease;
  --transition-base: 250ms ease;
  --transition-slow: 400ms ease;

  /* Breakpoint'ler (media query'de kullanılamaz, referans için) */
  /* mobile: 480px | tablet: 768px | desktop: 1024px | wide: 1440px */
}
```

Yeni bir token gerekiyorsa önce `:root` bloğuna ekle, sonra `var()` ile kullan. Hiçbir `.module.css` dosyasında ham renk, spacing veya font değeri yazılmaz.

---

## 3. Glassmorphism — Standart CSS Desenleri

SCSS mixin'leri olmadığı için Glassmorphism cam efekti her `.module.css` dosyasında `var()` ile doğrudan yazılır:

```css
/* ✅ DOĞRU — Glassmorphism kart */
.card {
  background: var(--glass-bg);
  backdrop-filter: blur(var(--glass-blur));
  -webkit-backdrop-filter: blur(var(--glass-blur));
  border: 1px solid var(--glass-border);
  border-radius: var(--radius-md);
  transition: background var(--transition-base), border-color var(--transition-base);
}

.card:hover {
  background: var(--glass-bg-hover);
  border-color: var(--color-primary);
}

/* ❌ YASAK — Hardcode değerler */
.card {
  background: rgba(255, 255, 255, 0.05); /* var(--glass-bg) kullan */
  border-radius: 12px;                   /* var(--radius-md) kullan */
}
```

Sık kullanılan Glassmorphism desenleri tekrarlanacak — bu normaldir. SCSS mixin gibi bir soyutlama mekanizması yoktur; CSS custom properties yeterli tutarlılığı sağlar.

---

## 4. CSS Module Sınıf İsimlendirme

```css
/* ✅ DOĞRU — camelCase class isimleri (JS'de kolay erişim) */
.card { ... }
.cardHeader { ... }
.cardTitle { ... }
.cardActions { ... }
.isActive { ... }
.isDisabled { ... }
.hasError { ... }

/* ❌ YASAK — BEM veya kebab-case */
.card__header { ... }    /* BEM gereksiz */
.card-header { ... }     /* styles['card-header'] zorunlu kılar */
.Card--active { ... }    /* Tutarsız */
```

Durum class'ları `is` veya `has` prefix'i ile başlar: `isActive`, `isOpen`, `hasError`, `isCompact`.

---

## 5. Mobile-First Responsive Tasarım

Stiller önce mobil için yazılır, ardından `min-width` media query'leri ile büyük ekranlara genişletilir:

```css
/* ✅ DOĞRU — Mobile-first */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
}

@media (min-width: 768px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* ❌ YANLIŞ — Desktop-first (max-width) */
.grid {
  grid-template-columns: repeat(3, 1fr);
}
@media (max-width: 768px) {
  .grid { grid-template-columns: 1fr; }
}
```

---

## 6. Animasyonlar

Basit geçişler CSS `transition` ve `animation` ile yapılır. Karmaşık sekanslar için Framer Motion kullanılabilir:

```css
/* CSS transition (basit durumlar) */
.button {
  transition: background var(--transition-fast), transform var(--transition-fast);
}

.button:hover {
  background: var(--color-primary-hover);
  transform: translateY(-1px);
}

/* CSS keyframe (tekrarlayan animasyonlar) */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}

.panel {
  animation: fadeIn var(--transition-base) ease forwards;
}
```

---

## 7. Nesting Sınırı

CSS nesting (modern CSS'de desteklenir) kullanılıyorsa maksimum **2 seviye** ile sınırlı tut:

```css
/* ✅ DOĞRU — 2 seviye */
.card {
  padding: var(--space-lg);

  & .title {
    font-family: var(--font-heading);
  }
}

/* ❌ YASAK — 3+ seviye */
.card {
  & .header {
    & .title {
      & .icon { ... } /* Çok derin */
    }
  }
}
```

Derin nesting gerekiyorsa bileşeni alt bileşenlere böl.

---

## 8. Kesin Yasaklar

1. **SCSS/SASS KULLANIMI KESİNLİKLE YASAKTIR.** `.scss`, `.sass` uzantılı dosya oluşturulamaz.
2. **Tailwind CSS utility class'ları YASAKTIR.**
3. **Hardcode renk, spacing veya font değeri YASAKTIR.** Her değer `var(--...)` ile gelir.
4. **`!important` YASAKTIR** (yalnızca 3. parti kütüphane override'larında, yorum ile gerekçelendirilmiş olarak kabul edilir).
5. **Inline `style` prop'u YASAKTIR** (yalnızca dinamik hesaplanmış değerler — örn: sürükle-bırak pozisyonu — için kabul edilir, yorum ile gerekçelendirilmelidir).
6. **Global CSS class'ı bileşen içinde kullanmak YASAKTIR.** Her bileşen yalnızca kendi Module class'larını kullanır.
7. **`@import` ile başka CSS dosyası dahil etmek YASAKTIR.** Token'lar `:root`'tan `var()` ile gelir.
