---
paths:
  - "src/middleware.ts"
  - "src/lib/auth/**"
  - "src/app/(auth)/**"
---

# Auth Kuralları — Kimlik Doğrulama ve Oturum Yönetimi

Bu kurallar Supabase Auth akışı, middleware ile route koruması ve oturum yönetimi için geçerlidir.

---

## 1. Auth Mimarisi Özeti

Spektrum OS, Supabase Dashboard'da elle oluşturulmuş yetkili hesaplara sahip kapalı bir sistemdir. Kayıt (register) formu, "Şifremi Unuttum" public endpoint'i ve e-posta doğrulama akışı **yoktur**.

```
Kullanıcı İsteği
    │
    ▼
middleware.ts ──── Oturum var mı? ──── Hayır ──→ /login'e yönlendir
    │
    │ Evet
    ▼
  Korumalı sayfa / API route
    │
    ▼
  Rol kontrolü → Yetersiz rol → 403
```

Tüm auth işlemleri Supabase Auth üzerine kurulur. Özel auth çözümü (custom JWT, session store vb.) YASAKTIR.

---

## 2. middleware.ts — Route Koruması

```typescript
// src/middleware.ts
import { NextRequest, NextResponse } from 'next/server';
import { createServerClient } from '@supabase/ssr';

// Korumasız (public) rotalar — SADECE bunlar auth gerektirmez
const PUBLIC_ROUTES = [
  '/',           // Public site ana sayfa
  '/login',      // Login sayfası (TEK auth sayfası)
  '/api/webhooks', // n8n webhook'ları kendi secret'ını doğrular
];

function isPublicRoute(pathname: string): boolean {
  return PUBLIC_ROUTES.some(route =>
    pathname === route || pathname.startsWith(`${route}/`)
  );
}

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Public rotalar kontrolsüz geçer
  if (isPublicRoute(pathname)) {
    return NextResponse.next();
  }

  let response = NextResponse.next({ request });

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) => {
            request.cookies.set(name, value);
            response.cookies.set(name, value, options);
          });
        },
      },
    }
  );

  // Oturumu yenile ve doğrula (getUser — token sunucu tarafında doğrulanır)
  const { data: { user }, error } = await supabase.auth.getUser();

  if (error || !user) {
    const loginUrl = new URL('/login', request.url);
    loginUrl.searchParams.set('redirect', pathname);
    return NextResponse.redirect(loginUrl);
  }

  return response;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

Kurallar:
- `getUser()` kullan, `getSession()` değil — `getUser()` token'ı sunucu tarafında doğrular.
- `PUBLIC_ROUTES` listesine `/register`, `/forgot-password`, `/reset-password` gibi rotalar **eklenmez** — bu sayfalar mevcut değildir.
- Webhook endpoint'leri public'tir; kendi secret doğrulamasını yapar.

---

## 3. Auth Sayfaları — (auth) Route Group

Bu projede yalnızca **login** sayfası vardır. Register, forgot-password, reset-password ve verify-email sayfaları kesinlikle oluşturulmaz.

```
src/app/(auth)/
├── login/
│   └── page.tsx        # Giriş sayfası — TEK auth sayfası
└── layout.tsx          # Auth sayfaları ortak layout (minimal, logo + form)
```

```typescript
// ✅ DOĞRU — Login akışı
"use client";
import { createClient } from '@/lib/supabase/client';
import { useRouter } from 'next/navigation';

export default function LoginPage() {
  const router = useRouter();

  async function handleLogin(formData: FormData) {
    const supabase = createClient();

    const { error } = await supabase.auth.signInWithPassword({
      email: formData.get('email') as string,
      password: formData.get('password') as string,
    });

    if (error) {
      // Hata göster (Türkçe mesaj) — şifre veya e-posta detayını açıklama
      return;
    }

    const redirect = new URLSearchParams(window.location.search).get('redirect');
    router.push(redirect ?? '/admin');
  }

  // ... form JSX
}
```

```typescript
// ❌ YASAK — Register sayfası veya formu
// src/app/(auth)/register/ — BU DIZIN OLUŞTURULAMAZ
// supabase.auth.signUp() — BU ÇAĞRI YAPILMAZ
```

---

## 4. Oturum Yönetimi Yardımcıları

```
src/lib/auth/
├── session.ts    # getCurrentUser() — oturum + profil
├── roles.ts      # Rol kontrolü (viewer, manager, admin, super_admin)
└── guards.ts     # Sunucu tarafı auth guard fonksiyonları
```

### 4.1 Kullanıcı Bilgisi Alımı

```typescript
// src/lib/auth/session.ts
import { createServerClient } from '@/lib/supabase/server';
import type { UserRole } from './roles';

