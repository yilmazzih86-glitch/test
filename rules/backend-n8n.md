---
paths:
  - "src/app/api/webhooks/**"
  - "src/lib/n8n/**"
---

# Backend n8n Webhook Kuralları

Bu kurallar n8n otomasyon motoru ile entegrasyon yapan tüm webhook endpoint'leri ve yardımcı kütüphaneler için geçerlidir.

---

## 1. Webhook Endpoint Yapısı

n8n webhook'ları `src/app/api/webhooks/` altında oluşturulur. Her webhook ajans operasyonlarından birini tetikler:

```
src/app/api/webhooks/
├── notify-client/
│   └── route.ts          # Müşteriye bildirim e-postası gönderme
├── project-status/
│   └── route.ts          # Proje durum güncellemesi
├── lead-assigned/
│   └── route.ts          # Lead atama bildirimi
└── scheduled-report/
    └── route.ts          # Periyodik raporlama (haftalık özet vb.)
```

---

## 2. Güvenlik: Webhook Secret Doğrulaması

Her webhook isteği `x-webhook-secret` header'ı ile doğrulanır.

```typescript
// src/lib/n8n/verify.ts — Ortak doğrulama fonksiyonları (tüm webhook'lar buradan kullanır)
import { NextRequest, NextResponse } from 'next/server';

export function verifyWebhookSecret(request: NextRequest): boolean {
  const secret = request.headers.get('x-webhook-secret');
  return secret === process.env.N8N_WEBHOOK_SECRET;
}

export function unauthorizedResponse() {
  return NextResponse.json(
    { success: false, error: { code: 'UNAUTHORIZED', message: 'Invalid webhook secret.' } },
    { status: 401 }
  );
}

export function validationErrorResponse(message: string) {
  return NextResponse.json(
    { success: false, error: { code: 'VALIDATION_FAILED', message } },
    { status: 400 }
  );
}
```

```typescript
// ✅ DOĞRU — Standart webhook yapısı
import { NextRequest, NextResponse } from 'next/server';
import { verifyWebhookSecret, unauthorizedResponse } from '@/lib/n8n/verify';

export async function POST(request: NextRequest) {
  // Secret doğrulaması — HER ZAMAN İLK ADIM
  if (!verifyWebhookSecret(request)) {
    console.error('[webhook/notify-client]: Geçersiz webhook secret.');
    return unauthorizedResponse();
  }

  // İş mantığına devam...
}
```

```typescript
// ❌ YASAK — Secret kontrolü olmadan istek işleme
export async function POST(request: NextRequest) {
  const body = await request.json();
  await sendEmail(body); // Herkes bu endpoint'i tetikleyebilir!
}
```

Kurallar:
- `N8N_WEBHOOK_SECRET` ortam değişkeninde saklanır (hardcode YASAK).
- Secret kontrolü her zaman **ilk adımdır** — başarısızsa hemen `401` döner.
- Secret değeri loglanmaz: `console.error('[webhook/x]: Geçersiz secret.')`.
- Her webhook endpoint `src/lib/n8n/verify.ts`'deki ortak fonksiyonları kullanır. Kendi doğrulama mantığını yazmak YASAKTIR.

---

## 3. Replay Attack Koruması (Idempotency)

Aynı webhook isteğinin iki kez işlenmesini engellemek için her payload'da benzersiz bir `idempotency_key` bulunur:

```typescript
export async function POST(request: NextRequest) {
  if (!verifyWebhookSecret(request)) return unauthorizedResponse();

  const body = await request.json();
  const parsed = notifyClientSchema.safeParse(body);

  if (!parsed.success) {
    return validationErrorResponse(parsed.error.issues[0]?.message ?? 'Geçersiz payload.');
  }

  // Daha önce işlenmiş mi?
  const { data: existing } = await adminSupabase
    .from('webhook_logs')
    .select('id')
    .eq('idempotency_key', parsed.data.idempotency_key)
    .single();

  if (existing) {
    return NextResponse.json({ success: true, data: { status: 'already_processed' } });
  }

  try {
    // ... iş mantığı ...

    await adminSupabase.from('webhook_logs').insert({
      idempotency_key: parsed.data.idempotency_key,
      webhook_type: 'notify-client',
      payload: parsed.data,
      status: 'success',
    });

    return NextResponse.json({ success: true, data: result }, { status: 201 });
  } catch (err) {
    await adminSupabase.from('webhook_logs').insert({
      idempotency_key: parsed.data.idempotency_key,
      webhook_type: 'notify-client',
      payload: parsed.data,
      status: 'failed',
      error_message: err instanceof Error ? err.message : 'Bilinmeyen hata',
    });
    throw err;
  }
}
```

