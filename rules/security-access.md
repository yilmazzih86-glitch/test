---
paths:
  - "src/**/*"
  - "supabase/migrations/**"
---

# Güvenlik ve Erişim Kontrolü Kuralları

Bu kurallar Spektrum OS'un güvenlik modelini tanımlar. Sistem tek bir organizasyona (Spektrum Creative) aittir; multi-tenant mimari yoktur. Erişim kontrolü rol hiyerarşisine dayanır.

---

## 1. Rol Hiyerarşisi

Sistemde dört rol vardır. Üst rol, alt rolün tüm yetkilerini kapsar:

```
super_admin  →  Tüm yetkiler + sistem ayarları
    ↑
  admin      →  Tüm CRUD + kullanıcı yönetimi
    ↑
 manager     →  Okuma + yazma + güncelleme
    ↑
  viewer     →  Yalnızca okuma
```

Roller `profiles` tablosunun `role` sütununda saklanır. Rol değişikliği yalnızca `super_admin` tarafından yapılabilir.

---

## 2. RLS (Row Level Security) Zorunluluğu

Her tablo oluşturulduğu migration dosyasında RLS aktif edilir ve rol bazlı politika tanımlanır:

```sql
-- ✅ DOĞRU — Tablo + RLS aynı migration'da
CREATE TABLE public.leads ( ... );

ALTER TABLE public.leads ENABLE ROW LEVEL SECURITY;

-- Giriş yapmış herkes okur
CREATE POLICY "leads_select_authenticated"
  ON public.leads FOR SELECT
  USING (auth.uid() IS NOT NULL);

-- Manager ve üstü ekler
CREATE POLICY "leads_insert_manager"
  ON public.leads FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('manager', 'admin', 'super_admin')
    )
  );

-- Manager ve üstü günceller
CREATE POLICY "leads_update_manager"
  ON public.leads FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('manager', 'admin', 'super_admin')
    )
  );

-- Yalnızca admin ve üstü siler
CREATE POLICY "leads_delete_admin"
  ON public.leads FOR DELETE
  USING (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('admin', 'super_admin')
    )
  );
```

**RLS olmadan tablo oluşturmak YASAKTIR. Bu kural istisna kabul etmez.**

---

## 3. Uygulama Katmanında Rol Kontrolü (Defense in Depth)

RLS veritabanı seviyesinde koruma sağlar. Uygulama katmanında da `hasMinimumRole()` ile açık kontrol ZORUNLUDUR:

```typescript
// ✅ DOĞRU — RLS + uygulama katmanı kontrol
import { getCurrentUser } from '@/lib/auth/session';
import { hasMinimumRole } from '@/lib/auth/roles';

export async function POST(request: NextRequest) {
  const user = await getCurrentUser();

  if (!user) {
    return NextResponse.json(
      { success: false, error: { code: 'UNAUTHORIZED', message: 'Oturum bulunamadı.' } },
      { status: 401 }
    );
  }

  // Rol kontrolü — RLS'e ek olarak uygulama katmanında da doğrula
  if (!hasMinimumRole(user.role, 'manager')) {
    return NextResponse.json(
      { success: false, error: { code: 'FORBIDDEN', message: 'Bu işlem için yetkiniz yok.' } },
      { status: 403 }
    );
  }

  // İş mantığına devam...
}
```

```typescript
// ❌ TEHLİKELİ — Yalnızca RLS'e güvenmek
export async function POST(request: NextRequest) {
  // Auth ve rol kontrolü yok — service_role bypass ederse veri açığa çıkar
  const { data } = await supabase.from('leads').insert(body);
}
```

---

## 4. API Route'larda Standart Güvenlik Akışı

Her API route handler şu sırayı takip eder:

```typescript
export async function POST(request: NextRequest) {
  // 1. Auth kontrolü
  const user = await getCurrentUser();
  if (!user) return /* 401 */;

  // 2. Rol kontrolü (gerekiyorsa)
  if (!hasMinimumRole(user.role, 'manager')) return /* 403 */;

  // 3. Input validasyonu (Zod)
  const parsed = schema.safeParse(await request.json());
  if (!parsed.success) return /* 400 */;

  // 4. İş mantığı
  const { data, error } = await supabase.from('leads').insert(parsed.data);
  if (error) throw error;

  // 5. Başarı yanıtı
  return NextResponse.json({ success: true, data }, { status: 201 });
}
```

Bu sıra ihlal edilmez. Auth kontrolünden önce iş mantığı çalıştırılamaz.

---

## 5. service_role Güvenlik Kuralları

`service_role` anahtarı RLS'yi tamamen bypass eder — yalnızca şu durumlarda kullanılabilir:

- `src/app/api/webhooks/` altındaki n8n webhook endpoint'leri
- Platform seviyesi bakım scriptleri / cron job'lar

```typescript
// ❌ YASAK — İstemci bileşeninde admin client
"use client";
import { createAdminClient } from '@/lib/supabase/admin'; // KRİTİK GÜVENLİK İHLALİ

// ❌ YASAK — Standart API route'ta admin client
// src/app/api/leads/route.ts içinde createAdminClient() — YASAK

// ✅ DOĞRU — Yalnızca webhook endpoint'lerinde
// src/app/api/webhooks/notify-client/route.ts
import { createAdminClient } from '@/lib/supabase/admin';
```

---

## 6. Güvenlik Kontrol Listesi — Her PR'da Doğrulanacaklar

- [ ] Yeni tablo varsa RLS aktif ve politika tanımlı mı?
- [ ] API route'larda auth kontrolü var mı? (`getCurrentUser()`)
- [ ] Gerekli endpoint'lerde rol kontrolü var mı? (`hasMinimumRole()`)
- [ ] `service_role` yalnızca webhook endpoint'lerinde mi kullanılıyor?
- [ ] `SUPABASE_SERVICE_ROLE_KEY` `NEXT_PUBLIC_` prefix'i olmadan mı tanımlı?
- [ ] Webhook endpoint'lerinde secret doğrulaması var mı?
- [ ] `any` tipi kullanılmış mı? → YASAK
- [ ] Secret değerler hardcode edilmiş mi? → YASAK
