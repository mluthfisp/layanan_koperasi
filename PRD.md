# PRD: Aplikasi Layanan Koperasi Putra Sangga Buana

## 1. Ringkasan & Tujuan Proyek
- **Deskripsi Singkat:** Aplikasi ini untuk mempermudah pencatatan pemasukan dan pengeluaran pada Koperasi
- **Masalah yang Diselesaikan:** Pencatatan rapih agar mudah terlihat jelas semua laporan transaksinya.
- **Target Pengguna:** Hanya user yang terdaftar sebagai anggota Koperasi Putra Sangga Buana.
- **Target MVP (Minimum Viable Product):** Menampilkan semua rekap laporan dan beberapa info penting terkait Koperasi

---

## 2. Tech Stack & Arsitektur
- **Frontend:** Next.js 15 (App Router)
- **Backend / API:** Next.js Server Actions
- **Database & ORM:** [Contoh: PostgreSQL (Supabase) dengan Prisma ORM / SQLite]
- **Autentikasi:** [Contoh: NextAuth.js / Clerk / Supabase Auth / Tanpa Login (Local Storage)]
- **Deployment / Hosting:** [Contoh: Vercel / Docker / VPS]

---

## 3. Fitur Utama (Functional Requirements)

### Fitur 1: [Nama Fitur Pertama, misal: Manajemen Tugas]
- **User Story:** Sebagai pengguna, saya ingin [melakukan aksi X] agar [mendapatkan hasil Y].
- **Alur Kerja (Flow):**
  1. Pengguna membuka halaman `[nama halaman/route]`.
  2. Pengguna mengisi form `[field A, field B]` dan menekan tombol `[Simpan]`.
  3. Sistem memvalidasi input dan menyimpan data ke database.
  4. Tampilan langsung diperbarui tanpa perlu reload halaman.
- **Aturan & Validasi (Edge Cases):**
  - Input `[field A]` wajib diisi, maksimal `[50]` karakter.
  - Jika gagal menyimpan, tampilkan notifikasi error yang jelas.

### Fitur 2: [Nama Fitur Kedua, misal: Filter & Pencarian]
- **User Story:** Sebagai pengguna, saya ingin [melakukan aksi X] agar [mendapatkan hasil Y].
- **Alur Kerja (Flow):**
  1. [Langkah 1]
  2. [Langkah 2]
- **Aturan & Validasi:**
  - [Aturan spesifik]

*(Tambahkan Fitur 3, 4, dst. sesuai kebutuhan MVP Anda)*

---

## 4. Struktur Data / Skema Database
*(Berikan gambaran model data agar AI tidak salah membuat relasi atau nama kolom)*

```prisma
// Contoh format model data (bisa disesuaikan)
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  items     Item[]
  createdAt DateTime @default(now())
}

model Item {
  id          String   @id @default(cuid())
  title       String
  description String?
  status      String   @default("PENDING") // PENDING, IN_PROGRESS, DONE
  userId      String
  user        User     @relation(fields: [userId], references: [id])
  createdAt   DateTime @default(now())
}
```

---

## 5. Struktur Halaman & UI/UX
- **`/` (Landing Page):** [Deskripsi singkat tampilan halaman depan & tombol CTA utama]
- **`/dashboard` (Halaman Utama):** [Layout utama, misal: sidebar di kiri, ringkasan statistik di atas, tabel/kartu data di tengah]
- **`/settings` (Pengaturan):** [Form profil atau preferensi aplikasi]
- **Gaya Desain:** [Contoh: Minimalis, Clean, mendukung Dark Mode, Mobile-First / Responsif]

---

## 6. Batasan & Larangan (Out of Scope & AI Rules)
*(Aturan penting agar AI tidak menambahkan fitur yang tidak diminta atau mengubah kode sembarangan)*
- **Jangan kerjakan dulu (Out of Scope MVP):**
  - Fitur pembayaran / payment gateway.
  - Integrasi notifikasi email / WhatsApp.
  - Multi-bahasa (fokus Bahasa Indonesia dulu).
- **Aturan Penulisan Kode untuk AI:**
  - Gunakan TypeScript yang ketat (hindari penggunaan tipe `any`).
  - Pisahkan logika bisnis dari komponen UI.
  - Buat komponen yang kecil dan dapat digunakan ulang (*reusable*).
  - Selalu tanyakan atau konfirmasi sebelum mengubah struktur file yang sudah ada.

---

## 7. Rencana Pengerjaan Bertahap (Implementation Phases)
*(Minta AI mengerjakan per fase agar tidak terjadi banyak error sekaligus)*
- [ ] **Fase 1:** Setup proyek, konfigurasi database, dan struktur folder dasar.
- [ ] **Fase 2:** Implementasi autentikasi pengguna dan layout dasar (`/dashboard`).
- [ ] **Fase 3:** Pembuatan CRUD untuk [Fitur 1].
- [ ] **Fase 4:** Pembuatan [Fitur 2], penyempurnaan UI/UX, dan penanganan error.
