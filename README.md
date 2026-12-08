# Web Portofolio

Portofolio statis berbasis Astro dan Markdown, siap di-host gratis menggunakan GitHub Pages.

## Menjalankan lokal

```bash
npm install
npm run dev
```

Build produksi dan pemeriksaan TypeScript:

```bash
npm run build
```

## Mengganti identitas

Informasi profil dan kontak utama berada di `src/pages/index.astro` dan `src/layouts/BaseLayout.astro`.

## Menambah project

Duplikasi salah satu file di `src/content/projects/`. Nama file akan menjadi URL project. Frontmatter yang tersedia:

```yaml
title: "Nama Project"
description: "Deskripsi singkat"
date: 2026-10-24
category: "Website"
technologies: ["Astro", "TypeScript"]
featured: true
status: "Selesai"
accent: "lime" # lime, orange, violet, atau blue
demo: "https://example.com" # opsional
github: "https://github.com/username/repo" # opsional
```

## Deploy ke GitHub Pages

1. Buat repository GitHub dan push proyek ini ke branch `main`.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **GitHub Actions**.
4. Push berikutnya akan menjalankan workflow `.github/workflows/deploy.yml`.

Untuk custom domain, set environment variable `SITE_URL` atau ganti nilai `site` dalam `astro.config.mjs`.

## Pengelolaan konten

Website ini sengaja dibuat raw dan statis tanpa panel admin atau CMS. Semua project disimpan sebagai file Markdown di `src/content/projects/` dan perubahan dilakukan langsung melalui Git.

Setelah menambah atau mengubah project, jalankan `npm run build` untuk memeriksa hasilnya, lalu commit dan push ke GitHub:

```bash
git add src/content/projects
git commit -m "Update project portfolio"
git push origin main
```
