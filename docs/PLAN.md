# Plan — Dashboard Risk-Based Asset Monitoring 2027

Status: **DRAFT untuk review** · Fase: analisa & perencanaan (belum ada kode)
Sumber: `source/Template_Matriks_Risiko_Monitoring_Aset_2027.xlsx`
Tanggal: 19 Nov 2026

---

> Analisa detail per kolom (tipe data, format, validasi, formula, lookup, bug formula) dan matriks pemilihan chart ada di **`docs/ANALISA_EXCEL.md`**.

## 1. Ringkasan eksekutif

Excel ini bukan laporan, tetapi sebuah **alat kerja** dengan alur: Master Aset → Penilaian Risiko (6 indikator berbobot) → Kategori → Frekuensi dan Jadwal Monitoring. Web app harus menggantikan alur kerja itu, bukan hanya menampilkan grafik.

Ada tiga hal yang paling menentukan desain:

1. **Cakupan penilaian baru 1 dari 136 aset (0,7%).** Dashboard yang memasang skor rata-rata atau pie kategori sebagai angka utama akan menyesatkan. Cerita utama saat ini adalah *coverage* dan *kualitas data*, lalu bergeser ke *risiko* ketika penilaian sudah berjalan.
2. **Kualitas data bermasalah** (lihat §2.4). Aplikasi harus menandai masalah ini secara eksplisit, bukan menyembunyikannya.
3. **Logika skor harus punya satu sumber kebenaran** (Postgres). Logika itu harus bisa dikalibrasi (bobot dan ambang batas) dengan versi, supaya skor historis tetap bisa dijelaskan.

---

## 2. Analisa Excel

### 2.1 Struktur sheet

| Sheet | Peran | Jenis | Dimigrasi ke |
|---|---|---|---|
| Petunjuk | Panduan 5 langkah, metode, batasan | Statis | Halaman "Panduan" + tooltip kontekstual |
| Master Aset | 14 kolom, 136 baris terisi (kapasitas 200) | **Input** | Tabel `assets` |
| Penilaian Risiko | ID, tanggal, 6 skor, override, catatan, tindak lanjut, PIC, target; kolom identitas, skor, kategori, frekuensi dan metode berupa formula | **Input + turunan** | `assessments` (+ skor dihitung di DB) |
| Jadwal Monitoring | Semua kolom formula (interval, jatuh tempo, status) | **Turunan** | View `v_monitoring_schedule` + tabel `monitoring_events` |
| Dashboard | 3 KPI + tabel jumlah per kategori | Turunan | Halaman Dashboard |
| Kriteria Skor | Rubrik deskriptif skor 1–5 per indikator | Referensi | Tabel `score_criteria` (tampil di form) |
| Parameter | Bobot, ambang kategori, frekuensi, metode | Konfigurasi | `scoring_params` (berversi) |

### 2.2 Logika bisnis (direplikasi persis)

```
skor_total = Σ(skor_i × bobot_i) / 5 × 100     // hanya jika 6 indikator terisi; rentang efektif 20–100
bobot      = Legalitas 0,20 · Penguasaan 0,25 · Kondisi Fisik 0,15
             Pemanfaatan 0,15 · Lokasi 0,10 · Nilai Strategis 0,15
kategori   = override=YA → Critical
             skor kosong → BELUM LENGKAP
             ≥80 Critical · ≥60 High · ≥40 Medium · else Low
interval   = Critical 1 bln · High 3 · Medium 6 · Low 12
jatuh_tempo= tgl_monitoring_terakhir + interval (EDATE)
status     = Belum dapat dijadwalkan | Isi tgl monitoring terakhir | Jatuh tempo/overdue (< hari ini) | Terjadwal
```

Contoh verifikasi dari baris terisi: aset 251116 dengan skor (1,2,4,3,3,2) → 47,0 → Medium. Hitungan ini akan menjadi test case parity.

Arah skala: **1 = risiko sangat rendah, 5 = risiko sangat tinggi** (mis. legalitas 5 = sengketa aktif).

### 2.3 Profil data

- **136 aset:** 121 Bangunan, 15 Tanah, 0 Gabungan.
- **Wilayah:** DKI Jakarta 118, Jawa Barat 12, Banten 6.
- **Total nilai buku ±Rp143,9 M**, sangat terkonsentrasi:
  - aset terbesar (tanah) ±15% dari total nilai
  - aset kedua (bangunan) ±8%
  - satu bidang tanah memegang ±76% dari total luas
  - _(nama, alamat, dan nilai per aset disamarkan, Fase 10)_
- **Pemanfaatan:** Produktif 123, Idle 13 (semuanya tanah, ±Rp42,4 M nilai idle ≈ 29% portofolio).
- **Nilai seragam:** Status Hak semuanya "Clean dan Clear", PIC semuanya "Asset Monitoring Department", Tgl monitoring terakhir semuanya 31-12-2026.
- **Kolom kosong:** Luas Bangunan dan Catatan kosong 100%. Alamat kosong di 4 baris.
- **Nama generik berulang:** "BANGUNAN KELAS 3" ×22, "KELAS 2" ×18, "KELAS 1" ×12. Ini unit di satu kompleks yang sama, jadi ID adalah satu-satunya pembeda.

### 2.4 Temuan kualitas data dan bug template

| # | Temuan | Dampak | Penanganan di app |
|---|---|---|---|
| D1 | 44 aset bernilai **Rp1**, 39 aset luas **1 m²** (placeholder) | Total/rata-rata bias, chart menyesatkan | Flag `is_placeholder`, dikecualikan dari agregat + catatan kaki "44 aset tanpa nilai" |
| D2 | 3 tanah **hak sudah berakhir** (11/09/2010, 26/02/2024, 24/09/2024) dan 1 hampir berakhir (10/09/2027), padahal berstatus "Clean dan Clear" | Kontradiksi legal, kandidat Critical | Alert "Hak kedaluwarsa / < 12 bln" + saran skor Legalitas ≥4 |
| D3 | Tgl Akhir Hak disimpan sebagai **teks** `dd/mm/yyyy` | Tidak bisa dihitung | Parser tanggal multi-format saat import |
| D4 | Tgl monitoring terakhir = **31-12-2026 (masa depan)** untuk semua aset | Jadwal jatuh tempo tidak valid | Validasi "tanggal tidak boleh di masa depan", jadi warning saat import |
| D5 | Status Pemanfaatan "**Produktif**" dan "**Idle**" **tidak ada** di daftar validasi Excel (yang ada: Digunakan sendiri, Disewakan/Kerja sama, Idle/Kosong, …) | Kategori tidak konsisten | Enum + tabel mapping alias (Idle → Idle/Kosong, Produktif → ?) **perlu keputusan** |
| D6 | Rubrik **Pemanfaatan skor 2 dan 3 teksnya identik** | Penilai tidak bisa membedakan | Minta revisi teks skor 3 ke pemilik proses |
| D7 | Penilaian Risiko kolom A = `='Master Aset'!A5` (link **posisi baris**, bukan ID) | Sort/insert di Master merusak relasi | Di DB: foreign key `asset_id` |
| D8 | Baris 141–204 di Penilaian berisi formula yang menghasilkan 0, sehingga **"Total aset dinilai" di Dashboard terhitung 200, bukan 136** | KPI Excel salah | Hitung dari data riil |
| D9 | Metode Medium beda teks antar sheet ("Remote triwulanan + site visit semesteran" vs "Remote + site visit semesteran") | Inkonsistensi | Satu sumber: `scoring_params` |
| D10 | Kapasitas template hanya 200 baris | Tidak scalable | Tidak ada batas di DB |

---

## 3. Arsitektur dan stack

Versi di bawah sudah dicek ke npm registry per 19 Nov 2026.

| Lapisan | Pilihan | Alasan |
|---|---|---|
| Framework | **Next.js 16** (App Router, RSC, Server Actions), React 19 | Native di Vercel, data fetching di server, bundle client kecil |
| UI | **Tailwind 4 + shadcn/ui** (dikustom penuh ke design token, bukan default) | Aksesibel (Radix), tidak terkunci ke look default |
| Chart | **Recharts 3** via shadcn chart + **SVG custom** untuk heatmap, stacked bar, dan progress | Ringan; heatmap custom lebih cepat dan aksesibel |
| Tabel | **TanStack Table** (pin v8, atau v9 setelah dicek API-nya) + virtualisasi `@tanstack/react-virtual` | Sort/filter/pagination server-side |
| Form | react-hook-form + **zod 4** (schema dipakai bersama client/server/import) | Satu definisi validasi |
| Data client | TanStack Query hanya untuk bagian interaktif (tabel, import). Halaman lain memakai RSC | Hindari double fetching |
| Excel | **SheetJS dari cdn.sheetjs.com** (bukan npm `xlsx@0.18.5` yang ber-CVE) | Parser terlengkap dan aman |
| DB/Auth | **Supabase** Postgres + Auth (Google only) + Storage (arsip file import) | Sesuai permintaan |
| Auth lib | `@supabase/ssr`, `proxy.ts` (pengganti `middleware.ts` di Next 16), `getClaims()` di server | Pola resmi terkini |
| Hosting | Vercel (Fluid Compute), region fungsi = region Supabase (Singapore `sin1` / `ap-southeast-1`) | Latensi DB minimal |
| Kualitas | TypeScript strict, ESLint, Vitest (logika skor + parser), Playwright (alur kritis), Supabase CLI migrations | Sustainable |

