# DIBGI AI Creator — Ringkasan Proyek

Pemilik: PT Digital Abadi Gemilang (DIBGI) · Admin: Mas'ud · Status: MVP Tahap 1 (prototipe UI), versi 0.2 · Diperbarui: 20 Nov 2026; harga diperbarui 8 Des 2026; demo, ebook & SOP biaya AI 27 Des 2026
Versi server terbaru: DIBGI Apps v1.4 dengan tombol AI (lihat `DIBGI-Apps-v1.4-AI-Creator-API-Key-DIBGI.md`).
Kontak resmi: WhatsApp 0857-1450-1100 (wa.me/6285714501100) · digitalabadigemilang@gmail.com

## 1. Apa ini
Web app (calon PWA) untuk membuat desain, video, materi pemasaran, dan mengelola iklan Meta dengan AI, untuk beberapa unit bisnis dari satu workspace:
- DIBGI — Bisnis utama (teknologi/B2B, mis. CCTV EZVIZ)
- Tanur — Travel (mis. Paket Umrah 12 Hari)
- LPK — Pendidikan (mis. Pelatihan Jepang)

File kerja: `DIBGI_AI_Creator_MVP_Tahap1.html` (satu file HTML, berjalan tanpa internet).
**Demo publik (27 Des 2026):** https://prt-ai-creator.digitalabadigemilang.workers.dev/ — frontend saja (satu file HTML di Cloudflare), tanpa backend, tanpa penyimpanan; data hilang saat refresh. Paket deploy: `dibgi-ai-creator-cloudflare.zip` (index.html, demo-dibgi-ai-creator.html, _headers). Menu Proyek Saya di demo masih menampilkan harga lama "Paket Starter Rp499.000/bulan" — perlu diganti.
Panduan pemakaian (Claude Docs): https://claude.ai/artifact/4Y5EAuDQZpmQLxZg46T7AC
**SOP Backend & Biaya AI (Claude Docs, 27 Des 2026):** https://claude.ai/artifact/XtWRffJWndWUY8iHheYsm4
Ebook investor: `Ebook_DIBGI_AI_Creator_Investor.pdf` (21 halaman A4, versi 0.2).
**Tiga ebook (27 Des 2026), masih memuat harga lama 199/349/499, perlu diperbarui:**
- `Ebook_1_Rancangan_Aplikasi_DIBGI_AI_Creator.pdf` (16 hlm) — tim teknis/mitra pengembang: tujuan, peta 11 modul (demo vs server v1.3), arsitektur, alur job AI via n8n, peran & data, logika modul, keamanan, deploy, peta jalan.
- `Ebook_2_Product_Knowledge_Pemasaran_DIBGI_AI_Creator.pdf` (16 hlm) — sales & mitra penjual: pitch, fitur→manfaat, paket & harga, pembeda, 8 keberatan, demo 10 menit, corong, caption/hook/pesan WA, metrik, aturan jujur.
- `Ebook_3_Panduan_Pemakaian_DIBGI_AI_Creator.pdf` (18 hlm) — pelanggan: persiapan, tampilan, langkah per menu, rutinitas, masalah umum, contoh minggu pertama, lampiran.
Landing page pra-pesan: `landing-dibgi-ai-creator-prapesan.html` (payment link per paket + kalkulator demo) dan `halaman-jual-dibgi-ai-creator.html` (order via WhatsApp + halaman terima kasih). **Keduanya masih memakai harga lama; jangan dipakai sebelum diganti.** Landing dengan harga resmi: https://claude.ai/artifact/2PyD2dvEeXcj9Vp7grPfNH
Proyek terkait: DIBGI Kasir (lihat `claude/LOVABLE-dibgi-kasir.md`).

