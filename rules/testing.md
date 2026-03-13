---
paths:
  - "src/**/*.test.ts"
  - "src/**/*.test.tsx"
  - "tests/**"
---

# Test Yazım Kuralları

Bu kurallar tüm test dosyaları için geçerlidir. Test aracı tercih sırasına göre Vitest (önerilen) veya Jest kullanılabilir.

---

## 1. Test Dosyası Konumu ve İsimlendirme

İki strateji kabul edilir, proje genelinde tutarlı olunmalıdır:

```
# Strateji A — Co-located (Tercih edilen)
src/components/ui/
├── Button.tsx
├── Button.module.css
└── Button.test.tsx       # Bileşenin yanında

src/lib/auth/
├── session.ts
└── session.test.ts       # Utility'nin yanında

# Strateji B — Ayrı klasör
tests/
├── unit/
│   ├── components/
│   │   └── Button.test.tsx
│   └── lib/
│       └── session.test.ts
└── integration/
    ├── api/
    │   └── leads.test.ts
    └── webhooks/
        └── notify-client.test.ts
```

İsimlendirme:
- Unit test: `DosyaAdı.test.ts` veya `DosyaAdı.test.tsx`
- Integration test: `özellik.integration.test.ts`
- E2E test: `senaryo.e2e.test.ts`

---

## 2. Ne Zaman Unit Test, Ne Zaman Integration Test

### Unit Test Yazılacak Durumlar

- Utility fonksiyonlar (`formatDate`, `parseWebhook`, `slugify`)
- Zod validasyon şemaları (geçerli/geçersiz input senaryoları)
- Custom hook'lar (state değişimleri, side effect'ler)
- Rol hesaplama mantığı (`hasMinimumRole`)
- Pure fonksiyonlar (dış bağımlılığı olmayan)

```typescript
// ✅ DOĞRU — Unit test örneği
import { describe, it, expect } from 'vitest';
import { hasMinimumRole } from '@/lib/auth/roles';

describe('hasMinimumRole', () => {
  it('admin rolü, manager gereksinimini karşılar', () => {
    expect(hasMinimumRole('admin', 'manager')).toBe(true);
  });

  it('viewer rolü, admin gereksinimini karşılamaz', () => {
    expect(hasMinimumRole('viewer', 'admin')).toBe(false);
  });

  it('aynı rol kendini karşılar', () => {
    expect(hasMinimumRole('manager', 'manager')).toBe(true);
  });
});
```

### Integration Test Yazılacak Durumlar

- API route handler'ları (request → response döngüsü)
- Supabase sorgu + RLS etkileşimi
- Webhook akışları (secret doğrulama → iş mantığı → response)
- Auth akışı (login → session → protected route)
- Rol bazlı erişim kontrolü (viewer, manager, admin farkları)

```typescript
// ✅ DOĞRU — Integration test örneği
import { describe, it, expect } from 'vitest';

describe('POST /api/leads', () => {
  it('geçerli veri ile lead oluşturur', async () => {
    const response = await fetch('/api/leads', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Cookie': managerAuthCookie,
      },
      body: JSON.stringify({
        name: 'Test Lead',
        email: 'test@example.com',
        stage: 'new',
      }),
    });

    const body = await response.json();

    expect(response.status).toBe(201);
    expect(body.success).toBe(true);
    expect(body.data.name).toBe('Test Lead');
  });

  it('validasyon hatasında 400 döner', async () => {
    const response = await fetch('/api/leads', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Cookie': managerAuthCookie },
      body: JSON.stringify({ name: '' }), // Boş isim
    });

    const body = await response.json();

    expect(response.status).toBe(400);
    expect(body.success).toBe(false);
    expect(body.error.code).toBe('VALIDATION_FAILED');
  });

  it('oturumsuz istekte 401 döner', async () => {
    const response = await fetch('/api/leads', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ name: 'Test' }),
    });

    expect(response.status).toBe(401);
  });
});
```

---

## 3. Test Yapısı Standardı

