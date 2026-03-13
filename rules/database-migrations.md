---
paths:
  - "supabase/migrations/**"
  - "supabase/seed.sql"
---

# Veritabanı Migration Kuralları

Bu kurallar Supabase migration dosyaları ve seed verisi için geçerlidir.

---

## 1. Migration Dosya İsimlendirme

Format: `YYYYMMDDHHMMSS_kısa_açıklama.sql`

```
supabase/migrations/
├── 20260315120000_create_profiles.sql
├── 20260315120100_create_leads.sql
├── 20260315120200_create_projects.sql
├── 20260316090000_add_leads_stage_index.sql
├── 20260316100000_create_webhook_logs.sql
└── 20260317140000_alter_leads_add_source_column.sql
```

Kurallar:
- Timestamp saniye hassasiyetinde olmalı.
- Açıklama `kebab_case` (alt çizgi) ile yazılır.
- Açıklama ne yapıldığını net anlatmalı: `create_`, `alter_`, `add_`, `drop_`, `rename_`.
- Tek bir migration tek bir mantıksal değişiklik yapar.

```
✅ DOĞRU
20260315120100_create_leads.sql
20260315120200_create_projects.sql

❌ YASAK — İki tablo aynı migration'da
20260315120100_create_leads_and_projects.sql
```

---

## 2. Migration Dosya Yapısı

Her migration dosyası şu şablonu takip eder:

```sql
-- Migration: Leads tablosunu oluştur
-- Tarih: 2026-03-15
-- Ajan: Backend Specialist

-- ============================================================
-- UP (İleri)
-- ============================================================

-- 1. Tablo oluştur
CREATE TABLE public.leads (
  id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT        NOT NULL,
  email       TEXT,
  phone       TEXT,
  stage       TEXT        NOT NULL DEFAULT 'new',
  source      TEXT,
  notes       TEXT,
  assigned_to UUID        REFERENCES public.profiles(id) ON DELETE SET NULL,
  created_by  UUID        REFERENCES public.profiles(id) ON DELETE SET NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 2. Indexler
CREATE INDEX idx_leads_stage      ON public.leads(stage);
CREATE INDEX idx_leads_created_at ON public.leads(created_at DESC);
CREATE INDEX idx_leads_assigned   ON public.leads(assigned_to);

-- 3. RLS aktif et
ALTER TABLE public.leads ENABLE ROW LEVEL SECURITY;

-- 4. RLS politikaları — rol bazlı erişim
-- Giriş yapmış herkes okuyabilir
CREATE POLICY "leads_select_authenticated"
  ON public.leads FOR SELECT
  USING (auth.uid() IS NOT NULL);

-- Manager ve üstü ekleyebilir
CREATE POLICY "leads_insert_manager"
  ON public.leads FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('manager', 'admin', 'super_admin')
    )
  );

-- Manager ve üstü güncelleyebilir
CREATE POLICY "leads_update_manager"
  ON public.leads FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('manager', 'admin', 'super_admin')
    )
  );

-- Yalnızca admin ve üstü silebilir
CREATE POLICY "leads_delete_admin"
  ON public.leads FOR DELETE
  USING (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('admin', 'super_admin')
    )
  );

-- 5. updated_at otomatik güncelleme trigger'ı
CREATE OR REPLACE FUNCTION public.update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER leads_updated_at
  BEFORE UPDATE ON public.leads
  FOR EACH ROW
  EXECUTE FUNCTION public.update_updated_at();

-- ============================================================
-- DOWN (Geri Alma) — Rollback için yorum olarak tutulur
-- ============================================================
-- DROP TRIGGER IF EXISTS leads_updated_at ON public.leads;
-- DROP POLICY IF EXISTS "leads_delete_admin" ON public.leads;
-- DROP POLICY IF EXISTS "leads_update_manager" ON public.leads;
-- DROP POLICY IF EXISTS "leads_insert_manager" ON public.leads;
-- DROP POLICY IF EXISTS "leads_select_authenticated" ON public.leads;
-- DROP INDEX IF EXISTS idx_leads_assigned;
-- DROP INDEX IF EXISTS idx_leads_created_at;
-- DROP INDEX IF EXISTS idx_leads_stage;
-- DROP TABLE IF EXISTS public.leads;
```

---

## 3. Migration İçerik Kontrol Listesi

Her migration dosyasında şunlar bulunmalıdır:

- [ ] Dosya başında yorum bloğu: açıklama, tarih, sorumlu
- [ ] **UP** bölümü: tablo/sütun/index oluşturma
- [ ] `created_at` ve `updated_at` sütunları: `TIMESTAMPTZ NOT NULL DEFAULT now()`
- [ ] `updated_at` trigger'ı
- [ ] RLS aktif: `ALTER TABLE ... ENABLE ROW LEVEL SECURITY`
- [ ] RLS politikaları: SELECT, INSERT, UPDATE, DELETE için rol bazlı kurallar
- [ ] **DOWN** bölümü: geri alma SQL'leri yorum olarak
- [ ] DOWN bölümü UP'ın tam tersini yapıyor mu? (LIFO sırası)

---

## 4. RLS Politika Desenleri