### 3.1 Prinsip performa

- **Agregasi di Postgres, bukan di browser.** Dashboard memanggil satu RPC `dashboard_summary(filters)` yang mengembalikan JSON siap pakai (coverage, distribusi, eksposur, matriks, wilayah, jadwal), jadi hanya satu round-trip.
- **Skor dihitung di DB** (function + view). TS mirror hanya untuk *preview live* di form, dan dijaga oleh test parity.
- **RSC + streaming** (`<Suspense>` per section) dengan skeleton yang sesuai layout final, sehingga tidak ada layout shift.
- **Cache:** `use cache` + `cacheTag('assets')`, lalu `revalidateTag` setelah mutasi atau import. Data dibaca bersama oleh semua user yang di-allow, jadi aman di-cache per tag. Ditambah RLS sebagai lapisan kedua.
- **Index:** `assessments(asset_id, assessed_at desc)`, `assets(region, type, utilization)`, partial index untuk aset aktif. View `v_asset_latest` memakai `DISTINCT ON`.
- **Import:** parsing dan validasi di **Web Worker** di browser (instan, tidak membebani function, tidak terkena limit body 1 MB Server Action). Server memvalidasi ulang dengan zod yang sama, lalu upsert batch dalam **1 transaksi RPC**. File asli diarsip ke Storage.
- **Bundle:** chart di-*lazy load* per section, font via `next/font` (self-hosted), ikon Lucide tree-shaken.
- **Target:** LCP < 1,5 s, INP < 200 ms, JS halaman dashboard < 150 KB gz.

### 3.2 Keamanan

- **Login hanya Google.** Email/password, magic link, phone, dan anonymous dinonaktifkan.
- **Allowlist 3 lapis:**
  1. Auth Hook **"Before User Created"** (Postgres function) menolak email di luar tabel `allowed_emails`. Akan dites dengan akun non-allowlist.
  2. **RLS** di semua tabel mensyaratkan `is_allowed()` (cek `auth.jwt()->>'email'` ke allowlist). Jadi user yang dicabut langsung kehilangan akses meski sesinya masih ada.
  3. `proxy.ts` me-redirect user tanpa sesi ke `/login`.
- **Role:** `admin` (kelola allowlist, parameter, hapus), `editor` (input/import), `viewer` (baca). Dicek di RLS dan di Server Action.
- **Key:** publishable key di client, secret key hanya server dan hanya untuk operasi admin. Tidak ada secret di `NEXT_PUBLIC_*`.
- **Audit trail:** trigger `audit_log` (siapa, kapan, before/after) di `assets`, `assessments`, dan `scoring_params`.
- **Upload:** hanya `.xlsx`, maks 5 MB, validasi MIME + magic bytes. Sel dibaca sebagai nilai (formula tidak dieksekusi). Teks disanitasi dari *CSV/formula injection* saat export (`=`, `+`, `-`, `@`).
- **Header keamanan:** CSP, HSTS, X-Frame-Options, Referrer-Policy di `next.config`.
- **Review:** sebelum go-live dijalankan skill `security-review` dan `supabase-postgres-best-practices`, plus Supabase Security Advisor.

---

## 4. Model data (Supabase)

```
allowed_emails   (email pk, role enum[admin,editor,viewer], added_by, created_at)
profiles         (id = auth.users.id, email, full_name, role)       ← sinkron via trigger
regions          (id, name)                                        ← DKI JAKARTA, JAWA BARAT, BANTEN …
assets           (id uuid, asset_code text unique ← "ID Aset" Excel, name, type enum[tanah,bangunan,gabungan],
                  region_id, address, land_area_m2, building_area_m2, book_value numeric(18,2),
                  legal_status, right_expiry_date date, utilization enum, pic_unit, notes,
                  last_monitored_at date, is_active, created_at, updated_at, updated_by)
                  + generated: value_is_placeholder, area_is_placeholder
scoring_params   (version int pk, weights jsonb, thresholds jsonb, intervals jsonb, methods jsonb,
                  effective_from, approved_by, is_active)
score_criteria   (indicator enum, score 1..5, description, params_version)
assessments      (id, asset_id fk, assessed_at date, params_version fk,
                  s_legal, s_control, s_physical, s_utilization, s_location, s_strategic  (1..5 | null),
                  critical_override bool, override_reason, findings, follow_up, follow_up_pic, target_date,
                  total_score numeric (dihitung fungsi DB), category enum GENERATED, is_complete GENERATED,
                  created_by, created_at)
monitoring_events(id, asset_id, monitored_at, method enum[site_visit,remote,desk_review], findings,
                  attachments[] → Storage, created_by)       ← mengisi last_monitored_at via trigger
import_batches   (id, file_path, uploaded_by, status, rows_total, rows_ok, rows_warn, rows_error, report jsonb)
audit_log        (id, table_name, row_id, action, before jsonb, after jsonb, actor, at)

VIEW v_asset_latest        → aset + penilaian terakhir + kategori + interval + due_date + schedule_status
VIEW v_data_quality_issues → D1, D2, D4 … per aset
RPC  dashboard_summary(filters jsonb) → JSON semua section
RPC  import_commit(batch_id, rows jsonb) → upsert transaksional
```

Keputusan penting:
- **Penilaian = riwayat (append-only).** Setiap penilaian ulang membuat baris baru, sehingga tren skor per aset dan per periode tersedia. Ini mendukung "input periodik".
- Skor disimpan bersama `params_version`, supaya kalibrasi bobot di masa depan tidak mengubah skor lama secara diam-diam. Tersedia tombol "hitung ulang dengan parameter baru" (admin).

---

## 5. Pemetaan Excel ↔ Web (import dan export)

| Excel | Kolom | → DB | Transformasi / validasi |
|---|---|---|---|
| Master Aset | ID Aset | `asset_code` | wajib, unik, string (angka dinormalisasi) → upsert key |
| | Nama, Alamat, PIC, Catatan | text | trim, collapse spasi |
| | Jenis | `type` | enum, case-insensitive |
| | Distrik/Daerah | `region_id` | lookup + alias (mis. "JABAR"→JAWA BARAT); jika tidak dikenal → error |
| | Luas Tanah/Bangunan | numeric | ≥0; nilai 1 → warning placeholder |
| | Nilai Buku | numeric | nilai 1 → warning placeholder |
| | Status Hak | text | bandingkan dengan Tgl Akhir Hak → warning kontradiksi |
| | Tgl Akhir Hak | date | parse serial Excel / `dd/mm/yyyy` / ISO |
| | Status Pemanfaatan | enum | tabel alias (D5) |
| | Tgl Monitoring Terakhir | date | masa depan → warning |
| Penilaian Risiko | ID Aset | `asset_id` | harus ada di Master (file atau DB) |
| | Tgl Penilaian | `assessed_at` | wajib jika ada skor |
| | 6 skor | `s_*` | integer 1–5 atau kosong (**kosong ≠ 1**) |
| | Override, Catatan, Tindak lanjut, PIC, Target | … | Override=YA wajib disertai catatan |
| | Kolom formula (B–D, L, N–Q) | — | **diabaikan**; dihitung ulang di DB |
| Jadwal, Dashboard, Kriteria, Parameter | — | — | tidak diimport (turunan/konfigurasi) |

**Alur import (3 langkah):**
1. **Unggah** file. Tersedia tombol "Unduh template" dari app, dengan format sama dengan Excel asli.
2. **Validasi & pratinjau:** per baris ditampilkan status ok/warning/error, diff "baru / berubah / sama" terhadap DB, dan filter error.
3. **Konfirmasi:** baris valid diimport, baris error dilewati, laporan error bisa diunduh, dan batch tercatat.

Import bersifat idempoten: upload file yang sama dua kali tidak menduplikasi data. Penilaian dianggap sama jika `(asset, tanggal)` sama.

**Export:** Excel dengan format template yang sama (round-trip), ditambah CSV untuk tabel yang terfilter.

---

## 6. UX dan desain

**Arah visual: "Buku Besar Risiko"**, terasa seperti register aset atau ledger audit, bukan template SaaS.
- Permukaan kertas hangat, teks tinta, garis hairline sebagai pemisah, bukan grid kartu di semua tempat.
- **Warna saturasi hanya untuk risiko.**
- Tidak ada gradien ungu, glassmorphism, ikon emoji, atau hero-metric kosong.
- Detail token akan dirumuskan di `DESIGN.md` saat fase build, dengan skill `impeccable`, `ui-ux-pro-max`, `dataviz`, dan `design-taste-frontend` sebagai gate anti-slop.

| Token | Usulan |
|---|---|
| Font | Fraunces (judul saja) · IBM Plex Sans (UI) · angka `tabular-nums` |
| Neutral light/dark | #FBFAF7 / #15181B surface · #1A1D21 / #ECE9E1 ink · rule #D9D4C7 / #2E343A |
| Critical | #9E1B1B / #FF6B6B + ikon belah ketupat |
| High | #D9591A / #FF9F4A + segitiga |
| Medium | #E0B100 / #F2D24B + lingkaran |
| Low | #1F7A8C / #52B8C8 + cincin |
| **Belum dinilai** | abu-abu **arsir** + garis putus + "?". Tidak pernah tampil seperti Low (sesuai catatan di Excel: "data belum lengkap tidak boleh dianggap berisiko rendah") |