## 2. Perubahan yang sudah dikerjakan
- Logo resmi PT Digital Abadi Gemilang (sidebar, favicon, ikon HP, halaman Spesifikasi MVP).
- Panduan Admin & Manajemen (Claude Docs).
- Proyek Saya: 13 proyek, kartu ringkasan, filter, form "+ Proyek baru" (tersimpan di memori).
- Menu **Iklan Meta** (v0.2), 4 tab: Batas untung (margin, CPA Impas, CPA Target, ROAS Impas, CPL); Uji framework 2×2 (4 ID iklan, kode pesan WA, batas rugi uji = 2× CPA Target); Indikator & keputusan (Matikan / Biarkan / Naikkan 20–30% / Segarkan kreatif); SOP 9 tahap + tangga budget.
- AI Design: 5 tombol Contoh brief (DIBGI Kasir). AI Video: 5 contoh arahan + simulasi job. Menu **Video Framework**: 6 framework, 3–6 scene, total 30 dtk (hook 3, CTA 4), unduh/lampirkan BRIEF-VIDEO.
- Kontak resmi di sidebar dan halaman Spesifikasi.

## 3. Penawaran (KEPUTUSAN 28 Des 2026, menggantikan 8 Des)
Yang dijual adalah **TOOL** (langganan per bulan), bukan jasa konten. Tetap produk terpisah dari AI Ad Studio. **Memakai API key DIBGI** (keputusan 28 Des 2026 siang, membatalkan "biaya AI ditanggung pelanggan"), karena pelanggan tidak akan mau menitipkan key miliknya. Hanya untuk teks (prompt, naskah, caption); gambar dan video tetap dibuat pelanggan di aplikasinya sendiri. Perkiraan gpt-6-luna ±Rp21 per permintaan, ±Rp6.400 per pelanggan pada batas 300 permintaan/bulan (kurs Rp18.440). Batas 300/bulan disetujui 28 Des 2026. Tombol AI sudah dibuat di DIBGI Apps v1.4 (28 Des 2026).

| Paket | Harga/bulan | Isi |
|---|---|---|
| 1 Aplikasi: AI Creator | Rp99.000 | AI Creator saja |
| 1 Aplikasi: Kasir atau CRM | Rp199.000 | Kasir saja atau CRM saja |
| 2 Aplikasi | Rp249.000 | Pilih dua |
| 3 Aplikasi | Rp329.000 | Kasir + CRM + AI Creator |

Paket 3 aplikasi turun dari Rp399.000 ke Rp329.000 (keputusan 28 Des 2026), supaya lebih murah dari membeli terpisah (Rp249.000 + Rp99.000 = Rp348.000).

**Peringatan saldo (permintaan pemilik 28 Des 2026, sudah dibuat di v1.4):** admin DIBGI diberi peringatan untuk menambah saldo OpenAI bila permintaan AI pelanggan melewati 300, supaya aplikasi tetap berjalan. Dikerjakan bersama pemasangan tombol AI. **Keputusan 28 Des 2026:** setelah 300 permintaan AI tetap berjalan (300 = batas peringatan, bukan batas henti); admin cukup menambah kredit di OpenAI. Peringatan memakai cara yang sama dengan Ad Studio v1.5: email dan WhatsApp admin lewat n8n.

Harga baru sudah tampil di landing Daftar Usaha, Panduan AI Creator, dan Materi Penawaran (28 Des 2026). Masih harga lama: demo Cloudflare, tiga ebook, ebook investor, 2 file landing lama, SOP Backend & Biaya AI, Simulasi Laba Rp199.000.

Otomasi WhatsApp dan otomasi AI = tambahan di luar paket.

Tidak berlaku lagi: 199/349/499 (8 Des) dan Starter Rp499.000, Growth Rp999.000, Pro Rp1.999.000 (20 Nov).

Dari penawaran pra-pesan 20 Nov, perlu dikonfirmasi apakah tetap berlaku dengan harga baru (tidak disebut di ebook 27 Des):
1. Bonus Template Kalender Konten 30 Hari (3 edukasi, 2 kepercayaan, 2 jualan per minggu)
2. Bonus Paket Otak Iklan (lembar batas untung, template Otak Iklan, checklist sebelum publish)
3. Bonus onboarding 1-on-1 30 menit (brand kit + batas untung iklan pertama)
4. Garansi pra-pesan: dana kembali penuh bila akses belum dibuka sampai tanggal rilis; bulan pertama dihitung sejak akun aktif

