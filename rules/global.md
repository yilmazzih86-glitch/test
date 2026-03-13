---
paths:
  - "**/*"
---

# Global Kurallar — Tüm Dosyalar İçin Geçerli

Bu kurallar proje genelinde her dosya için geçerlidir. Hiçbir ajan, hiçbir koşulda bu kuralları ihlal edemez.

---

## 1. TypeScript Strict Mode

TypeScript `strict: true` modunda çalışır. Aşağıdaki kullanımlar **YASAKTIR**:

```typescript
// ❌ YASAK — Bunları asla yazma
let data: any = fetchData();
// @ts-ignore
// @ts-nocheck
// @ts-expect-error (sadece test dosyalarında, gerekçeyle birlikte kabul edilir)
as unknown as SomeType  // Zorunlu olmadıkça tip zorlaması yapma
```

```typescript
// ✅ DOĞRU
let data: LeadResponse = await fetchData();

interface ComponentProps {
  title: string;
  count: number;
  onAction: (id: string) => void;
}
```

Her değişken, parametre, dönüş değeri ve prop açıkça tiplenmelidir. Fonksiyon imzalarında açık tip ZORUNLUDUR.

---

## 2. Dosya ve Klasör İsimlendirme

| Öğe | Format | Örnek |
|---|---|---|
| Klasörler | `kebab-case` | `src/components/ui/`, `src/lib/auth/` |
| Sayfa dosyaları | `kebab-case` (Next.js kuralı) | `page.tsx`, `layout.tsx`, `loading.tsx` |
| React bileşenleri | `PascalCase` | `LeadCard.tsx`, `PipelineBoard.tsx` |
| CSS Modules | Bileşenle eşleşen `PascalCase` | `LeadCard.module.css` |
| Hook dosyaları | `camelCase` + `use` prefix | `useMediaQuery.ts`, `useDebounce.ts` |
| Utility fonksiyonlar | `camelCase` | `formatDate.ts`, `parseWebhook.ts` |
| Tip dosyaları | `kebab-case` | `src/types/lead.ts`, `src/types/api-response.ts` |
| Migration dosyaları | `YYYYMMDDHHMMSS_açıklama` | `20260315120000_create_leads.sql` |
| Ortam değişkenleri | `SCREAMING_SNAKE_CASE` | `NEXT_PUBLIC_SUPABASE_URL` |

---

## 3. Import Sıralaması

Her dosyada import'lar şu sırayla yazılır, gruplar arasında boş satır bırakılır:

```typescript
// 1. React ve Next.js (framework)
import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';

// 2. Üçüncü parti kütüphaneler
import { motion } from 'framer-motion';
import { z } from 'zod';

// 3. Proje dahili kütüphaneler (lib, utils)
import { createClient } from '@/lib/supabase/client';
import { formatDate } from '@/lib/utils/formatDate';

// 4. Bileşenler
import { Button } from '@/components/ui/Button';

// 5. Tipler (type-only import)
import type { Lead } from '@/types/lead';

// 6. Stiller (en son)
import styles from './LeadCard.module.css';
```

Path alias olarak `@/` kullanılır. Göreli yol (`../../`) yalnızca aynı klasör içindeki dosyalar için kabul edilir.

---

## 4. Hata Yönetimi (Error Handling)

```typescript
// ✅ DOĞRU — Standart hata yönetimi
try {
  const { data, error } = await supabase
    .from('leads')
    .select('id, name, stage')
    .limit(100);

  if (error) throw error;

  return { success: true, data };
} catch (err) {
  console.error('[leads/getAll]:', err);
  return { success: false, error: { code: 'FETCH_FAILED', message: 'Leads yüklenemedi.' } };
}
```

Kurallar:
- `console.log` yerine `console.error` kullan (hata durumlarında).
- Her `catch` bloğunda hatanın kaynağını belirten prefix koy: `[modül/fonksiyon]:`.
- Kullanıcıya gösterilecek hata mesajları Türkçe, log mesajları İngilizce olabilir.
- Boş `catch {}` blokları YASAKTIR.

---

## 5. Yorum ve Dokümantasyon Dili

```typescript
// ✅ DOĞRU — Yorum satırları Türkçe
// Lead kartı bileşeni. Pipeline görünümünde sürüklenebilir kart olarak kullanılır.
export function LeadCard({ lead }: LeadCardProps) { ... }

/**
 * Belirtilen kullanıcıya ait profili getirir.
 * @param userId - Supabase Auth kullanıcı kimliği
 * @returns Profil verisi veya null
 */
export async function getProfile(userId: string): Promise<Profile | null> { ... }
```

- Kod içi yorum satırları: **Türkçe**.
- Değişken ve fonksiyon isimleri: **İngilizce**.
- Commit mesajları: **İngilizce** (Conventional Commits formatı).

---

## 6. Commit Mesaj Formatı

```
feat(crm): add lead card drag-and-drop
fix(auth): resolve session expiry redirect loop
refactor(pipeline): extract stage calculation to utility
chore(deps): update supabase-js to v2.50.0
docs(readme): add deployment instructions
```

Her commit tek bir mantıksal değişikliği kapsar.

---

## 7. Mutlak Yasaklar (Kırmızı Çizgiler)

Bu kurallar hiçbir gerekçeyle ihlal edilemez:

1. **Tailwind CSS YASAKTIR.** Tek bir utility class bile kabul edilmez.
2. **SCSS/SASS YASAKTIR.** `.scss`, `.sass` uzantılı hiçbir dosya oluşturulamaz.
3. **`any` tipi YASAKTIR.** `unknown` kullanıp daraltma (narrowing) yap.
4. **`@ts-ignore` ve `@ts-nocheck` YASAKTIR.**
5. **Boş `catch {}` blokları YASAKTIR.**
6. **`console.log` üretim kodunda YASAKTIR.** `console.error` veya `console.warn` kullan.
7. **`service_role` anahtarı istemci tarafında YASAKTIR.**
8. **RLS'siz tablo oluşturmak YASAKTIR.**
9. **`supabase.auth.signUp()` çağrısı YASAKTIR.** Kullanıcılar yalnızca Supabase Dashboard'dan oluşturulur.
10. **Göreli tarih/saat (`new Date()`) timezone belirtmeden YASAKTIR.** UTC kullan.
11. **Hardcode edilmiş secret, API key veya connection string YASAKTIR.** Ortam değişkeni kullan.