Palet ini divalidasi colorblind-safe dan kontras AA dengan validator skill `dataviz`. Kategori **selalu** tampil dengan warna, bentuk, dan label.

### 6.1 Storytelling dashboard (atas → bawah, tiap section menjawab satu pertanyaan)

| # | Section | Pertanyaan | Visual |
|---|---|---|---|
| A | **Cakupan Penilaian** | "Seberapa bisa angka ini dipercaya?" | Progress bar bersegmen per kategori + kalimat "1 dari 136 aset sudah dinilai" |
| B | **Peringatan Data** | "Apa yang sudah jelas salah sekarang?" | Daftar bergaris: hak kedaluwarsa, placeholder nilai/luas, tgl masa depan, masing-masing dengan link ke daftar terfilter |
| C | **Sebaran Kategori** | "Di mana risikonya?" | Satu stacked bar horizontal 5 segmen dengan label langsung (bukan pie) |
| D | **Eksposur Nilai** | "Berapa nilai yang dipertaruhkan?" | Top-10 nilai buku dengan marker risiko. Saat coverage ≥30%, tersedia toggle scatter skor × nilai (log). Tersedia juga "Nilai per kategori" (Rp) |
| E | **Matriks Indikator** | "Kenapa berisiko?" | Heatmap aset × 6 indikator (bobot di header), angka di sel, sel kosong diarsir; plus rata-rata per indikator |
| F | **Wilayah & Jenis** | "Di mana dan apa?" | Tabel dengan mini stacked bar: wilayah × jenis × idle (Rp) |
| G | **Jadwal Monitoring** | "Apa yang harus dikerjakan minggu/bulan ini?" | Overdue di atas, lalu timeline per bulan, chip interval |
| H | **Tren** (saat riwayat ≥2 periode) | "Membaik atau memburuk?" | Line skor rata-rata dan jumlah Critical/High per bulan |

**Adaptif terhadap coverage:**
- Saat coverage < 20%, A dan B menjadi lead, C–E diberi label "sementara", dan ada CTA tunggal "Mulai penilaian — urut dari nilai buku tertinggi".
- Saat coverage tinggi, A menyusut menjadi bar tipis, C menjadi lead, dan G naik ke atas.

### 6.2 Halaman

1. **Dashboard** (di atas)
2. **Aset:** tabel dengan filter wilayah/jenis/kategori/pemanfaatan/status jadwal (persist di URL), pencarian, kolom bisa dipilih, export.
3. **Detail aset:** identitas, skor, profil 6 indikator (bar per indikator dengan rubrik), peringatan, riwayat penilaian (sparkline), riwayat monitoring, audit.
4. **Form penilaian:** tiap indikator berupa radio 1–5 **full-width dengan teks rubrik dari Kriteria Skor**, opsi "belum diketahui", preview skor dan kategori live, catatan wajib bila skor ≥4 atau ada override, simpan draf.
5. **Catat monitoring:** form cepat (tanggal, metode, temuan, foto ke Storage), mobile-first untuk site visit.
6. **Jadwal:** list + kalender bulan, filter PIC.
7. **Import / Export**
8. **Pengaturan** (admin): allowlist user dan role, parameter skor berversi, rubrik, alias mapping.
9. **Panduan:** isi sheet Petunjuk.

### 6.3 Aturan UX

- **Responsif:**
  - Desktop memakai sidebar.
  - Mobile memakai bottom nav (Dashboard / Aset / Jadwal / Input). Filter tampil di bottom sheet. Tabel berubah menjadi list kartu ringkas. Heatmap berubah menjadi 6 sel mini per baris.
  - Touch target 44 px.
- **Format angka:** `id-ID`, dengan `Rp22,0 M`, `Rp850 jt`, dan nilai eksak di tooltip. Tanggal ditulis `12 Mei 2027`. Placeholder ditampilkan "—" dengan ikon peringatan.
- **State:** setiap section punya state empty (dengan langkah berikutnya), skeleton, dan error inline dengan tombol coba lagi.
- **Optimistic update** pada CRUD, plus toast dengan tombol Urungkan untuk hapus (soft delete).
- **Aksesibilitas WCAG 2.2 AA:** keyboard penuh, tiap chart punya toggle "Tampilkan tabel", `aria-label` di sel heatmap, `prefers-reduced-motion`.
- **Bahasa:** Indonesia (`lang="id"`). Mode **terang/gelap** mengikuti sistem dan bisa diubah manual.

---

## 7. Struktur proyek

```
app/
  (auth)/login/            → tombol "Masuk dengan Google"
  auth/callback/route.ts   → exchange code
  (app)/layout.tsx         → shell (sidebar/bottom-nav), guard sesi
  (app)/dashboard/  aset/[id]/  aset/[id]/nilai/  jadwal/  import/  pengaturan/  panduan/
lib/
  supabase/{server,client,proxy}.ts
  scoring/ (mirror TS + test parity)   excel/ (worker parse, mapping, export)
  validation/ (zod schemas bersama)    format/ (Rp, tanggal id-ID)
components/ ui/ (shadcn kustom)  charts/  risk/ (RiskBadge, ScoreBar, Heatmap)
supabase/
  migrations/  seed.sql (parameter, kriteria, region, data dari Excel)  config.toml
proxy.ts   next.config.ts   DESIGN.md   docs/PLAN.md
```

---

## 8. Rencana eksekusi (sub-agent, model dinamis)

| Fase | Isi | Model | Gate selesai |
|---|---|---|---|
| 0 | Keputusan terbuka (§9) dijawab, `DESIGN.md` dan token final | Opus (keputusan), Sonnet (DESIGN.md) | Disetujui user |
| 1 | Scaffold Next 16 + Tailwind 4 + shadcn, lint/test tooling, struktur folder | **Haiku** | `pnpm build` hijau |
| 2 | Skema DB, RLS, auth hook allowlist, fungsi skor, view, RPC, migrations, seed dari Excel | **Opus** (skema, RLS, keamanan), **Sonnet** (seed script) | Test SQL: skor 47 = Medium, RLS menolak user non-allowlist |
| 3 | Auth Google + proxy + guard role | **Sonnet** | Login OK, akun non-allowlist ditolak |
| 4 | Design system: token, komponen risk, chart primitives | **Sonnet** + skill impeccable/dataviz | Review visual, light/dark |
| 5 | Dashboard + RPC summary (storytelling §6.1) | **Opus** (RPC + layout), **Sonnet** (chart) | Angka cocok dengan Excel (D8 diperbaiki) |
| 6 | Aset (tabel, detail), form penilaian, catat monitoring, jadwal | **Sonnet** | CRUD + optimistic + test |
| 7 | Import/export Excel (worker, validasi, preview, commit transaksional) | **Opus** (validasi + transaksi), **Sonnet** (UI) | File asli terimport: 136 aset, warning D1–D5 muncul |
| 8 | Pengaturan (allowlist, parameter berversi, alias) | **Sonnet** | Hanya admin yang bisa akses |
| 9 | Hardening: security review, a11y audit, Lighthouse, Playwright e2e | **Opus** (security), **Sonnet** (a11y/perf), **Haiku** (lint/fix mekanis) | Tidak ada temuan high, target §3.1 tercapai |
| 10 | Deploy: Vercel + integrasi Supabase, env, domain, README runbook | **Haiku** + checklist | Production live |

Setiap fase berakhir dengan verifikasi oleh agent terpisah. Untuk fase berisiko (2, 7, 9) verifikasi memakai Opus.

---

## 9. Keputusan

### Sudah diputuskan (19 Nov 2026)
1. **Role:** saat ini semua user setara (1 pengelola). Struktur tetap siap RBAC: kolom `role` di `allowed_emails` dengan default `admin`, helper `has_role()` di RLS, dan guard `requireRole()` di Server Action. Dengan begitu admin/editor/viewer cukup diaktifkan nanti tanpa migrasi besar.
2. **Periodisasi:** penilaian disimpan sebagai **riwayat per periode** (append-only). Tren dan audit tersedia.
3. **Status Pemanfaatan:** memakai **daftar validasi Excel** (Digunakan sendiri, Disewakan/Kerja sama, Idle/Kosong, Digunakan pihak lain, Lainnya). Alias import: Idle → Idle/Kosong. "Produktif" ditandai *perlu review* dengan default sementara "Digunakan sendiri", lalu bisa dikoreksi massal.
4. **Placeholder:** data asli akan menyusul. Rp1, 1 m², dan tanggal di masa depan ditandai dan dikecualikan dari agregat. Disediakan alur **update massal via import** (upsert berdasarkan ID Aset, hanya kolom yang terisi yang diperbarui) serta daftar "Data perlu dilengkapi".

5. **Parameter:** bobot, ambang kategori, interval, metode, dan rubrik **bisa diubah di app dan berversi** (`scoring_params` + `score_criteria` per versi). Setiap perubahan membuat versi baru. Skor lama tetap memakai versi saat dinilai. Admin bisa memicu "hitung ulang dengan versi aktif" secara eksplisit, dengan preview dampak (berapa aset pindah kategori) sebelum diterapkan.
6. **Infrastruktur:** repo GitHub dan project Supabase **belum ada**. Rencana memakai Supabase **Free**, region **Singapore (ap-southeast-1)**, dan Vercel **Hobby**, region fungsi `sin1`. Konsekuensinya:
   - Project Supabase Free di-*pause* setelah ±7 hari tidak aktif. Mitigasinya: cron Vercel harian (ping ringan) atau upgrade ke Pro.
   - Free tidak punya backup otomatis harian yang bisa di-restore (PITR). Mitigasinya: tombol export Excel penuh dan `pg_dump` terjadwal via GitHub Actions ke artifact privat.
   - Vercel Hobby ditujukan untuk penggunaan non-komersial. Untuk penggunaan resmi perusahaan sebaiknya Pro.
