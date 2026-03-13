---
paths:
  - "src/components/**"
  - "src/app/**/page.tsx"
  - "src/app/**/layout.tsx"
---

# Frontend Bileşen Kuralları

Bu kurallar React bileşenleri ve sayfa dosyaları için geçerlidir.

---

## 1. React Server Components (RSC) Varsayılanı

Next.js App Router'da her bileşen varsayılan olarak **Server Component**'tir. `"use client"` direktifi yalnızca şu durumlarda eklenir:

**`"use client"` gerektiren durumlar:**
- `useState`, `useEffect`, `useRef` gibi React hook'ları kullanılıyorsa
- `onClick`, `onChange`, `onSubmit` gibi event handler'lar varsa
- `window`, `document`, `localStorage` gibi tarayıcı API'lerine erişiliyorsa
- Framer Motion animasyonları (`motion.div` vb.) kullanılıyorsa
- Form state yönetimi gerekiyorsa

**`"use client"` KULLANILMAYACAK durumlar:**
- Sadece veri gösterimi yapan bileşenler (statik kart, liste, tablo)
- Supabase'den sunucu tarafında veri çeken bileşenler
- Layout bileşenleri (sidebar, header — iç etkileşim bileşenleri ayrı `"use client"` dosyasına çıkarılır)
- Metadata export eden sayfalar

```typescript
// ❌ YANLIŞ — Gereksiz "use client"
"use client";
export default function LeadList({ leads }: { leads: Lead[] }) {
  return <ul>{leads.map(l => <li key={l.id}>{l.name}</li>)}</ul>;
}

// ✅ DOĞRU — Server Component olarak kalır
export default function LeadList({ leads }: { leads: Lead[] }) {
  return <ul>{leads.map(l => <li key={l.id}>{l.name}</li>)}</ul>;
}
```

**Hibrit Desen:** Büyük bir Server Component içinde küçük interaktif parçalar gerekiyorsa, interaktif kısmı ayrı bir Client Component dosyasına çıkar ve Server Component içinden import et.

---

## 2. Bileşen Props Tanımlama

Her bileşenin props'u bir `interface` ile tanımlanır. `type` alias yerine `interface` tercih edilir.

```typescript
// ✅ DOĞRU
interface LeadCardProps {
  lead: Lead;
  onDragStart?: (id: string) => void;
  isCompact?: boolean;
}

export function LeadCard({ lead, onDragStart, isCompact = false }: LeadCardProps) {
  // ...
}
```

Kurallar:
- Props interface ismi: `BileşenAdıProps` (örn: `PipelineBoardProps`).
- Opsiyonel prop'larda varsayılan değer destructuring'de verilir.
- `children` prop'u gerekiyorsa `React.ReactNode` tipi kullanılır.
- `any` tipi YASAKTIR. Dinamik veri için generic (`<T>`) veya `unknown` + narrowing kullan.

---

## 3. Bileşen Export Kuralları

```typescript
// ✅ DOĞRU — Named export (tercih edilen)
export function LeadCard({ lead }: LeadCardProps) { ... }

// ✅ DOĞRU — Sayfa dosyalarında default export (Next.js zorunluluğu)
export default function CrmPage() { ... }
```

- Bileşenler `named export` kullanır.
- Sayfa dosyaları (`page.tsx`) `default export` kullanır (Next.js App Router zorunluluğu).
- Bir dosyadan birden fazla bileşen export etme. Her bileşen kendi dosyasında yaşar.
- `export default` + anonim fonksiyon YASAKTIR. Her zaman isimli fonksiyon kullan.

---

## 4. Stil Entegrasyonu

Her bileşen kendi CSS Module dosyasıyla birlikte gelir:

```
src/components/ui/
├── Button.tsx
├── Button.module.css
├── LeadCard.tsx
└── LeadCard.module.css
```

```typescript
// ✅ DOĞRU — CSS Module kullanımı
import styles from './LeadCard.module.css';

export function LeadCard({ lead }: LeadCardProps) {
  return (
    <div className={styles.card}>
      <h3 className={styles.title}>{lead.name}</h3>
    </div>
  );
}
```

```typescript
// ❌ YASAK — Tailwind utility class'ları
<div className="flex items-center p-4 bg-gray-800 rounded-lg">

// ❌ YASAK — Inline style (istisnai durumlar hariç)
<div style={{ padding: '16px', background: '#1C1C1C' }}>

// ❌ YASAK — Global CSS class'ları bileşen içinde
<div className="card-container">

// ❌ YASAK — .module.scss uzantısı
import styles from './LeadCard.module.scss';
```

**Tailwind CSS kullanımı KESİNLİKLE YASAKTIR.** **SCSS/SASS kullanımı KESİNLİKLE YASAKTIR.** `className` prop'unda yalnızca CSS Module referansları (`styles.xxx`) veya `clsx` kombinasyonları bulunabilir.

---

## 5. Koşullu Stil Uygulaması

Birden fazla class birleştirmek gerektiğinde:

```typescript
// ✅ DOĞRU — Template literal ile koşullu class
<div className={`${styles.card} ${isActive ? styles.active : ''}`}>

// ✅ DOĞRU — clsx veya classnames kütüphanesi (karmaşık durumlarda)
import clsx from 'clsx';
<div className={clsx(styles.card, { [styles.active]: isActive, [styles.compact]: isCompact })}>
```

---

## 6. Erişilebilirlik (a11y) Minimumları

- Her `<img>` etiketinde `alt` prop'u zorunludur.
- Tıklanabilir `<div>` yerine `<button>` veya `<a>` kullan.
- Form elemanlarında `<label>` veya `aria-label` zorunludur.
- Klavye navigasyonu: interaktif öğeler `Tab` ile erişilebilir olmalı.
- Renk kontrastı: Glassmorphism cam efektlerinde metin okunabilirliğini kontrol et.

---

## 7. Dosya Uzunluğu Sınırı

Tek bir bileşen dosyası **200 satırı** geçmemelidir. Geçiyorsa:
- Alt bileşenlere böl.
- Mantık (logic) kısmını custom hook'a çıkar.
- Stil hesaplamalarını utility fonksiyona taşı.
