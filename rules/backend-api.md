---
paths:
  - "src/app/api/**"
---

# Backend API Route Kuralları

Bu kurallar tüm Next.js API Route Handler dosyaları için geçerlidir.

---

## 1. Route Handler Yapısı

Her API route handler şu standart akışı takip eder:

```
1. Auth kontrolü (oturum + kullanıcı doğrulama)
2. Rol kontrolü (gerekiyorsa)
3. Input validasyonu (Zod şeması)
4. İş mantığı (business logic)
5. Standart response dönüşü
```

Bu sıra ihlal edilmez. Auth kontrolünden önce iş mantığı çalıştırılamaz.

---

## 2. Standart Response Formatı

Tüm API endpoint'leri aynı JSON yapısını döner:

```typescript
// ✅ DOĞRU — Başarı yanıtı
{ success: true, data: T }

// ✅ DOĞRU — Hata yanıtı
{
  success: false,
  error: {
    code: string,    // Makine okunabilir hata kodu (UPPER_SNAKE_CASE)
    message: string  // Kullanıcıya gösterilebilir mesaj (Türkçe)
  }
}
```

### Tip Tanımları

```typescript
// src/types/api-response.ts

interface ApiSuccessResponse<T> {
  success: true;
  data: T;
}

interface ApiErrorResponse {
  success: false;
  error: {
    code: string;
    message: string;
  };
}

export type ApiResponse<T> = ApiSuccessResponse<T> | ApiErrorResponse;
```

### Standart Hata Kodları

| HTTP Status | Hata Kodu | Açıklama |
|---|---|---|
| 400 | `VALIDATION_FAILED` | Zod validasyonu başarısız |
| 400 | `INVALID_REQUEST` | Genel geçersiz istek |
| 401 | `UNAUTHORIZED` | Oturum bulunamadı veya geçersiz |
| 403 | `FORBIDDEN` | Yetki yetersiz (rol bazlı) |
| 404 | `NOT_FOUND` | Kaynak bulunamadı |
| 409 | `CONFLICT` | Çakışma (duplicate kayıt vb.) |
| 422 | `UNPROCESSABLE` | İş mantığı hatası |
| 429 | `RATE_LIMITED` | İstek limiti aşıldı |
| 500 | `INTERNAL_ERROR` | Sunucu hatası |

---

## 3. Zod ile Input Validasyonu

Her endpoint'te gelen veri **Zod şeması** ile doğrulanır. Validasyonsuz veri işlenmez.

```typescript
import { z } from 'zod';

const createLeadSchema = z.object({
  name: z.string().min(1, 'İsim zorunludur.').max(255),
  email: z.string().email('Geçerli bir e-posta giriniz.').optional(),
  phone: z.string().optional(),
  stage: z.enum(['new', 'contacted', 'qualified', 'proposal', 'won', 'lost']).default('new'),
});

// Zod şemasından TypeScript tipi türet
type CreateLeadInput = z.infer<typeof createLeadSchema>;
```

```typescript
// ❌ YASAK — Validasyonsuz doğrudan kullanım
export async function POST(request: NextRequest) {
  const body = await request.json();
  await supabase.from('leads').insert(body); // Ham veri doğrudan veritabanına!
}
```

Kurallar:
- Zod şemaları route dosyasının üstünde veya `src/lib/validations/` altında tanımlanır.
- `safeParse` kullan (`parse` değil).
- Hata mesajları Türkçe olmalı.

---

## 4. Tam Endpoint Şablonu

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { z } from 'zod';
import { createServerClient } from '@/lib/supabase/server';
import { getCurrentUser } from '@/lib/auth/session';
import { hasMinimumRole } from '@/lib/auth/roles';

const createLeadSchema = z.object({
  name: z.string().min(1, 'İsim zorunludur.'),
  email: z.string().email('Geçerli bir e-posta giriniz.').optional(),
  stage: z.enum(['new', 'contacted', 'qualified']).default('new'),
});

export async function POST(request: NextRequest) {
  try {
    // 1. Auth kontrolü
    const user = await getCurrentUser();

    if (!user) {
      return NextResponse.json(
        { success: false, error: { code: 'UNAUTHORIZED', message: 'Oturum bulunamadı.' } },
        { status: 401 }
      );
    }

    // 2. Rol kontrolü (gerekiyorsa)
    if (!hasMinimumRole(user.role, 'manager')) {
      return NextResponse.json(
        { success: false, error: { code: 'FORBIDDEN', message: 'Bu işlem için yetkiniz yok.' } },
        { status: 403 }
      );
    }

    // 3. Input validasyonu
    const body = await request.json();
    const parsed = createLeadSchema.safeParse(body);

    if (!parsed.success) {
      return NextResponse.json(
        {
          success: false,
          error: {
            code: 'VALIDATION_FAILED',
            message: parsed.error.issues[0]?.message ?? 'Geçersiz veri.',
          },
        },
        { status: 400 }
      );
    }

    // 4. İş mantığı
    const supabase = await createServerClient();
    const { data, error } = await supabase
      .from('leads')
      .insert(parsed.data)
      .select()
      .single();

    if (error) throw error;

    // 5. Başarı yanıtı
    return NextResponse.json({ success: true, data }, { status: 201 });

  } catch (err) {
    console.error('[api/leads/POST]:', err);
    return NextResponse.json(
      { success: false, error: { code: 'INTERNAL_ERROR', message: 'Lead oluşturulamadı.' } },
      { status: 500 }
    );
  }
}
```

---

## 5. HTTP Metod Kuralları

| Metod | Kullanım | Yanıt Status |
|---|---|---|
| `GET` | Veri okuma, listeleme | `200` |
| `POST` | Yeni kayıt oluşturma | `201` |
| `PATCH` | Kısmi güncelleme | `200` |
| `PUT` | Tam güncelleme (nadir) | `200` |
| `DELETE` | Silme (soft-delete tercih edilir) | `200` veya `204` |

- `GET` endpoint'lerinde `request.json()` çağırma — query parametreleri kullan.
- `DELETE` işlemlerinde soft-delete (`deleted_at` timestamp) tercih edilir.
- Desteklenmeyen metodlar için `405 Method Not Allowed` döndür.

---

## 6. Kesin Yasaklar

1. **Validasyonsuz veri işleme YASAKTIR.** Her input Zod'dan geçer.
2. **`any` tipi YASAKTIR.**
3. **Hata yutma YASAKTIR.** Her `catch` bloğu `console.error` ile loglanır.
4. **Register/signup endpoint'i oluşturmak KESİNLİKLE YASAKTIR.**
5. **`service_role` client'ını API route'ta doğrudan kullanmak YASAKTIR** (yalnızca `src/app/api/webhooks/` hariç — bkz: `backend-n8n.md`).