Bu projede tek bir organizasyon (Spektrum Creative) vardır. RLS politikaları `profiles.role` sütununa göre yazılır:

```sql
-- Giriş yapmış herkes okur (viewer dahil)
CREATE POLICY "tablo_select"
  ON public.tablo FOR SELECT
  USING (auth.uid() IS NOT NULL);

-- Manager ve üstü yazar
CREATE POLICY "tablo_insert"
  ON public.tablo FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('manager', 'admin', 'super_admin')
    )
  );

-- Admin ve üstü siler
CREATE POLICY "tablo_delete"
  ON public.tablo FOR DELETE
  USING (
    EXISTS (
      SELECT 1 FROM public.profiles
      WHERE id = auth.uid()
      AND role IN ('admin', 'super_admin')
    )
  );
```

Her tablo için rol gereksinimleri farklı olabilir — iş mantığına göre ayarla. `organization_members` tablosu bu projede yoktur.

---

## 5. DOWN (Rollback) Zorunluluğu

Her migration dosyasının sonunda **DOWN bölümü** yorum olarak yer alır. UP işleminin tam tersini yapar.

```sql
-- ✅ DOĞRU — DOWN bölümü mevcut ve UP'ın tersi (LIFO)
-- DOWN:
-- DROP TRIGGER IF EXISTS leads_updated_at ON public.leads;
-- DROP POLICY IF EXISTS "leads_select_authenticated" ON public.leads;
-- DROP TABLE IF EXISTS public.leads;

-- ❌ YASAK — DOWN bölümü yok
```

DOWN olmadan migration commit edilemez.

---

## 6. Sütun Ekleme / Değiştirme Migration'ları

```sql
-- ✅ DOĞRU — Sütun ekleme
ALTER TABLE public.leads ADD COLUMN source TEXT;
ALTER TABLE public.leads ADD COLUMN priority INTEGER NOT NULL DEFAULT 0;

CREATE INDEX idx_leads_priority ON public.leads(priority);

-- DOWN:
-- DROP INDEX IF EXISTS idx_leads_priority;
-- ALTER TABLE public.leads DROP COLUMN IF EXISTS priority;
-- ALTER TABLE public.leads DROP COLUMN IF EXISTS source;
```

Kurallar:
- `NOT NULL` sütun eklerken `DEFAULT` değeri ZORUNLU.
- Sütun silme migration'ı ayrı dosyada olmalı (riskli operasyon).

---

## 7. Index Stratejisi

```sql
-- Her tabloda minimum indexler:
CREATE INDEX idx_tabloadı_created_at ON public.tabloadı(created_at DESC); -- Sıralama

-- Sık sorgulanan sütunlar için:
CREATE INDEX idx_leads_stage    ON public.leads(stage);    -- Filtreleme
CREATE INDEX idx_leads_email    ON public.leads(email);    -- Arama

-- UNIQUE constraint:
CREATE UNIQUE INDEX idx_leads_email_unique ON public.leads(email);
-- NOT: org_id ile bileşik UNIQUE gerekmez — tek organizasyon vardır
```

---

## 8. Seed Verisi Kuralları

```
supabase/seed.sql    # Geliştirme ve test ortamı için örnek veri
```

```sql
-- ✅ DOĞRU — Gerçekçi ama anonim test verisi
INSERT INTO public.profiles (id, full_name, role) VALUES
  ('00000000-0000-0000-0000-000000000001', 'Test Admin', 'super_admin'),
  ('00000000-0000-0000-0000-000000000002', 'Test Manager', 'manager'),
  ('00000000-0000-0000-0000-000000000003', 'Test Viewer', 'viewer')
ON CONFLICT DO NOTHING;

INSERT INTO public.leads (id, name, email, stage) VALUES
  (gen_random_uuid(), 'Ahmet Yılmaz', 'ahmet@example.com', 'new'),
  (gen_random_uuid(), 'Ayşe Demir',  'ayse@example.com',  'contacted'),
  (gen_random_uuid(), 'Mehmet Kaya', 'mehmet@example.com', 'qualified')
ON CONFLICT DO NOTHING;
```

Kurallar:
- **Production (canlı) verisi seed dosyasında YASAKTIR.**
- Seed UUID'leri deterministik olmalı (test'lerde referans edilebilir).
- E-posta adresleri `@example.com` domain'i kullanır (RFC 2606).
- Seed dosyası idempotent olmalı: `ON CONFLICT DO NOTHING`.
- Seed dosyası yalnızca `development` ve `test` ortamlarında çalıştırılır.

---

## 9. Kesin Yasaklar

1. **RLS olmadan tablo oluşturmak YASAKTIR.**
2. **DOWN (rollback) bölümü olmadan migration commit etmek YASAKTIR.**
3. **Tek migration'da birden fazla tablo oluşturmak YASAKTIR.**
4. **Seed dosyasında gerçek müşteri/kullanıcı bilgisi YASAKTIR.**
5. **Production ortamında seed çalıştırmak YASAKTIR.**
6. **Migration dosyasını push edildikten sonra düzenlemek YASAKTIR.** Yeni migration oluştur.
7. **`organization_members` tablosuna referans vermek YASAKTIR.** Bu tablo bu projede yoktur.
