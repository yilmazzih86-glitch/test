---
paths:
  - "src/lib/supabase/**"
  - "supabase/**"
---

# Backend Supabase Kuralları

Bu kurallar Supabase client yapılandırması, kullanım ayrımları ve güvenlik politikaları için geçerlidir.

---

## 1. Üç Client Modeli

```
src/lib/supabase/
├── client.ts     # İstemci tarafı — anon key, RLS aktif
├── server.ts     # Sunucu tarafı — Server Components, cookies ile auth
└── admin.ts      # Yönetici — service_role key, RLS BYPASS (çok kısıtlı kullanım)
```

### 1.1 client.ts — İstemci Tarafı

```typescript
// src/lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr';
import type { Database } from '@/types/database';

export function createClient() {
  return createBrowserClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

Kullanım alanı:
- `"use client"` bileşenlerinde
- İstemci tarafında gerçek zamanlı abonelikler (`subscribe`)
- Login / logout işlemleri

Kısıtlamalar:
- Yalnızca `anon` key kullanır. `service_role` anahtarı bu dosyada ASLA yer almaz.
- RLS her zaman aktiftir.
- `NEXT_PUBLIC_` prefix'li ortam değişkenleri kullanır.

### 1.2 server.ts — Sunucu Tarafı

```typescript
// src/lib/supabase/server.ts
import { createServerClient as createSSRClient } from '@supabase/ssr';
import { cookies } from 'next/headers';
import type { Database } from '@/types/database';

export async function createServerClient() {
  const cookieStore = await cookies();

  return createSSRClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // Server Component'te cookie yazılamaz, sessizce geç
          }
        },
      },
    }
  );
}
```

Kullanım alanı:
- React Server Components içinde veri çekme
- API Route Handler'larda auth kontrolü ve veri sorgusu
- Server Actions içinde
- `middleware.ts` içinde oturum yenileme

Kısıtlamalar:
- `anon` key kullanır, RLS aktiftir.
- İstemci bileşenlerinden import edilemez.

### 1.3 admin.ts — Yönetici (TEHLİKELİ)

```typescript
// src/lib/supabase/admin.ts
import { createClient } from '@supabase/supabase-js';
import type { Database } from '@/types/database';

// ⚠️ DİKKAT: Bu client RLS'yi bypass eder. Yalnızca sunucu tarafında kullanılır.
export function createAdminClient() {
  return createClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY! // NEXT_PUBLIC_ YOK — istemciye sızmaz
  );
}
```

Kullanım alanı (**SON DERECE KISITLI**):
- n8n webhook endpoint'leri (`src/app/api/webhooks/`)
- Platform seviyesi bakım scriptleri / cron job'lar
- Kullanıcı davet sistemi (Supabase Dashboard dışından tetiklenecekse)

Standart API route'larda `admin.ts` kullanımı YASAKTIR.

---

## 2. service_role Güvenlik Kuralları

```typescript
// ❌ YASAK — İstemci bileşeninde admin import
"use client";
import { createAdminClient } from '@/lib/supabase/admin'; // KRİTİK GÜVENLİK İHLALİ

// ❌ YASAK — NEXT_PUBLIC_ ile service_role key
NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY=xxx // İstemciye sızar!

// ❌ YASAK — Hardcode service_role key
const supabase = createClient(url, 'eyJhbGciOiJIUzI1NiIs...');

// ❌ YASAK — Standart API route'ta admin client kullanımı
// src/app/api/leads/route.ts içinde createAdminClient() — YASAK
```

```typescript
// ✅ DOĞRU — admin.ts yalnızca webhook endpoint'lerinde
// src/app/api/webhooks/notify-client/route.ts
import { createAdminClient } from '@/lib/supabase/admin';

export async function POST(request: NextRequest) {
  if (!verifyWebhookSecret(request)) { ... }
  const adminSupabase = createAdminClient();
  // Platform seviyesi operasyon...
}
```

### Kontrol Listesi

- [ ] `admin.ts` yalnızca `src/app/api/webhooks/` içinde import edilmiş mi?
- [ ] `SUPABASE_SERVICE_ROLE_KEY` ortam değişkeninde `NEXT_PUBLIC_` prefix'i YOK mu?
- [ ] İstemci tarafı dosyalarında `admin.ts` import'u YOK mu?
- [ ] `service_role` değeri kodda hardcode edilmemiş mi?

---

## 3. Database Tipleri

```bash
# Tip üretimi (Supabase CLI)
supabase gen types typescript --linked > src/types/database.ts
```

- `Database` tipi tüm client dosyalarında generic parametre olarak geçirilir.
- Tablo tipleri bu ana tipten türetilir:

```typescript
// src/types/lead.ts
import type { Database } from './database';

export type Lead = Database['public']['Tables']['leads']['Row'];
export type LeadInsert = Database['public']['Tables']['leads']['Insert'];
export type LeadUpdate = Database['public']['Tables']['leads']['Update'];
```

- Manuel tip tanımı yerine `supabase gen types` çıktısı kullanılır.
- Migration sonrası tipler yeniden üretilir.

---

## 4. Sorgu Yazım Kuralları

```typescript
// ✅ DOĞRU — Gerekli sütunları belirt, hata kontrolü yap
const { data, error } = await supabase
  .from('leads')
  .select('id, name, email, stage, created_at')
  .order('created_at', { ascending: false })
  .limit(50);

if (error) throw error;

// ❌ YANLIŞ — select('*') ve hata kontrolü yok
const { data } = await supabase.from('leads').select('*');
```

Kurallar:
- `select('*')` yerine gerekli sütunları açıkça belirt (performans).
- Her sorguda `error` kontrolü ZORUNLU — `if (error) throw error;`.
- Listeleme sorgularında `limit()` ZORUNLU (varsayılan maks: 100).
- İlişkisel veri için Supabase join syntax'ı kullan: `select('*, client:clients(name)')`.

---

## 5. Gerçek Zamanlı Abonelikler (Realtime)

```typescript
// ✅ DOĞRU — İstemci tarafında realtime subscription
"use client";
import { createClient } from '@/lib/supabase/client';
import { useEffect } from 'react';

function useLeadUpdates(onUpdate: (lead: Lead) => void) {
  useEffect(() => {
    const supabase = createClient();

    const channel = supabase
      .channel('leads-changes')
      .on(
        'postgres_changes',
        { event: '*', schema: 'public', table: 'leads' },
        (payload) => onUpdate(payload.new as Lead)
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, [onUpdate]);
}
```

- `useEffect` cleanup'ında kanal kaldırılmalı (memory leak önlemi).
- Realtime yalnızca `client.ts` ile kullanılır.

---

## 6. Kesin Yasaklar

1. **`service_role` anahtarının istemci tarafına sızması YASAKTIR.**
2. **`admin.ts` dosyasının `"use client"` bileşenlerinde import edilmesi YASAKTIR.**
3. **`NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY` ortam değişkeni YASAKTIR.**
4. **`select('*')` kullanımı YASAKTIR.**
5. **`error` kontrolü olmadan sorgu sonucunu kullanmak YASAKTIR.**
6. **`limit()` olmadan listeleme sorgusu YASAKTIR.**
7. **Manuel tip tanımı YASAKTIR** (Supabase CLI ile üretilen tipleri kullan).
