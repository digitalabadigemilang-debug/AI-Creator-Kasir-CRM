# SOP Deployment Aplikasi DIBGI

SOP lengkap (Claude Docs, 28 Des 2026): https://claude.ai/artifact/P8W5td2Ku21z9Y4nKYn3kd

Mencakup DIBGI Apps v1.4 (CRM + Kasir + AI Creator) dan Ad Studio v1.5 di satu akun cPanel. Menggantikan SOP `DEPLOY-cpanel-dibgi-id.md` (arsip).

Enam tahap: 1. Persiapan, 2. DIBGI Apps, 3. Ad Studio, 4. OpenAI + n8n + WhatsApp, 5. Uji dan rilis, 6. Pemeliharaan, pembaruan, rollback.

Tools: cPanel (Domains, MultiPHP Manager, MySQL Databases, Email Accounts, SSL/TLS Status, File Manager, Terminal, phpMyAdmin, Cron Jobs), OpenAI Platform, n8n, pengirim WhatsApp, Chrome/HP, pengelola kata sandi, layanan pemantau situs.

**Keputusan pemilik (28 Des 2026):**
- DIBGI Apps di `appai.dibgi.id`, Ad Studio di `ads.dibgi.id`.
- Nomor pengirim WhatsApp untuk peringatan: 0811-9730-0300 (diberikan pemilik saat ditanya layanan pengirim; peran sebagai pengirim belum dikonfirmasi). Nomor admin/penjualan tetap 0857-1450-1100.

Belum diputuskan: layanan pengirim WhatsApp yang disambungkan ke n8n. SOP belum pernah dijalankan di hosting.