```typescript
import { describe, it, expect, beforeEach, afterEach, vi } from 'vitest';

// Mock'lar en üstte
vi.mock('@/lib/supabase/server', () => ({
  createServerClient: vi.fn(),
}));

describe('ModülAdı', () => {
  beforeEach(() => {
    // Test öncesi hazırlık
  });

  afterEach(() => {
    vi.restoreAllMocks();
  });

  describe('fonksiyonAdı', () => {
    it('beklenen davranışı açıklayan Türkçe cümle', () => {
      // Arrange (Hazırla)
      const input = { name: 'Test' };

      // Act (Çalıştır)
      const result = fonksiyon(input);

      // Assert (Doğrula)
      expect(result).toBe(expected);
    });
  });
});
```

Kurallar:
- `describe` blokları modül ve fonksiyon bazında gruplar.
- `it` açıklamaları Türkçe ve davranışı anlatan cümleler olur.
- Her test AAA (Arrange-Act-Assert) desenini takip eder.
- `afterEach` içinde `vi.restoreAllMocks()` ZORUNLU.

---

## 4. Mock Stratejisi

### Supabase Mock

```typescript
const mockSupabase = {
  from: vi.fn().mockReturnValue({
    select: vi.fn().mockReturnValue({
      eq: vi.fn().mockReturnValue({
        single: vi.fn().mockResolvedValue({
          data: { id: '123', name: 'Test Lead' },
          error: null,
        }),
      }),
    }),
  }),
  auth: {
    getUser: vi.fn().mockResolvedValue({
      data: { user: { id: 'user-1', email: 'test@spektrum.com' } },
      error: null,
    }),
  },
};
```

### Ortam Değişkeni Mock

```typescript
beforeEach(() => {
  vi.stubEnv('N8N_WEBHOOK_SECRET', 'test-secret-123');
});

afterEach(() => {
  vi.unstubAllEnvs();
});
```

Kurallar:
- Gerçek Supabase bağlantısı unit test'lerde YASAKTIR. Mock kullan.
- Integration test'lerde local Supabase (`supabase start`) kullanılabilir.
- Ortam değişkenleri `vi.stubEnv` ile mock'lanır, `process.env` doğrudan atama YASAKTIR.

---

## 5. Rol Bazlı Erişim Test Senaryoları

Her yeni endpoint için rol bazlı erişim test edilmelidir:

```typescript
describe('Rol bazlı erişim kontrolü', () => {
  it('viewer, lead oluşturamaz (403)', async () => {
    const response = await fetch('/api/leads', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Cookie': viewerAuthCookie },
      body: JSON.stringify({ name: 'Test Lead', stage: 'new' }),
    });

    expect(response.status).toBe(403);
    const body = await response.json();
    expect(body.error.code).toBe('FORBIDDEN');
  });

  it('manager, lead oluşturabilir (201)', async () => {
    const response = await fetch('/api/leads', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Cookie': managerAuthCookie },
      body: JSON.stringify({ name: 'Test Lead', stage: 'new' }),
    });

    expect(response.status).toBe(201);
  });

  it('viewer, lead listesini okuyabilir (200)', async () => {
    const response = await fetch('/api/leads', {
      headers: { 'Cookie': viewerAuthCookie },
    });

    expect(response.status).toBe(200);
  });
});
```

Bu testler her yeni tablo ve endpoint için ZORUNLUDUR.

---

## 6. Test Kapsamı (Coverage) Hedefleri

| Katman | Minimum Kapsam | Öncelik |
|---|---|---|
| `src/lib/auth/` | %90 | Kritik |
| `src/lib/supabase/` | %80 | Yüksek |
| `src/app/api/` | %80 | Yüksek |
| `src/app/api/webhooks/` | %90 | Kritik |
| `src/components/ui/` | %60 | Orta |
| `src/components/features/` | %50 | Orta |
| `src/hooks/` | %70 | Yüksek |

---

## 7. Kesin Yasaklar

1. **Test olmadan güvenlik kritik modül (auth, RLS, webhook) commit etmek YASAKTIR.**
2. **Gerçek veritabanı bağlantısı unit test'te YASAKTIR.** Mock kullan.
3. **Gerçek API anahtarları test dosyalarında YASAKTIR.** `vi.stubEnv` kullan.
4. **`it.skip` veya `describe.skip` kalıcı olarak bırakmak YASAKTIR.** Geçici kullanımda TODO yorumu ekle.
5. **Test açıklaması olmadan `it('works')` yazmak YASAKTIR.** Davranışı anlatan Türkçe cümle yaz.
6. **`any` tipi test dosyalarında da YASAKTIR** (`@ts-expect-error` mock'larda gerekçeyle kabul edilir).
