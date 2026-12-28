# DIBGI Apps v1.4: AI Creator memakai API key DIBGI

Dibuat 28 Des 2026. Paket: `DIBGI_Apps_v1.4_CRM_Kasir_AICreator_AI.zip` (dikirim di chat, tidak tersimpan di project). Lanjutan v1.3 (CRM + Kasir + AI Creator, satu login, PHP 8.3 + MySQL, cPanel).

## Keputusan
- Tombol **Buat dengan AI** langsung menulis di server (OpenAI gpt-6-luna, teks saja): AI Design, AI Video, Video Framework (per scene), AI Marketing. Gambar dan video dibuat pelanggan di aplikasi lain.
- 300 permintaan/bulan per klien = **batas peringatan, bukan batas henti** (keputusan pemilik). Admin diberi tahu setiap kelipatan 300.
- Peringatan ke admin DIBGI lewat email dan WhatsApp (n8n), workflow yang sama dengan Ad Studio v1.5. Klien tidak melihatnya.
- Pengaman: 10 permintaan/menit dan 300 job/hari per usaha (batas harian sudah ada sejak v1.3).

## Teknis
- API key di `storage/config.ai.php` (contoh: `config.ai.contoh.php`), di luar web root. Tanpa file ini, AI Creator kembali ke antrean n8n v1.3.
- Menu superadmin **AI & saldo** (`/ai.php`): pemakaian dan biaya per klien, catat saldo, Uji AI, kirim peringatan uji.
- Tabel baru: `ai_usages`, `ai_balances`, `ai_notices`. Upgrade: `upgrade_v1.3_ke_v1.4.sql`.
- Sisa saldo adalah perkiraan; pemakaian Ad Studio dengan akun OpenAI yang sama tidak ikut terhitung.

## Status
- [x] 221 uji lulus di MySQL 8.0 (178 uji lama CRM/Kasir/AI Creator + 43 uji AI); ini pertama kalinya aplikasi diuji di MySQL sungguhan
- [x] Pembaruan v1.3 → v1.4 dengan data, pemasangan baru dari ZIP, tampilan laptop dan HP
- [ ] Panggilan ke OpenAI asli belum diuji (pakai tombol Uji AI setelah key diisi)
- [ ] Pasang di cPanel, isi `config.ai.php`, sambungkan pengirim WhatsApp di n8n
- [ ] Kebijakan privasi: isi brief diproses OpenAI
- [ ] Landing Daftar Usaha masih menulis AI Creator butuh "tambahan otomasi AI"; ubah setelah v1.4 online
