# 🚀 Panduan Deployment ke Vercel

Panduan lengkap untuk deploy aplikasi Email Routing Manager ke Vercel dengan Supabase sebagai database.

## 📋 Prerequisites

Sebelum deploy, pastikan Anda memiliki:

1. ✅ **Akun Vercel** - [Daftar di vercel.com](https://vercel.com)
2. ✅ **Akun Supabase** - [Daftar di supabase.com](https://supabase.com)
3. ✅ **Repository GitHub** - Kode sudah di-push ke GitHub
4. ✅ **Cloudflare API Token** - Untuk email routing functionality

## 🗄️ Setup Supabase Database

### 1. Buat Project Supabase

1. Login ke [Supabase Dashboard](https://app.supabase.com)
2. Klik **"New Project"**
3. Isi detail project:
   - **Name**: Email Routing Manager
   - **Database Password**: Simpan password ini (akan digunakan di connection string)
   - **Region**: Pilih region terdekat
4. Tunggu project selesai dibuat (~2 menit)

### 2. Jalankan Database Migration

1. Buka **SQL Editor** di Supabase Dashboard
2. Copy isi file `supabase-schema.sql` dari repository
3. Paste ke SQL Editor dan klik **"Run"**
4. Verifikasi tabel sudah dibuat di **Table Editor**

### 3. Dapatkan Credentials Supabase

Di **Project Settings > API**:

- **Project URL**: `https://xxx.supabase.co`
- **Anon/Public Key**: `eyJhbGc...` (untuk client-side)
- **Service Role Key**: `eyJhbGc...` (untuk server-side, RAHASIA!)

Di **Project Settings > Database**:

- **Connection String (Pooling)**: 
  ```
  postgresql://postgres.xxx:[PASSWORD]@xxx.pooler.supabase.com:6543/postgres
  ```
  ⚠️ **PENTING**: Gunakan **Pooling URL** (port 6543) untuk Vercel!

## 🚀 Deploy ke Vercel

### 1. Import Project ke Vercel

1. Login ke [Vercel Dashboard](https://vercel.com/dashboard)
2. Klik **"Add New..." > Project**
3. Import repository GitHub Anda
4. Vercel akan auto-detect Next.js framework

### 2. Configure Build Settings

Vercel akan otomatis menggunakan settings dari `vercel.json`:

- **Build Command**: `prisma generate && next build`
- **Install Command**: `npm install`
- **Framework**: Next.js

Jika perlu override, bisa diubah di **Build & Development Settings**.

### 3. Setup Environment Variables

Di **Environment Variables** section, tambahkan:

#### Supabase Configuration
```env
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGc...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGc...
```

#### Database Configuration
```env
DATABASE_URL=postgresql://postgres.xxx:[PASSWORD]@xxx.pooler.supabase.com:6543/postgres
```

⚠️ **PENTING**: 
- Gunakan **Pooling URL** (port 6543), bukan Direct URL (port 5432)
- Ganti `[PASSWORD]` dengan database password Supabase Anda

#### Application Configuration (Optional)
```env
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://your-app.vercel.app
```

### 4. Deploy!

1. Klik **"Deploy"**
2. Tunggu build selesai (~2-3 menit)
3. Aplikasi akan live di `https://your-app.vercel.app`

## ✅ Verifikasi Deployment

### 1. Test Aplikasi

1. Buka URL Vercel Anda
2. Seharusnya langsung masuk ke dashboard (no login required)
3. Test fitur:
   - ✅ Konfigurasi Cloudflare API
   - ✅ Buat email routing baru
   - ✅ Hapus email routing
   - ✅ Copy email ke clipboard

### 2. Check Database Connection

1. Buka **Vercel Deployment Logs**
2. Pastikan tidak ada error Prisma/Database
3. Verifikasi data tersimpan di Supabase Table Editor

### 3. Monitor Performance

Di Vercel Dashboard:
- **Analytics**: Monitor traffic dan performance
- **Logs**: Check runtime logs untuk errors
- **Insights**: Web Vitals dan Core Web Vitals

## 🔧 Troubleshooting

### Error: "Can't reach database server"

**Penyebab**: Menggunakan Direct URL instead of Pooling URL

**Solusi**: 
1. Buka Vercel Project Settings > Environment Variables
2. Update `DATABASE_URL` dengan **Pooling URL** (port 6543)
3. Redeploy

### Error: "Invalid API key"

**Penyebab**: Supabase keys salah atau tidak di-set

**Solusi**:
1. Verifikasi keys di Supabase Dashboard > Project Settings > API
2. Update environment variables di Vercel
3. Redeploy

### Error: "Prisma schema not found"

**Penyebab**: Build command tidak menjalankan `prisma generate`

**Solusi**:
1. Pastikan `vercel.json` ada di root project
2. Build command harus: `prisma generate && next build`
3. Redeploy

### Build Failed: TypeScript/ESLint Errors

**Solusi**: Sudah di-handle di `next.config.ts`:
```typescript
typescript: {
  ignoreBuildErrors: true,
},
eslint: {
  ignoreDuringBuilds: true,
}
```

Jika masih error, check Vercel build logs untuk detail.

## 🔄 Update Deployment

### Auto Deploy (Recommended)

Vercel otomatis deploy setiap push ke branch `main`:

```bash
git add .
git commit -m "Update feature"
git push origin main
```

### Manual Deploy

Di Vercel Dashboard:
1. Pilih project
2. Klik **"Deployments"**
3. Klik **"Redeploy"** pada deployment terakhir

## 🔐 Security Best Practices

1. ✅ **Environment Variables**: Jangan hardcode credentials di kode
2. ✅ **Service Role Key**: Hanya gunakan di server-side API routes
3. ✅ **HTTPS**: Vercel otomatis provide SSL certificate
4. ✅ **Row Level Security**: Enable RLS di Supabase untuk production
5. ✅ **API Rate Limiting**: Consider implementing rate limiting

## 📊 Monitoring & Maintenance

### Vercel Analytics
- Enable di Project Settings > Analytics
- Monitor real-time traffic dan performance

### Supabase Monitoring
- **Database Health**: Check di Supabase Dashboard
- **API Usage**: Monitor di Project Settings > Usage
- **Logs**: Check di Logs Explorer

### Regular Maintenance
- Update dependencies: `npm update`
- Check Vercel/Supabase status pages
- Monitor error logs weekly

## 💡 Tips & Optimization

### 1. Enable Caching
Tambahkan di `next.config.ts`:
```typescript
headers: async () => [
  {
    source: '/api/:path*',
    headers: [
      { key: 'Cache-Control', value: 'public, s-maxage=60, stale-while-revalidate=120' }
    ]
  }
]
```

### 2. Database Optimization
- Use Supabase connection pooling (sudah configured)
- Add indexes untuk query yang sering digunakan
- Monitor slow queries di Supabase Dashboard

### 3. Performance Monitoring
- Enable Vercel Speed Insights
- Monitor Core Web Vitals
- Optimize images dengan Next.js Image component

## 🆘 Support

Jika masih ada masalah:

1. **Vercel Docs**: [vercel.com/docs](https://vercel.com/docs)
2. **Supabase Docs**: [supabase.com/docs](https://supabase.com/docs)
3. **Next.js Docs**: [nextjs.org/docs](https://nextjs.org/docs)
4. **GitHub Issues**: Buat issue di repository

---

**Selamat! 🎉** Aplikasi Anda sekarang live di Vercel dengan Supabase database!
