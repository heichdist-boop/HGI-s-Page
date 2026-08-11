# 🚀 Higgs Games APK Landing Page (Free Hosting: Vercel + Supabase)

Landing Page download APK dengan desain & layout **Higgs Games** (Mint-Teal theme & 3D Glossy Orange Buttons) yang siap dideploy 100% gratis menggunakan **Vercel** dan **Supabase Storage**.

---

## 📁 Struktur File Proyek

- `index.html`: Layout HTML utama (Mobile-First & Responsive).
- `css/style.css`: Desain visual Higgs Games (Header Mint, Nav Tabs, Glossy 3D Orange Download Buttons).
- `js/config.js`: **File konfigurasi utama** tempat Anda mengubah link APK & nama aplikasi.
- `js/app.js`: Logika interaktif unduhan & notifikasi toast.
- `assets/`: Logo & Banner visual game.
- `vercel.json`: Konfigurasi deployment gratis di Vercel.

---

## ☁️ Langkah 1: Upload File APK ke Supabase Storage (Gratis 1 GB Total, Maks 50 MB / file)

1. Buka [Supabase.com](https://supabase.com) dan **Sign Up / Login** (Gratis).
2. Buat **New Project** baru (misal diberi nama `my-apk-storage`).
3. Di menu sebelah kiri, klik **Storage** -> klik **New Bucket**.
4. Beri nama bucket `apks`, dan **WAJIB centang toggle "Public Bucket"** agar file bisa diunduh langsung tanpa login.
5. Upload file `.apk` Anda (misal `Higgs_Domino.apk` dan `Higgs_Domino_S.apk`) ke dalam bucket `apks`.
> ⚠️ **Catatan Penting Supabase Free Tier:** Batasan ukuran **per file** di Supabase Storage versi gratis adalah **50 MB**. Jika file APK Anda melebihi 50 MB, lihat *Langkah Alternatif* di bawah.
6. Klik pada file APK yang sudah diupload -> pilih **Get Public URL** (salin URL tersebut).

---

## ⚙️ Langkah 2: Masukkan URL APK ke `js/config.js`

Buka file `js/config.js` di editor ini, lalu ganti `downloadUrl` dengan URL publik Supabase yang Anda dapatkan di Langkah 1:

```javascript
const APP_CONFIG = {
  appName: "Higgs Games",
  
  // Link Versi 32-Bit
  dominoApk: {
    title: "32-Bit",
    filename: "Higgs_Game_Island_32bit.apk",
    fileSize: "32-Bit APK",
    downloadUrl: "https://www.mediafire.com/file/ca3o22vnk4q7jc5/Higgs_Game_Island_32bit.apk/file"
  },

  // Link Versi 64-Bit
  dominoSApk: {
    title: "64-Bit",
    filename: "Higgs_Game_Island_64bit.apk",
    fileSize: "64-Bit APK",
    downloadUrl: "https://www.mediafire.com/file/1zv7m47kbrcl5ni/Higgs_Game_Island_64bit.apk/file"
  }
};
```

---

## ⚡ Langkah 3: Deploy Website Gratis ke Vercel

### Cara A: Lewat Dashboard Vercel (Paling Mudah)
1. Push / Upload folder proyek ini ke repository **GitHub** Anda.
2. Buka [Vercel.com](https://vercel.com) -> Login dengan akun GitHub.
3. Klik **"Add New Project"** -> Pilih repository GitHub proyek ini.
4. Klik **Deploy**!
5. Dalam waktu 15-30 detik, website landing page Anda sudah live dengan domain gratis seperti `hgi-apk.vercel.app` (dan bisa dipasang Custom Domain gratis).

### Cara B: Lewat Vercel CLI (Terminal)
Jalankan perintah ini di terminal:
```bash
npx vercel
```
Ikuti petunjuk di layar, lalu ketik `y` untuk deploy.

---

## 💡 Alternatif Jika Ukuran File APK > 50 MB

Jika file APK Anda **melebihi 50 MB** (batas maksimal per file di Supabase Storage Free Tier), Anda bisa menggunakan alternatif penyimpanan gratis berikut:

1. **GitHub Releases** (Sangat Direkomendasikan)
   - Gratis hingga **2 GB per file**.
   - Buat Release di repository GitHub Anda, upload file APK, lalu ambil link direct download file dari Asset Release tersebut.
2. **Cloudflare R2**
   - Gratis 10 GB total storage dengan free egress (kuota unduhan gratis).
3. **Google Drive**
   - Dapatkan direct download link dari file Google Drive yang sudah di-share publik.

Setelah mendapatkan link unduhnya, Anda tinggal memasukkan link tersebut ke `downloadUrl` di [config.js](file:///c:/HGIPage/js/config.js).