7. **Foto/dokumen bukti:** **ditunda**. Skema disiapkan agar mudah ditambah (tabel `attachments` polimorfik + bucket Storage privat di fase lanjutan), tapi tidak dibangun sekarang. Prioritasnya adalah data lengkap sesuai seed Excel.
8. **Rubrik Pemanfaatan skor 3:** memakai rekomendasi di bawah, disimpan sebagai `score_criteria` **versi 1**, ditandai "direvisi dari Excel".

### Rubrik Pemanfaatan — revisi skor 3

Masalahnya, teks skor 3 identik dengan skor 2, padahal skor 4 sudah membahas "idle tanpa pengamanan dan rencana". Skor 3 perlu menjadi jembatan: **ada masalah nyata, tapi masih terkendali dan sedang ditangani**.

| Skor | Teks |
|---|---|
| 2 (tetap) | Aset dimanfaatkan sesuai peruntukan, tetapi terdapat kekurangan minor dalam administrasi atau optimalisasi penggunaan. |
| **3 (baru)** | Aset belum dimanfaatkan secara optimal atau idle sebagian/seluruhnya, namun masih dalam pengamanan perusahaan dan memiliki rencana pemanfaatan; atau terdapat kewajiban mitra/perjanjian yang belum terpenuhi sebagian (mis. tunggakan, izin/administrasi kedaluwarsa) yang sedang dalam proses penyelesaian. |
| 4 (tetap) | Aset tidak dimanfaatkan sesuai peruntukan, terdapat pelanggaran kewajiban mitra, perjanjian bermasalah, atau aset idle tanpa pengamanan dan rencana pemanfaatan yang jelas. |

Pembeda kunci antar skor:
- **Skor 2:** kekurangan minor.
- **Skor 3:** idle atau masalah mitra, tetapi **terkendali dan ada rencana**.
- **Skor 4:** **tanpa** pengamanan/rencana, atau ada pelanggaran.

Dampaknya langsung terasa: 13 tanah idle saat ini akan tepat dinilai 3 atau 4, tergantung ada tidaknya rencana pemanfaatan. Teks ini tetap bisa diubah di app (versi 2) setelah dikonfirmasi pemilik proses.

---

## 10. Status fase

| Fase | Status |
|---|---|
| Analisa & plan | ✅ selesai (19 Nov 2026) |
| 0 — Design system & DESIGN.md | ✅ selesai & disetujui user (19 Nov 2026): palet (High terang = terakota `#C26159`), alur dashboard sadar-cakupan, penggantian primitif UI prototipe dengan shadcn di Fase 1 |
| 1 — Scaffold | ✅ selesai (19 Nov 2026): verifikasi opus "lolos bersyarat", temuan minor sudah diperbaiki |
| 2 — Skema DB, RLS, allowlist, seed | ✅ selesai (19 Nov 2026): verifikasi opus "lolos bersyarat", 2 temuan P2 sudah ditutup |
| 3 — Auth Google + proxy + guard role | ✅ selesai: login Google disimulasikan (kredensial belum ada), verifikasi opus, 1 temuan LOW sudah diperbaiki |
| 4 — Design system: token, komponen risk, chart primitives | ✅ selesai (23 Nov 2026): review visual opus "lolos bersyarat", semua P0/P1 diperbaiki |
| 5 — Dashboard + RPC summary | ✅ selesai (23 Nov 2026): review visual opus tanpa P0, semua P1 diperbaiki |
| 6 — Aset, penilaian, monitoring, jadwal | ✅ selesai (23 Nov 2026): review keamanan & visual opus tanpa P0, semua P1 diperbaiki |
| 7 — Import/export Excel | ✅ selesai (23 Nov 2026): review keamanan & visual opus tanpa P0, 4 P1 + 10 P2 diperbaiki |
| 8 — Pengaturan | ✅ selesai (23 Nov 2026): allowlist & peran, parameter berversi (draf → pratinjau dampak → aktivasi, hitung ulang terpisah), rubrik, alias, koreksi massal "perlu review"; review keamanan & visual opus tanpa P0/P1 terbuka |
| 9 — Hardening: security review, a11y audit, Lighthouse, Playwright e2e | ✅ selesai (24 Nov 2026): review keamanan opus 0 P0, 1 P1 (ganti email → ambil alih allowlist) ditutup; axe 0 pelanggaran di semua halaman; JS dashboard 218 KB gz (target 150, selisih tercatat) |
| 10 — Deploy | ✅ selesai (24 Nov 2026): Vercel `sin1` + Supabase Free Singapore. Catatan 8 Des 2026: Supabase ter-pause karena YAML keep-alive tidak valid (`: ` di `run` tanpa kutip) sehingga tidak pernah jalan; diperbaiki + ganti ke query PostgREST |