### webhook_logs Tablosu

```sql
CREATE TABLE public.webhook_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  idempotency_key UUID NOT NULL UNIQUE,
  webhook_type TEXT NOT NULL,
  payload JSONB NOT NULL DEFAULT '{}',
  status TEXT NOT NULL CHECK (status IN ('success', 'failed', 'processing')),
  error_message TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

ALTER TABLE public.webhook_logs ENABLE ROW LEVEL SECURITY;

-- Yalnızca service_role okuyabilir (webhook logları public değil)
CREATE POLICY "Service role only"
ON public.webhook_logs
FOR ALL
USING (false); -- Tüm anon/kullanıcı erişimi engellenir; yalnızca service_role bypass eder

CREATE INDEX idx_webhook_logs_idempotency ON public.webhook_logs(idempotency_key);
```

---

## 4. Payload Tip Tanımları

Her webhook'un payload formatı `src/lib/n8n/types.ts` içinde TypeScript tipi olarak tanımlanır. Tipi olmayan webhook commit edilemez.

```typescript
// src/lib/n8n/types.ts

export interface NotifyClientPayload {
  idempotency_key: string;
  client_email: string;
  client_name: string;
  subject: string;
  template: 'project_update' | 'invoice_ready' | 'meeting_reminder';
  variables: Record<string, string>;
}

export interface ProjectStatusPayload {
  idempotency_key: string;
  project_id: string;
  new_status: 'active' | 'paused' | 'completed' | 'cancelled';
  updated_by_email: string;
  note?: string;
}

export interface LeadAssignedPayload {
  idempotency_key: string;
  lead_id: string;
  assigned_to_email: string;
  assigned_by_email: string;
}

export interface ScheduledReportPayload {
  idempotency_key: string;
  report_type: 'weekly_summary' | 'monthly_overview';
  period_start: string; // ISO 8601
  period_end: string;   // ISO 8601
  recipient_emails: string[];
}
```

---

## 5. admin.ts Kullanımı

Webhook'lar platform seviyesinde çalışır ve RLS bypass gerektirebilir. Bu yüzden `admin.ts` (service_role) kullanımı **yalnızca webhook endpoint'lerinde** meşrudur:

```typescript
// ✅ DOĞRU — Webhook'ta admin client
import { createAdminClient } from '@/lib/supabase/admin';

export async function POST(request: NextRequest) {
  if (!verifyWebhookSecret(request)) return unauthorizedResponse();

  const adminSupabase = createAdminClient();
  // Platform seviyesi operasyon
}
```

Bu ayrıcalık yalnızca `src/app/api/webhooks/` altındaki dosyalar içindir. Standart API route'larda `admin.ts` kullanımı YASAKTIR.

---

## 6. n8n Akışı ile İletişim

| Yanıt Kodu | n8n Davranışı |
|---|---|
| `200` / `201` | Akış devam eder |
| `400` | Validation hatası — akış durur |
| `401` | Secret hatası — akış durur |
| `409` | Duplicate (idempotent) — akış devam eder |
| `500` | Sunucu hatası — n8n retry mekanizması devreye girer |

n8n tarafında retry: maks 3 deneme, exponential backoff. Webhook'ların idempotent olması bu yüzden kritiktir.

---

## 7. Kesin Yasaklar

1. **Webhook secret doğrulaması olmadan istek işlemek YASAKTIR.**
2. **Idempotency key olmadan webhook oluşturmak YASAKTIR.**
3. **Payload'ı Zod validasyonu olmadan işlemek YASAKTIR.**
4. **`webhook_logs` tablosuna kayıt yazmadan işlem bitirmek YASAKTIR.**
5. **Webhook secret'ı loglarda yazdırmak YASAKTIR.**
6. **`src/lib/n8n/verify.ts` dışında kendi doğrulama mantığını yazmak YASAKTIR.**
