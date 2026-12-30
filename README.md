# Billing WiFi MikroTik Auto-Isolir QRIS - KiosPage

Panduan teknis dan arsitektur sistem **Billing WiFi MikroTik (RT/RW Net / ISP Lokal)** dengan fitur **Auto-Isolir Jatuh Tempo**, monitoring **OLT FTTH**, **GenieACS TR-069**, **Bot Telegram**, dan rekonsiliasi pembayaran **QRIS Dinamis** otomatis tanpa potongan melalui [PayGate](https://paygate.cv/).

Dikembangkan oleh **KiosPage** ([https://kiospage.com/](https://kiospage.com/)) - Izzul, Lamongan, Jawa Timur, Indonesia.

> **Demo Live:** Uji coba langsung di [https://demo-wifi.kiospage.com](https://demo-wifi.kiospage.com)

## Arsitektur Sistem

```text
[Pelanggan PPPoE/Hotspot]
         |
         v
  [ONT / Modem FTTH] <--- GenieACS (TR-069 ACS)
         |
         v
     [OLT GPON/EPON] (Monitoring redaman RX/TX dBm)
         |
         v
  [MikroTik RouterOS] <--- API RouterOS (Auto-Isolir & Buka Isolir)
         |
         v
  [Server Billing KiosPage] <---> [Bot Telegram Admin & Teknisi]
         |
         v
  [PayGate QRIS Dinamis] ---> Webhook HMAC-SHA256 ---> Status Lunas Instan
```

## Fitur Utama

1. **Integrasi RouterOS PPPoE & Hotspot:** Sinkronisasi profil kecepatan, status sesi aktif, dan kontrol IP address list langsung ke MikroTik melalui API terenkripsi.
2. **Auto-Isolir Otomatis:** Ketika melewati tanggal jatuh tempo dan grace period, pelanggan otomatis dipindahkan ke profil/address-list isolir dengan halaman pengingat tagihan tanpa mengganggu pelanggan lain.
3. **Pembayaran QRIS Dinamis 0% Potongan:** Tagihan menampilkan QRIS Dinamis nominal tepat (EMVCo Tag-54 + CRC16-CCITT). Begitu webhook pembayaran terverifikasi, isolir dibuka otomatis dalam hitungan detik.
4. **Monitoring OLT FTTH & GenieACS TR-069:** Pantau redaman optik pelanggan, status ONT online/LOS, dan lakukan provisioning atau reboot modem dari satu dashboard.
5. **Notifikasi & Bot Telegram:** Cek status pelanggan, riwayat pembayaran, dan gangguan jaringan langsung dari Telegram oleh admin maupun teknisi lapangan.
6. **Multi-Periode & Laporan Keuangan:** Pengelolaan tagihan bulanan, cetak struk thermal, ekspor rekap kas, dan pengingat WhatsApp otomatis.

## Alur Auto-Isolir & Reaktivasi

1. Scheduler harian mengecek invoice dengan status `BELUM_BAYAR` yang melewati `jatuh_tempo`.
2. Sistem memanggil API MikroTik untuk memindahkan secret PPPoE atau user Hotspot ke profile `ISOLIR` dan memutus sesi aktif agar pelanggan menerima redirect halaman tagihan.
3. Pelanggan membuka link tagihan, memindai QRIS Dinamis dari **PayGate**, dan membayar sesuai nominal persis.
4. Webhook terverifikasi memperbarui status invoice menjadi `LUNAS`, mengembalikan profile pelanggan ke paket asli, dan mengirim notifikasi sukses.

## Dokumentasi & Tautan Resmi

- **Website Utama KiosPage:** [https://kiospage.com/](https://kiospage.com/)
- **Live Demo Billing WiFi:** [https://demo-wifi.kiospage.com](https://demo-wifi.kiospage.com)
- **Panduan Teknis (GitHub Pages):** [https://kiospage.github.io/billing-wifi-mikrotik.html](https://kiospage.github.io/billing-wifi-mikrotik.html)
- **Portal Cloudflare Pages:** [https://kiospage.pages.dev/](https://kiospage.pages.dev/)
- **Dokumentasi Billing WiFi (Vercel):** [https://kiospage.vercel.app/billing-wifi.html](https://kiospage.vercel.app/billing-wifi.html)
- **Payment Gateway PayGate:** [https://paygate.cv/](https://paygate.cv/)
- **Repo Terkait (QRIS Dinamis EMVCo):** [https://github.com/kiospage/qris-dinamis-emvco](https://github.com/kiospage/qris-dinamis-emvco)
- **WhatsApp Resmi:** [0858-1533-3998](https://wa.me/6285815333998)