### Hasil Fase 0
- `DESIGN.md` final: token light/dark lolos validator palet `dataviz` (exit 0 kedua mode) dan 116/116 pasangan kontras AA; §12 berisi keputusan dari kritik prototipe.
- Data: `design/data/assets.json` (136 aset, parameter, rubrik 6×5 dengan revisi Pemanfaatan skor 3, 1 penilaian). Angka terverifikasi: Rp143,9 M, 13 idle (Rp42,4 M), 3 hak lewat + 1 < 12 bln, skor 251116 = 47,0 Medium.
- Prototipe: `design/prototype/` (Vite + React 19 + TS + Tailwind 4 + Recharts, bun; `bun run dev`, `bun run build` → satu file `dist/index.html`). Komponen `components/risk/*`, `components/charts/*`, `lib/format.ts`, `lib/scoring.ts` dirancang untuk dipindah ke Next.js.
- Kritik independen opus: "lolos bersyarat" → 4 P0 + 9 P1 + 4 P2 diperbaiki (P1 #12 parsial: bar Recharts belum fokus keyboard, ada alternatif daftar link).
- Verifikasi Playwright: 9 rute × 1440/375 × terang/gelap tanpa horizontal scroll & tanpa error konsol. Screenshot di `design/screenshots/`.
- Penyimpangan prototipe: komponen UI ditulis tangan (belum shadcn/Radix) — di Fase 1/4 diganti shadcn yang dikustom ke token.
- Rekomendasi stack tidak berubah: Next.js 16 + bun sebagai package manager/runtime dev.

### Hasil Fase 1
- **Versi (pin persis, ≤ 5 Nov 2026):** Next.js 16.4.5, React 19.3.0, Tailwind 4.3.4, TypeScript 5.9.3, @supabase/ssr 0.12.7, supabase-js 2.119.0, Supabase CLI 3.0.0, Recharts 3.10.1, TanStack Table 8.21.3, zod 4.6.7, Vitest 5.1.0, Playwright 1.65.0, radix-ui 1.8.1, next-themes 0.4.6, SheetJS 0.20.3 (tarball cdn.sheetjs.com). `bun audit` bersih.
- **Design system:** `app/globals.css` = DESIGN.md §10 tanpa perubahan hex. Penyimpangan yang terdokumentasi:
  - variabel font berganti nama menjadi `--ff-*`;
  - `--accent` shadcn → `--accent-hover` (surface-sunken), aksen merek tersedia sebagai `bg-primary`/`bg-brand`;
  - tambahan `--heat-fg-*`.
- **shadcn:** 16 komponen dikustom ke token (radius ≤ 4px, bayangan hanya untuk overlay, target sentuh 44px).
- **Komponen & lib:** `lib/format`, `lib/scoring` (mirror TS + `DEFAULT_PARAMS` v1), `components/risk`, `components/charts` (berbasis props), `components/ledger`.
- **Shell:** sidebar ≥1024px ↔ bottom-nav, skip link, tema terang/gelap/sistem. Ada 8 rute placeholder dengan empty state jujur, plus login dan `auth/callback` (sudah aman dari open redirect).
- **Proxy & header:** `proxy.ts` memakai pola `@supabase/ssr` (getClaims + header no-cache). Redirect dan allowlist baru ditegakkan di Fase 3. Header keamanan sudah aktif: CSP, HSTS, XFO DENY, nosniff, Referrer-Policy, Permissions-Policy, COOP.
- **Kualitas:** lint, typecheck (`next typegen && tsc`), Vitest 16 test (parity 47,0 Medium), build, dan Playwright smoke 8 test (1440 + 375) semuanya hijau. Screenshot ada di `docs/screenshots/fase-1/`.
- **Catatan lanjutan:**
  - CSP masih `'unsafe-inline'` untuk script (dievaluasi ke nonce di Fase 9).
  - `NEXT_PUBLIC_SUPABASE_URL` wajib di-set saat build/start agar masuk CSP.
  - Port 3000 di mesin dev dipakai app lain, sehingga e2e memakai 3100. `site_url` Supabase lokal perlu disesuaikan di Fase 2/3.

### Hasil Fase 2
- **Migrasi** (`supabase/migrations/20261119000100…0600`): enum, 12 tabel, fungsi skor, keamanan (helper, RLS, hook, audit, sinkron profil), view dan RPC, serta penjaga kolom aktor.
  - Enum `utilization_status` memakai snake_case (`digunakan_sendiri`, `disewakan_kerja_sama`, `idle_kosong`, `digunakan_pihak_lain`, `lainnya`). Label Indonesia diambil dari `utilization_label()`.
- **Skor (satu sumber kebenaran):** `compute_score(smallint[6], version)`, `category_for(score, override, version)` (null = belum dinilai), `interval_months`, `active_params_version()`.
  - Trigger `assessments_compute` mengisi `total_score`, `category`, dan `is_complete`. Bila `params_version` kosong, trigger memakai versi aktif.
  - Paritas DB ↔ TS identik untuk 15.625 kombinasi. Pembulatan TS diperbaiki dengan `toPrecision(12)` agar sama dengan `round()` numeric.
- **Recalc:** `recalculate_with_active_params(dry_run)` (admin) hanya memperbarui penilaian *terakhir* tiap aset yang versinya berbeda. Riwayat lama tetap pada versinya, dan nilai lama tersimpan di `audit_log`.
- **Keamanan:**
  - `is_allowed()`, `has_role()`, dan `current_app_role()` bersifat `security definer` dengan `search_path=''`. Role hanya disimpan di `allowed_emails` (`profiles` tidak punya kolom role).
  - RLS aktif di 12/12 tabel dengan policy per perintah `to authenticated` dan pembungkus `(select …)`.
  - Anon tidak punya privilege apa pun. EXECUTE default dicabut dari PUBLIC.
  - Hook `hook_before_user_created` terdaftar di `config.toml` dan menolak email non-allowlist dengan 403.
  - Kolom aktor (`created_by`, `uploaded_by`, `added_by`) dipaksa dari `auth.uid()` lewat trigger `stamp_actor`. Bobot tidak boleh negatif.
- **View/RPC:**
  - `v_asset_latest` memakai LATERAL + LIMIT 1, dengan `days_until_due`. Status "segera" (≤30 hari) dihitung di `dashboard_summary`.
  - `v_data_quality_issues` menghasilkan kode yang sama dengan `WarnKey`.
  - `dashboard_summary(filters)` mengecualikan placeholder dari agregat nilai.
  - `import_commit` baru berupa kerangka (Fase 7).
- **Seed:**
  - `scripts/gen-seed.ts` (`bun run db:seed-gen`, env `SEED_ADMIN_EMAIL`, default `admin@example.com`) menghasilkan `supabase/seed.sql` yang idempoten.
  - Angka cocok dengan §2.3: 136 aset, Rp143,86 M non-placeholder, 44/39 placeholder, 13 idle (Rp42,4 M), 3 hak lewat + 1 < 12 bulan, 123 aset `needs_review`.
- **Test:**
  - pgTAP 93 test di 7 file (`supabase/tests/`: scoring, parity hasil generate, rls, hook, seed, audit, actor).
  - Vitest 46 test. Parity memakai `lib/scoring/fixtures.json` dan `scripts/gen-parity-sql.ts`.
- **Gate:** `db reset`, `test db`, `db lint`, dan `db advisors` (0 temuan) bersih; `typecheck`, `lint`, `test`, dan `build` hijau. `lib/supabase/database.types.ts` di-generate dan generic `Database` sudah tersambung.
- **Catatan lanjutan:**
  - Email admin asli belum ditentukan; isi lewat `SEED_ADMIN_EMAIL` sebelum seed di production.
  - Penilaian seed bertanggal 2026-11-18.
  - Docker memakai Colima. Bila `docker pull` macet, jalankan `colima restart`.

### Hasil Fase 3
- **OAuth lokal:** kredensial Google belum ada, jadi login disimulasikan. Provider Google enabled membaca env `SUPABASE_AUTH_EXTERNAL_GOOGLE_*`, dan `supabase start` tetap jalan saat env kosong. Email, phone, dan anonymous mati; signup email ditolak. Admin seed tetap `admin@example.com` (placeholder, diganti saat deploy).
- **Proxy (`lib/supabase/proxy.ts`):** tanpa sesi → `/login?next=`; bersesi di `/login` → `/dashboard`. Rute publik: `/login`, `/auth/callback`, `/auth/keluar`, `/akses-ditolak`. Redirect membawa cookie + header no-cache.
- **Keputusan allowlist:** dicek di layout server (`lib/auth/allowlist.ts`, `AllowlistGate` di `app/(app)/layout.tsx`), bukan di proxy, untuk menghindari RPC per request/prefetch.
  - Jika dicabut → `/auth/keluar?alasan=dicabut` (GET signOut hanya bila `is_allowed()` = false) → `/akses-ditolak`. Keluar biasa lewat POST.
  - Batas: soft navigation tidak dicek ulang; RLS tetap melindungi data.
- **Guard role:** `lib/auth/require-role.ts` berisi `requireUser`/`requireRole` dengan hirarki admin ⊇ editor ⊇ viewer. `AuthError` memakai code `UNAUTHENTICATED`/`FORBIDDEN`. Gagal tertutup: error RPC atau role tak dikenal → `FORBIDDEN`. Unit test dengan mock.
- **Halaman:** `/login` (galat auth/ditolak/dicabut), `/akses-ditolak`, `UserMenu` (nama, email, role, Keluar) dibungkus Suspense (cacheComponents). Callback memetakan error hook 403 → `/login?galat=ditolak` lewat regex longgar (ponytail).
- **e2e:** `e2e/session.ts` `loginAs` (admin `generateLink` magiclink → `verifyOtp` type email); `signInWithPassword` mati. Playwright memuat `.env.local` (dari `supabase status -o env`, gitignored), workers 1 karena satu token magiclink per user. `e2e/auth.spec.ts` mencakup 5 skenario.
- **Temuan:** `auth.admin.createUser` MELEWATI hook `before_user_created`, sedangkan `generateLink` tidak (403). Kode server yang membuat user wajib cek allowlist sendiri.
- **Gate:** `db reset`, test db 93, typecheck, lint, test 61, build, e2e 18/18 desktop+mobile hijau. Review keamanan oleh opus: satu temuan LOW diperbaiki (role tak dikenal lolos guard).
- **Risiko residual:**
  - Matcher mengecualikan path berakhiran ekstensi gambar sehingga proxy terlewati, tetapi gagal tertutup lewat `AllowlistGate` + RLS. Opsi: kecualikan hanya `_next/static` dan `_next/image`.
  - Cookie sesi tidak eksplisit `Secure`; pertimbangkan `cookieOptions.secure` di prod.
  - Warning Next "blocking-prerender-current-time" dari `_loadSession` Supabase saat build/e2e, tidak fatal.
- **Menunggu keputusan user:** kredensial Google OAuth (Client ID/secret; redirect URI `http://127.0.0.1:54321/auth/v1/callback` untuk lokal) dan email admin pertama untuk produksi.

### Hasil Fase 4
- **Token:** `app/globals.css` cocok dengan DESIGN.md §10 di mode terang dan gelap (hex tidak berubah). Yang ditambahkan:
  - `--color-heat-fg-1..5` (utilitas `text-heat-fg-n`), sekarang juga tercatat di DESIGN.md §10;
  - ring fokus 2px di `tabs` dan wadah tabel yang bisa di-scroll.
- **Validasi warna:**
  - Validator palet `dataviz` exit 0 di kedua mode (ΔE CVD terburuk 8,3 terang / 10,0 gelap, sah karena selalu disertai penanda bentuk dan label).
  - `bun scripts/check-contrast.ts`: 104/104 pasangan AA lolos.
- **Komponen risk** (`components/risk/index.ts`): `ScoreValue`, `IndicatorMeter` (6 indikator, bobot, rubrik lewat prop `rubric`), `ScheduleStatus` (fungsi murni `scheduleView`), dan `DataWarning` (inline/list). Status selalu ditampilkan dengan ikon + teks.
- **Chart primitives** (`components/charts/index.ts`):
  - `ChartTooltip`/`ChartTooltipCard`, `ChartLegend` (penanda bentuk), `SimpleBar` (`accessibilityLayer`), `StackedBar`, `Sparkline`, `ChartSkeleton`, `ChartEmpty`, `useReducedMotion`, dan logika murni di `chart-logic.ts`.
  - Tanpa donut, sesuai DESIGN §0/§11.
- **Galeri:** `/design` (`app/(app)/design/`).
  - Keputusan: tetap di bawah `AllowlistGate`, di luar navigasi, `robots: noindex`, dan **ikut build produksi**. Halaman ini tidak memuat data sensitif selain seed.
  - Fungsi format tidak bisa dikirim dari server ke chart client, jadi pembungkusnya ada di `Bars.tsx`.
- **Test:** Vitest 75 (7 file). e2e 22: `e2e/design.spec.ts` mengecek 1440/375 × terang/gelap (tanpa horizontal scroll, tanpa error konsol) dan menyimpan screenshot di `docs/screenshots/fase-4/` (review per section di `review/`).
- **Review visual (opus):** 1 P0 diperbaiki (tabel contoh terpotong di 375px → list mobile). 6 P1 diperbaiki: baris duplikat, sumbu "—" di titik nol, contoh "Segera" yang salah, target sentuh `ChartEmpty`, ring fokus wadah tabel, dan tooltip fiktif.
- **Gate:** `db reset`, test db 93, typecheck, lint, test 75, contrast 104/104, build, dan e2e 22 hijau. Kontrak Fase 3 (`requireRole`, `AllowlistGate`, `loginAs`) tidak berubah.
- **P2 terbuka / lanjutan:**
  - Bar Recharts bisa difokus sebagai satu svg, tanpa roving per bar (jalur tabel tersedia).
  - `StackedBar` dan `Sparkline` tidak interaktif.
  - Helper `AssetRow` masih dibangun di galeri; pindahkan ke `lib` saat Fase 5 memakai data DB.
  - Warning prerender `Date.now()` dari sesi Supabase masih ada.
- **Menunggu keputusan user:**
  1. Hue High di mode gelap (oranye tua `#B15604`) berbeda dari High terang (terakota `#C26159`).
  2. Teks rubrik: diteruskan sebagai prop `rubric` dari halaman, atau masuk ke `ScoringParams`.
  3. `IndicatorMeter` memakai bar penuh netral, bukan kotak 12px seperti DESIGN §6.3.
  4. Skor disembunyikan di list mobile bila aset belum dinilai, agar "Belum dinilai" tidak tampil dua kali.

### Hasil Fase 5
- **Keputusan Fase 4 (disetujui user 23 Nov 2026):** High gelap `#B15604` diterima; rubrik tetap lewat prop `rubric`; `IndicatorMeter` tetap memakai bar penuh (DESIGN §6.3 perlu diselaraskan); skor disembunyikan di list mobile bila aset belum dinilai.
- **RPC:** migrasi `20261123000100_dashboard_summary_v2.sql` (`create or replace`, hanya menambah key; tetap `stable`/`security invoker`/`search_path=''`, execute hanya untuk authenticated). Key baru:
  - `periods`, `trend[]` (per bulan; memakai penilaian terakhir tiap aset sampai akhir bulan);
  - `active_weights`, `by_type[].idle_count/idle_value`, `by_region[].{tanah,bangunan,gabungan}_value`, `matrix.rows[].value`.
- **pgTAP:** 113 test (+20 di `dashboard_summary.test.sql`): 136 aset (D8 diperbaiki), Rp143,86 M, placeholder 44/39, idle 13 / Rp42,4 M, hak 3 lewat + 1 < 12 bln, 251116 = 47,0 Medium, periods 1, filter wilayah, anon ditolak.
- **Loader:** `lib/asset-row.ts` (builder `AssetRow` dipindah dari galeri; `fromLatestView`), `lib/dashboard/{filters,derive,load}.ts`. `load.ts` server-only dengan 3 query paralel. Filter URL: `wilayah`, `jenis`, `kategori`, `pemanfaatan`. `Asset.type` sekarang mencakup `Gabungan`.
- **Halaman `/dashboard`:**
  - Section A–G dengan data DB. KPI diambil dari ringkasan RPC.
  - Coverage < 20%: A dan B jadi lead, ada satu CTA, C/D diganti satu baris status (DESIGN §12.1), dan E berupa heatmap aset yang sudah dinilai dengan tag "Sementara".
  - Coverage tinggi: A jadi bar tipis, C jadi lead, G naik ke atas.
  - H hanya tampil bila `periods ≥ 2`.
  - Skeleton lewat Suspense; error inline memakai `catchError` + "Coba lagi"; ada empty state untuk filter kosong; toggle tabel memakai `ChartFrame`.
- **Test:** Vitest 85, e2e 26 (`e2e/dashboard.spec.ts`: angka kunci, filter Jawa Barat = 12 aset, H tidak tampil, tanpa scroll horizontal dan tanpa galat konsol, 1440/375 × terang/gelap). Screenshot di `docs/screenshots/fase-5/` (+ `review/`).
- **Review visual (opus):** tidak ada P0. P1 yang diperbaiki: judul aneh saat hasil nol/placeholder, kurung kosong di `RightTimeline`, target sentuh < 44px di `TopValue`/`RegionTable`. axe tanpa pelanggaran, kontras 104/104.
- **Gate:** `db reset`, test db 113, typecheck, lint, test 85, contrast 104/104, build, e2e 26/26 hijau.
- **Disetujui user (23 Nov 2026):** C/D diganti baris status saat coverage < 20% (DESIGN §12.1), dua ponytail di bawah, dan link KPI/CTA menunggu Fase 6.
- **Ponytail:** satu loader per request (`React.cache`), jadi galat query menampilkan satu blok "Coba lagi" untuk seluruh body. Filter mobile ditumpuk, tanpa bottom sheet.
- **P2 terbuka:**
  - Saat galat, header dan body masing-masing punya "Coba lagi" dan tidak ada h1.
  - Wilayah tak dikenal di URL membuat select kosong.
  - Wadah scroll `RightTimeline` di mobile belum punya `role=region`/`tabindex`.
  - `TopValue` punya dua link per baris.
  - Catatan KPI bisa berbunyi "Ditambah 0 …".
  - Bar "Menuju 28 aset" memakai basis 136.
  - Warning prerender `Date.now()` (sesi Supabase / UserMenu) masih muncul.
- **Lanjutan Fase 6:** link KPI (`warn=`, `pemanfaatan=`, `dinilai=`) dan CTA `/aset/[code]/nilai` menunggu halaman Aset dan form penilaian.

### Hasil Fase 6
- **Keputusan user (23 Nov 2026):** foto monitoring tetap **ditunda** (§9.7); draf penilaian di tabel `assessment_drafts` (bukan localStorage); kode aset tak dikenal = **soft 404** (UI "tidak ditemukan", status 200) — tanpa query DB di proxy (layout `(app)` men-stream lewat Suspense sehingga `notFound()` terlambat untuk status).
- **Migrasi baru (hanya menambah):**
  - `20261123000200_assessment_drafts.sql`: satu draf per (aset, user), `user_id` dipaksa `stamp_actor`, data jsonb objek ≤ 64 KB, RLS pemilik + `has_role('editor')`.
  - `20261123000300_today_wib.sql`: `today_wib()`; monitoring & penilaian masa depan (WIB) ditolak DB.
  - `20261123000400_write_guards.sql`: non-admin dipaksa `params_version` aktif saat insert penilaian; penilaian/monitoring aset nonaktif ditolak; batas panjang teks = batas zod (`not valid`).
- **Server Actions** (`lib/actions/`, `lib/schemas/`): `createAsset`/`updateAsset`/`softDeleteAsset`/`restoreAsset`, `saveAssessment`/`saveAssessmentDraft`/`discardAssessmentDraft`, `recordMonitoring`. Semua `requireRole("editor")` → zod → `ActionResult` dengan pesan Indonesia (`toActionError`, error mentah hanya ke log server). `revalidatePath` (belum ada `use cache`; pindah ke `updateTag` bila nanti memakai tag).
- **Halaman:**
  - `/aset`: TanStack + filter URL (kunci dashboard + `warn`, `dinilai`, `jadwal`, `q`, `kolom`, `urut`; `lib/aset/filters.ts`), list mobile + bottom sheet, hapus optimistic (`useOptimistic`) + toast "Urungkan" (editor/admin). Filter **pilih-satu** agar link dashboard tetap valid.
  - `/aset/[code]` (folder `[id]` → `[code]`): identitas, skor + `IndicatorMeter`(rubric), peringatan, riwayat penilaian (sparkline), monitoring, audit (admin), tombol hapus.
  - `/aset/[code]/nilai`: form rubrik §6.8, prefill draf → skor terakhir (3.3.7), preview live, simpan draf/buang draf.
  - `/aset/[code]/monitoring`: form cepat mobile-first (tanpa foto).
  - `/jadwal`: daftar per status + kalender bulan (list per tanggal di mobile), filter PIC.
- **P2 Fase 5 tertutup:** link idle `RegionTable` → `pemanfaatan=idle_kosong`; wilayah tak dikenal di URL tidak lagi mengosongkan select.
- **Review keamanan (opus):** 0 P0/P1. P2 diperbaiki: aset nonaktif bisa dinilai/dimonitor, `params_version` pilihan editor, teks tanpa batas di DB, `decodeURIComponent` melempar pada URL rusak (`safeDecode`).
- **Review visual (opus):** 0 P0. P1 diperbaiki: `cn()` membuang token `text-label/title/…` (tailwind-merge diperluas — berdampak ke h1 mobile, RiskBadge, ScheduleStatus di seluruh app), kolom audit `updated_by`, screenshot diambil sebelum skenario tulis. P2 diperbaiki: badge jadwal mobile melebar, "Filter (0)" → "Filter", kalimat ganda kalender kosong, input form nilai 16px di mobile.
- **Test:** pgTAP 142 (11 file), Vitest 125, e2e 62 lolos + 4 skip (skenario tulis hanya desktop) — `e2e/aset.spec.ts`: link dashboard, filter URL, viewer hanya-lihat, editor menilai → dashboard +1, draf, monitoring, hapus+Urungkan, 6 halaman × 1440/375 × terang/gelap. Screenshot `docs/screenshots/fase-6/`.
- **Gate:** `db reset`, test db 142, db lint, typecheck, lint, test 125, contrast 104/104, build, e2e 62/62 hijau.
- **Disetujui user (23 Nov 2026):** filter `/aset` pilih-satu (kunci URL dashboard), view/RPC tetap `current_date` (UTC) untuk sementara, UI buat/ubah aset menunggu (aset baru lewat import Fase 7).
- **P2 terbuka / lanjutan:**
  - UI buat/ubah aset belum ada (action siap); aset baru masuk lewat import Fase 7.
  - Jadwal "Tak terjadwal" menampilkan ±134 baris identik (lipat / batasi); kalender mobile: navigasi bulan terbungkus 3 kolom.
  - Opsi "Belum diketahui": arsir melintasi teks; halaman monitoring: breadcrumb & urutan tombol belum seragam dengan form nilai.
  - Tabel `/aset` memakai RiskBadge `md` (§6.1 minta `sm`) dan scroller `max-h-[70vh]` bersarang.
  - View/`dashboard_summary` masih `current_date` (UTC) — status jadwal bisa meleset 1 hari 00:00–07:00 WIB.
  - Sonner: tanpa `role="status"` dan timer tidak jeda saat fokus keyboard (§6.10).
  - `SectionBoundary` diimpor dari `dashboard/client` oleh `/aset` & `/jadwal` → pindah ke `components/ledger`.
  - Warning prerender `Date.now()` (auth-js `_loadSession`) dan P2 Fase 5 lain (galat ganda tanpa h1, `RightTimeline` region, `TopValue` dua link, "Ditambah 0", basis 136) masih terbuka.

### Hasil Fase 7
- **Keputusan user (23 Nov 2026):**
  - Penilaian dengan (aset, tanggal) sama tetapi isi berbeda **diperbarui** (bukan dilewati).
  - File unggahan **tidak disimpan**: parsing di browser, `import_batches` hanya menyimpan nama file + laporan.
  - Batas file **5 MB** (dan 5.000 baris per sheet).
  - Export format template = **Master Aset + penilaian terakhir** per aset.
- **Migrasi baru (hanya menambah):** `20261123000500_import_commit.sql` + `20261123000600_import_fixes.sql`. `import_commit(batch_id, rows)` adalah `security invoker`, `search_path=''`, dan editor+.
  - Batch dikunci `FOR UPDATE`, harus milik pemanggil dan berstatus `validated`.
  - Baris aset diproses lebih dulu, lalu penilaian. Tiap baris berjalan dalam subtransaksi, jadi baris error dilewati.
  - Upsert aset per `asset_code` hanya memakai kunci yang terisi; jika tidak ada yang berbeda, hasilnya `unchanged` tanpa UPDATE dan tanpa audit.
  - Alias wilayah/pemanfaatan di-resolve di DB. Aset nonaktif ditolak per baris.
  - Penilaian di-upsert per (aset, tanggal), memakai yang terbaru bila ganda.
  - Hasil (`CommitResult`) masuk ke `import_batches.report.commit`. Akumulasi hasil memakai `jsonb[]` (O(n)).
- **TS (`lib/import/`):**
  - `parse.ts`: SheetJS di Web Worker (`worker.ts`, validasi ikut jalan di worker). Kolom opsional baru "Alasan Override"; bila tidak ada, dipakai Catatan Temuan.
  - `validate.ts`: tiga status DESIGN §12.2 — Ditolak, Peringatan data, Temuan risiko. Teks bebas hanya di-trim, baris baru dipertahankan.
  - `diff.ts`: baru/berubah/sama, normalisasinya sama dengan RPC.
  - `load.ts`: konteks validasi + data existing, memakai `lib/supabase/paginate.ts` (`fetchAll`, melewati `max_rows=1000`).
  - Kontrak payload di `contract.ts`.
- **UI `/import`:** 3 langkah (Unggah → Validasi & pratinjau → Konfirmasi).
  - Cek ekstensi, MIME, magic bytes ZIP, dan ukuran 5 MB. Tersedia Batal dan timeout 30 dtk untuk worker.
  - Filter pilih-satu dan paginasi 50 baris. Detail "Berubah" memakai label Indonesia.
  - Laporan error berupa CSV `;`. Viewer hanya-baca.
  - Action `lib/actions/import.ts` (`requireRole("editor")`, zod, error RPC dipetakan sendiri). `serverActions.bodySizeLimit = "4mb"`.
- **Export:** `/export/xlsx` (round-trip), `/export/template` (kosong), `/export/csv` (filter URL `/aset` + `kolom`/`urut`, pemisah `;`, BOM).
  - Akses `requireRole("viewer")` (non-allowlist → 403), `no-store`.
  - Netralisasi formula injection (`/^[\s'"]*[=+\-@]|^[\t\r\n]/`). Sel xlsx selalu string, tanpa `f`.
  - Tombol "Ekspor" ada di `/aset`.
  - Form aset menyimpan `utilization_raw` = label kanonik (bukan null) agar export → import tidak memunculkan perubahan semu.
- **Angka file asli:**
  - 137 baris (136 aset + 1 penilaian), 0 Ditolak, 4 Temuan risiko (3 hak lewat + 1 < 12 bln).
  - Peringatan: D1 44 nilai / 39 luas, D4 136, D5 123, alias 11, D2 3.
  - Diff vs seed: 137 Sama. Impor ulang dan round-trip juga semuanya Sama.
- **P2 Fase 6 tertutup:** `SectionBoundary` → `components/ledger/SectionBoundary.tsx`; tombol Ekspor `/aset`; sonner sudah `aria-live="polite"` + label "Notifikasi".
- **Test:** pgTAP 174 (12 file), Vitest 154, e2e 72 lolos + 8 skip (`e2e/import.spec.ts`: viewer, impor asli → dashboard 136, impor ulang, round-trip, CSV Jawa Barat 12 baris, 1440/375 × terang/gelap). Screenshot di `docs/screenshots/fase-7/`.
- **Gate:** `db reset`, test db 174, db lint, typecheck, lint, test 154, contrast 104/104, build, e2e 72/72 hijau.
- **Menunggu keputusan user:**
  1. Editor tidak bisa *mengoreksi* penilaian lama lewat impor, karena RLS `assessments_update` hanya untuk admin; baris seperti itu menjadi error "koreksi hanya admin". Selama semua user admin (§9.1) ini belum berdampak. Pilihannya: biarkan, atau beri editor policy update terbatas.
  2. Skor 4–5 tanpa catatan di impor hanya diberi peringatan (form menolaknya), supaya penilaian asli 251116 tetap masuk.
  3. ID berformat ribuan ("251.116") dinormalisasi menjadi 251116 (`ponytail:` di `normCode`).
  4. Viewer boleh ekspor (data memang bisa dibaca via RLS).
  5. Pemisah CSV `;` (Excel id-ID).
- **P2 terbuka:**
  - Sonner: timer **tidak** jeda saat toast mendapat fokus keyboard (hanya saat hover/expand); perlu pembungkus sendiri.
  - `import_batches` tertinggal berstatus `validated` bila RPC gagal.
  - `rows_*` pada batch dikirim klien (informasional saja).
  - Editor bisa membedakan "batch tidak ada" dari "bukan milik Anda".
  - `fetchAll` dibatasi 20.000 baris (`ponytail:`).
  - P2 Fase 5/6 lain (jadwal "Tak terjadwal", view `current_date`, warning prerender `Date.now()`, dsb.) masih terbuka.


### Hasil Fase 8
- **Keputusan user (23 Nov 2026):**
  - Aktivasi versi **terpisah** dari hitung ulang (hitung ulang tetap eksplisit, dengan pratinjau).
  - Versi baru = **draf salinan versi aktif** yang bisa diubah/dihapus; versi yang pernah aktif atau dipakai penilaian **terkunci**.
  - Koreksi massal "perlu review" = tetapkan status baru **atau** konfirmasi apa adanya; `utilization_raw` dipertahankan, perubahan diaudit.
- **Migrasi baru (hanya menambah):** `20261123000700_settings.sql`.
  - Kolom `scoring_params.activated_at`.
  - RPC: `create_params_draft`, `save_params_draft` (atomik), `activate_params_version` (atomik, tanpa recalc), `preview_params_impact` (matriks dari→ke + belum dinilai), `resolve_utilization_review` (≤ 5.000 aset), `scoring_params_is_locked`.
  - Trigger `allowed_emails_aa_guard`: normalisasi email, tidak bisa mencabut/menurunkan diri sendiri, minimal 1 admin (advisory lock).
  - Trigger `scoring_params_aa_guard` (pesan validasi ramah, rubrik 30/30 sebelum aktivasi, kunci versi), `score_criteria_aa_guard`, constraint trigger *deferred* satu versi aktif, `assessments_ab_params_guard` (hanya versi yang pernah aktif; ubah versi hanya ke versi aktif dan hanya penilaian terakhir).
  - Audit untuk `allowed_emails`, `score_criteria`, alias; normalisasi alias.
  - Allowlist & alias = DML langsung + RLS admin. Tidak ada pembuatan user auth (`auth.admin.createUser` tidak dipakai).
- **TS:**
  - `lib/schemas/settings.ts`: bobot % → fraksi lewat integer 0,01% sehingga Σ = 1 persis.
  - `lib/actions/settings.ts`: 15 action, semuanya lewat `requireRole("admin")`; errcode → pesan Indonesia.
  - `lib/settings/{types,load}.ts`.
  - UI `app/(app)/pengaturan/*`: tab `?tab=pengguna|parameter|rubrik|alias|review&versi=N`.
  - `components/shell/AdminNavItem.tsx`: link Pengaturan hanya untuk admin.
- **Review keamanan (opus):** 0 P0/P1. 3 P2 diperbaiki: versi draf dipakai penilaian / ubah versi penilaian lama, insert rubrik ke versi terkunci, simpan draf tidak atomik.
- **Review visual (opus):** 0 P0. 6 P1 diperbaiki: pratinjau basi (Aktifkan dinonaktifkan saat draf belum disimpan), tab mobile tersembunyi (flex-wrap), hapus alias tanpa Urungkan, konfirmasi massal tanpa dialog, bar aksi mobile (hanya saat ada pilihan), kolom review. P2 diperbaiki: `aria-describedby`, fokus ringkasan error, warna total, heading, rubrik `dl`, key Suspense, copy "Tutup"/"Tetapkan status", Urungkan ubah peran.
- **Test:** pgTAP 262 (13 file), Vitest 165 (19 file), e2e 100 lolos + 12 skip (skenario tulis hanya desktop) — `e2e/pengaturan.spec.ts`: editor/viewer ditolak & tanpa link, admin tambah/ubah/cabut pengguna (diri sendiri terlindungi), draf → bobot → pratinjau → aktivasi (skor lama tetap), alias baru dipakai impor, konfirmasi massal, 5 tab × 1440/375 × terang/gelap. Screenshot `docs/screenshots/fase-8/`.
  - e2e memulihkan parameter lewat `psql` superuser lokal (`session_replication_role=replica`) — **hanya untuk DB lokal**. State akhir: versi aktif 1, 136 aset, 123 perlu review.
- **Gate:** `db reset`, test db 262, db lint, typecheck, lint, test 165, contrast 104/104, build, e2e 100/100 hijau.
- **Ponytail / P2 terbuka:**
  - `methods` per kategori belum bisa diedit di UI.
  - Daftar dampak dibatasi 200 baris; daftar review menampilkan 500 baris pertama; select native.
  - Normalisasi alias ganda JS/PG bisa berbeda untuk karakter non-ASCII (hapus alias memakai nilai DB).
  - `serverActions.bodySizeLimit = "4mb"` berlaku untuk semua action.
  - Sonner: timer tidak jeda saat toast mendapat fokus keyboard.
  - Belum diuji e2e: terapkan hitung ulang, tetapkan status, alias pemanfaatan, edit rubrik, hapus draf.
  - Dari Fase 5–7: batch impor tertinggal `validated` bila RPC gagal; `rows_*` dari klien; jadwal "Tak terjadwal" ±134 baris; view/RPC `current_date` (UTC); warning prerender `Date.now()` (auth-js `_loadSession`); galat ganda tanpa h1; `RightTimeline` tanpa `role=region`; `TopValue` dua link; "Ditambah 0"; basis 136; tabel `/aset` RiskBadge `md` + scroller bersarang; UI buat/ubah aset belum ada.
- **Menunggu keputusan user:** keputusan terbuka Fase 7 (editor mengoreksi penilaian lama lewat impor; skor 4–5 tanpa catatan = peringatan; viewer boleh ekspor; CSV `;`) tetap belum diputuskan — tidak tersentuh di Fase 8.

### Hasil Fase 9
- **Review keamanan (opus):** `db lint` bersih. Terverifikasi lewat katalog: RLS aktif di 13/13 tabel, view `security_invoker`, `search_path=''` di semua fungsi, anon tanpa grant tabel/fungsi, policy memakai `(select auth.*())`, tidak ada FK tanpa index. Semua action diekspor `requireRole` sebelum zod; `safeNext` callback aman; export ternetralisasi; tanpa `dangerouslySetInnerHTML`.
  - **P1 ditutup:** peran dicocokkan dengan `auth.jwt()->>'email'`, jadi ganti email ke entri allowlist orang lain = eskalasi. Lokal tertahan konfirmasi (`new_email`), tetapi kini juga ditolak DB: migrasi `20261124000100_hardening.sql` (trigger `auth_users_email_immutable`, login hanya Google). pgTAP `hardening.test.sql` (+ cek anon tanpa grant/execute di `public`).
  - **P2 terbuka (dicatat):** editor bisa PATCH langsung `assets.utilization_needs_review`/`last_monitored_at` (melewati antrean review admin; tetap diaudit) → grant update per kolom; editor bisa mengubah `status`/`report` batch impor miliknya; `fail()` di `lib/actions/settings.ts` meneruskan pesan Postgres bawaan dengan errcode yang sama; hook tidak cek provider/`email_verified`; default ACL `supabase_admin` (hanya relevan bila objek dibuat lewat Studio).
- **Header & sesi:**
  - CSP nonce **tidak** diadopsi: nonce mewajibkan render dinamis dan tidak kompatibel dengan `cacheComponents`/PPR (Next 16 CSP guide). Tetap `'unsafe-inline'` (`ponytail:` di `next.config.ts`), mitigasi: tanpa sink XSS, `object-src`/`base-uri`/`frame-ancestors` ketat.
  - HSTS tanpa `preload` (tidak berlaku untuk `*.vercel.app`, berisiko bila domain sendiri).
  - Cookie sesi `Secure` di produksi (`lib/supabase/cookie-options.ts`, dipakai server/proxy/browser). HttpOnly tidak mungkin (client browser membaca sesi); opsi lanjutan: OAuth lewat route server.
  - Matcher proxy hanya mengecualikan `_next/static`, `_next/image`, `favicon.ico`; SVG template `public/*` dihapus.
  - Warning `blocking-prerender-current-time` (auth-js `_loadSession` → `Date.now()`) **tetap**: `await connection()` di `UserMenu`/`ensureAllowed` tidak menghilangkannya; berasal dari pustaka, tidak fatal.
- **A11y (WCAG 2.2 AA):** `e2e/a11y.spec.ts` axe (wcag2a/aa, 21a/aa, 22aa) di 17 halaman × terang/gelap × 1440/375, **0 pelanggaran, tanpa pengecualian**. Diperbaiki: label-content-name-mismatch (UserMenu, TopValue), `dl` tidak valid (parameter), wadah tabel scroll dapat difokus (`components/ui/table.tsx`), `RightTimeline` `role=region`+`tabIndex`, `TopValue` satu tab stop per baris, dashboard galat = satu h1 + satu "Coba lagi". Toast: timer jeda saat fokus (focusin → pause sonner, `ponytail:` di `components/ui/sonner.tsx`), diuji e2e (> 8 dtk). Bar Recharts tanpa roving focus **diterima** (jalur tabel `ChartFrame` terjangkau keyboard).
- **Performa (Pixel 7, CPU 4×, Fast 4G):** JS awal gz /dashboard 322 → **218 KB**, /aset 239 KB, /pengaturan 252 KB. LCP /dashboard ≈ 1,0 s, /aset 0,58 s, /pengaturan < 0,6 s (target 1,5 s ✅). Perbaikan: impor chart langsung (bukan barrel), `CategoryValue` lazy (`next/dynamic`, ssr:false), link /import `prefetch={false}` (SheetJS 120 KB tidak ikut di-prefetch).
  - **Selisih:** JS dashboard 218 vs target 150 KB (react-dom 71 + framework Next 45 KB saja ±116 KB). Rencana: bundle analyzer, `dynamic` untuk Select/Sheet/Toaster, cek chunk 39 KB. INP belum diukur.
  - `use cache` + `cacheTag` **tidak** diadopsi: data dibaca client per-user (cookie + RLS), `use cache` tidak boleh membaca `cookies()`; alternatif secret client + `requireRole` melonggarkan RLS. Tunda sampai TTFB terbukti masalah.
- **P2 ditutup:** "Ditambah 0" → "Tidak ada yang berakhir < 12 bulan"; bar cakupan diberi penanda ambang 20% (basis 136 kini terbaca); "Tak terjadwal" dilipat (`<details>`); navigasi bulan kalender mobile ringkas; RiskBadge tabel `/aset` `sm`. Diterima: scroller `/aset` `max-h-[70vh]` (dibutuhkan virtualizer, region dapat difokus).
- **P2 tetap terbuka:** `methods` per kategori di UI; daftar dampak 200 / review 500; normalisasi alias non-ASCII; `bodySizeLimit 4mb` global; batch impor tertinggal `validated`; `rows_*` dari klien; "batch tidak ada" vs "bukan milik Anda"; `fetchAll` 20.000; view/RPC `current_date` (UTC); UI buat/ubah aset.
- **Test:** pgTAP 266 (14 file), Vitest 165, e2e 173 lolos + 17 skip (`a11y.spec.ts` 68; `pengaturan.spec.ts` + hitung ulang, tetapkan status, alias pemanfaatan, edit rubrik, hapus draf; `aset.spec.ts` + toast jeda fokus). State akhir: versi aktif 1, 136 aset, 123 perlu review.
- **Gate:** `db reset`, test db 266, db lint, typecheck, lint, test 165, contrast 104/104, build, e2e hijau.
- **Menunggu keputusan user:**
  1. Keputusan terbuka Fase 7 (editor mengoreksi penilaian lama lewat impor; skor 4–5 tanpa catatan = peringatan; viewer boleh ekspor; CSV `;`).
  2. Terima selisih JS dashboard 218 KB vs 150 KB, atau lanjut optimasi bundle.
  3. P2 grant kolom `assets` untuk editor (menutup PATCH langsung `utilization_needs_review`) — sekarang atau setelah deploy.
  4. Untuk Fase 10: kredensial Google OAuth, email admin pertama produksi, nama repo/project/domain.