Belum diputuskan: tanggal rilis, kredit AI & jumlah pengguna per paket (usulan di bagian 12), refund setelah akses dibuka, aturan turun paket, alamat login akun berlangganan.

## 4. Menu aplikasi
| Menu | Fungsi | Status |
|---|---|---|
| Dashboard | Ringkasan desain, video, kampanye, prospek, kredit AI | Data dummy |
| AI Design | Brief poster/banner/IG/brosur/katalog | Demo — modul AI pertama |
| AI Video | Text/Image to Video, provider awal Runway | Simulasi job |
| Video Framework | Storyboard 30 dtk, 3–6 scene | Storyboard + brief, simulasi job |
| AI Marketing | Riset, copywriting, campaign TOF–MOF–BOF, batasan klaim | Rancangan form |
| Iklan Meta | Batas untung, uji framework 2×2, indikator keputusan, SOP 9 tahap | Kalkulator & indikator berfungsi |
| Proyek Saya | Daftar proyek, filter, tambah proyek | Interaktif (tanpa penyimpanan) |
| Aset Saya | Gambar, video, brand kit | Butuh storage |
| CRM & Leads | Prospek dari landing page, WhatsApp, Instagram | Butuh backend |
| Laporan | Rekap penggunaan | Dummy |
| Spesifikasi MVP | Ruang lingkup, RBAC, teknologi, keamanan, skema DB, tahapan | Dokumen acuan |

(Status di atas untuk prototipe/demo.)

## 5. Aturan keputusan iklan (bawaan)
| Kondisi | Keputusan |
|---|---|
| Belanja ≥ 2× CPA Impas, 0 penjualan | Matikan |
| Belanja ≥ 1× CPA Impas, 0 penjualan, CTR link < 0,8% | Matikan (hook gagal) |
| CPA > Impas selama 3 hari | Matikan / uji ulang hook |
| CPA antara Target dan Impas, data < 3 hari | Biarkan, cek besok |
| CPA ≤ Target, ≥ 5 penjualan dalam 3 hari, frekuensi < 2,5 | Naikkan budget 20–30% |
| Frekuensi > 3 dan CTR turun | Segarkan kreatif |
Prinsip: perubahan di akun iklan hanya dengan persetujuan pemilik; satu perubahan per adset per hari; tidak ada janji hasil.

## 6. Peran (RBAC)
Admin (lintas bisnis, platform, kredit, audit) · Manager (bisnis, tim, persetujuan, laporan) · Operator (membuat konten) · Klien (brief, masukan, setuju, unduh). Akses dibatasi per business_id / membership. Di v1.3: admin = semua + hapus; staff = Operator tanpa hapus.

## 7. Rencana teknis
Rencana awal: Next.js + TypeScript, Tailwind; FastAPI atau NestJS; PostgreSQL; Redis + worker; storage S3-compatible; PWA di domain HTTPS. Yang dibangun dan dipakai: PHP 8.3 + MySQL + n8n di DIBGI Apps v1.3. Tabel inti rencana awal: users, businesses, memberships, roles/permissions, projects, assets, brand_kits, ai_jobs, credit_wallets/transactions, leads, campaigns, audit_logs. Tahapan: fondasi → AI Design → AI Video → AI Marketing → billing & deployment.

## 8. SOP kerja konten
Manager buat proyek & tujuan → Operator isi brief → AI buat konsep → Operator rapikan → Manager (dan Klien) setujui → simpan di Aset & publikasi → lead masuk CRM, PIC, follow-up ≤24 jam → laporan Jumat. Proyek dengan iklan berbayar mengikuti SOP iklan 9 tahap.

## 9. Pasar dan aturan jual
Kementerian UMKM mencatat 30,2 juta UMKM non-pertanian per 31 Des 2025, 99,7% mikro. Strategi bertahap: grup internal → jaringan klien → UMKM luas.
Aturan: sebut sebagai pra-pesan/versi awal; tampilkan status fitur apa adanya; jangan klaim angka dummy sebagai hasil; tidak ada testimoni karangan, hitung mundur palsu, atau kuota karangan.