export interface AuthUser {
  id: string;
  email: string;
  role: UserRole;
  full_name: string | null;
}

export async function getCurrentUser(): Promise<AuthUser | null> {
  const supabase = await createServerClient();
  const { data: { user }, error } = await supabase.auth.getUser();

  if (error || !user) return null;

  const { data: profile } = await supabase
    .from('profiles')
    .select('role, full_name')
    .eq('id', user.id)
    .single();

  if (!profile) return null;

  return {
    id: user.id,
    email: user.email!,
    role: profile.role as UserRole,
    full_name: profile.full_name,
  };
}
```

### 4.2 Rol Kontrolü

```typescript
// src/lib/auth/roles.ts

export type UserRole = 'viewer' | 'manager' | 'admin' | 'super_admin';

const ROLE_HIERARCHY: Record<UserRole, number> = {
  viewer: 1,
  manager: 2,
  admin: 3,
  super_admin: 4,
};

export function hasMinimumRole(userRole: UserRole, requiredRole: UserRole): boolean {
  return ROLE_HIERARCHY[userRole] >= ROLE_HIERARCHY[requiredRole];
}
```

### 4.3 Server Component Guard

```typescript
// src/lib/auth/guards.ts
import { getCurrentUser } from './session';
import { hasMinimumRole, type UserRole } from './roles';
import { redirect } from 'next/navigation';

export async function requireAuth() {
  const user = await getCurrentUser();
  if (!user) redirect('/login');
  return user;
}

export async function requireRole(minimumRole: UserRole) {
  const user = await requireAuth();
  if (!hasMinimumRole(user.role, minimumRole)) redirect('/admin');
  return user;
}
```

---

## 5. Server Component'lerde Auth Kullanımı

```typescript
// ✅ DOĞRU — Guard fonksiyonuyla kısa ve güvenli
import { requireAuth } from '@/lib/auth/guards';

export default async function DashboardPage() {
  const user = await requireAuth();
  // user.id, user.role, user.full_name kullanılabilir
}

// ✅ DOĞRU — Belirli rol gerektiren sayfa
import { requireRole } from '@/lib/auth/guards';

export default async function AdminSettingsPage() {
  const user = await requireRole('admin');
  // Yalnızca admin ve super_admin erişebilir
}
```

```typescript
// ❌ YANLIŞ — İstemci tarafında route koruması
"use client";
export default function DashboardPage() {
  useEffect(() => {
    supabase.auth.getUser().then(({ data }) => {
      if (!data.user) router.push('/login'); // Auth flash riski!
    });
  }, []);
}
```

Route koruması her zaman sunucu tarafında yapılır: `middleware.ts` (birincil) + Server Component guard (ikincil).

---

## 6. Auth Cookie Güvenliği

Supabase SSR kütüphanesi cookie ayarlarını otomatik yönetir:

- `httpOnly: true` — JavaScript ile erişilemez (XSS koruması)
- `secure: true` — Yalnızca HTTPS (production)
- `sameSite: 'lax'` — CSRF koruması

Manuel cookie yönetimi YASAKTIR.

---

## 7. Kesin Yasaklar

1. **`supabase.auth.signUp()` çağrısı KESİNLİKLE YASAKTIR.** Kullanıcılar yalnızca Supabase Dashboard'dan elle oluşturulur.
2. **Register, forgot-password, reset-password, verify-email sayfaları oluşturmak YASAKTIR.**
3. **Özel auth çözümü (custom JWT, session store) YASAKTIR.**
4. **`getSession()` ile auth kontrolü YASAKTIR.** Her zaman `getUser()` kullan.
5. **İstemci tarafında route koruması YASAKTIR.** Middleware + Server Component guard kullan.
6. **Şifreleri veya e-posta adreslerini loglamak YASAKTIR.**
7. **Auth token'ı `localStorage`'da saklamak YASAKTIR.**
8. **Rol kontrolü olmadan admin operasyonu çalıştırmak YASAKTIR.**