## 10. Batasan prototipe/demo
Belum ada login, database, storage; tombol AI masih simulasi (kecuali kalkulator & indikator Iklan Meta); proyek baru hilang setelah halaman ditutup; angka dummy; belum terhubung ke akun Meta Ads.

## 11. Checklist berikutnya
- [x] Logo, panduan, daftar proyek, ebook investor, modul Iklan Meta, kontak resmi
- [x] Harga: Rp99.000/bulan (28 Des 2026), tampil di landing Daftar Usaha, panduan, dan materi penawaran
- [x] Backend login, peran, database: ada di Apps v1.3, belum diuji di MySQL hosting
- [x] Demo publik di Cloudflare Workers (27 Des 2026)
- [x] Tiga ebook: rancangan, product knowledge & pemasaran, panduan pemakaian (27 Des 2026)
- [x] SOP backend + hitungan biaya AI (27 Des 2026)
- [x] Batas 300 permintaan AI/bulan per pelanggan disetujui (28 Des 2026)
- [ ] Tulis batas itu di syarat layanan
- [ ] Perbarui harga di SOP Backend & Biaya AI (metodenya sudah cocok: key DIBGI, teks saja)
- [ ] Ganti harga di demo (Proyek Saya), 2 file landing lama, dan ebook investor
- [ ] Tanggal rilis, kebijakan refund setelah akses dibuka, alamat login pelanggan
- [ ] Payment link Midtrans/Xendit (cek tarif fee; hitungan memakai asumsi 3%)
- [ ] Konfirmasi bonus pra-pesan; buat file Bonus 1 dan 2 bila tetap berlaku
- [ ] Data tiap bisnis, daftar pengguna & peran
- [ ] Domain + hosting HTTPS untuk versi server
- [ ] VPS + n8n, akun Runway & OpenAI, workflow job AI, pencatatan biaya per job; koneksi Meta Ads

## 12. Biaya AI dan kelayakan harga (ARSIP: usulan dengan gambar dan video dibayar DIBGI, tidak dipakai. Hitungan berlaku: bagian 3 dan SOP Backend & Biaya AI)
Kurs Rp18.440/US$ (JISDOR 22 Des 2026). Harga provider bayar-sesuai-pemakaian, cek ulang bulanan.

| Item | Harga resmi | Rupiah |
|---|---|---|
| Runway gen4_turbo (image-to-video) | 5 kredit/dtk, US$0,01/kredit | Rp922/dtk · Rp9.220 per 10 dtk |
| Runway gen4.5 (premium) | 12 kredit/dtk | Rp22.128 per 10 dtk |
| Runway gen4_image_turbo | 2 kredit/gambar | Rp369/gambar |
| OpenAI gpt-image-2.6-flare | US$30 per 1 jt token gambar keluaran | perkiraan ±Rp460–550/gambar standar, s.d. ±Rp3.500 kualitas tinggi |
| OpenAI gpt-6-luna (teks) | US$0,10 masuk / US$0,50 keluar per 1 jt token | ±Rp18 per caption |
| n8n | Community self-host gratis (VPS ±US$3–7/bln); Cloud Starter €24/bln, 2.500 eksekusi | |

Catatan: OpenAI gpt-image-1-mini dihentikan 1 Des 2026.

- Video Framework 30 dtk (26 dtk AI + 4 gambar) ≈ Rp25.500; dengan retake 2× ≈ Rp51.000.
- Biaya AI per klien/bulan: ringan ±Rp30.000, sedang ±Rp137.000, berat ±Rp369.000.
- **Kesimpulan:** Rp199.000 layak HANYA dengan kuota kredit. Usulan kuota paket AI Creator: 30 gambar + 100 teks + 30 dtk video gen4_turbo (cadangan retake 1,5×) ≈ maks Rp60.000 (30% harga). Sisa per klien ±Rp128.000 setelah fee 3% (asumsi) dan bagian VPS (asumsi 20 klien).
- Usulan top-up: +10 dtk video Rp20.000; +1 video Framework 30 dtk Rp60.000; +50 gambar Rp50.000. gen4.5 hanya lewat top-up.
- Ganti batas bawaan v1.3 (300 job/hari) dengan kuota kredit bulanan; alarm bila biaya AI klien > 40% harga paket.
