---
sidebar_position: 4
---

# Cara Connect WhatsApp Business

Tutorial ini menjelaskan cara menghubungkan akun WhatsApp Business API ke ChatbotNesia agar pesan masuk dapat dikelola dari satu dashboard.

## Tautkan Iyote Indonesia sebagai Mitra

Sebelum menghubungkan WhatsApp Business di ChatbotNesia, tautkan **Iyote Indonesia** sebagai mitra di Meta Business Settings.

Buka [https://business.facebook.com](https://business.facebook.com), lalu buka **Pengaturan**.

![Buka Meta Business Settings](../../static/panduan/connect-whatsapp-business/step-01.jpeg)

Pilih akun WhatsApp yang akan ditautkan.

![Pilih akun WhatsApp](../../static/panduan/connect-whatsapp-business/step-02.jpeg)

Pilih menu **Mitra**, lalu klik **Tetapkan Mitra**.

![Pilih menu Mitra](../../static/panduan/connect-whatsapp-business/step-03.jpeg)

Masukkan Mitra ID Iyote Indonesia `2730242160496688`, nyalakan tombol **Akses Penuh**, lalu klik **Tetapkan**.

![Masukkan Mitra ID Iyote Indonesia](../../static/panduan/connect-whatsapp-business/step-04.jpeg)

Iyote Indonesia berhasil ditautkan sebagai Mitra.

![Iyote Indonesia berhasil ditautkan](../../static/panduan/connect-whatsapp-business/step-05.jpeg)

## Masuk ke halaman WhatsApp Business

Masuk ke halaman **WhatsApp Business** melalui menu di samping pada dashboard ChatbotNesia.

![Halaman WhatsApp Business](../../static/panduan/connect-whatsapp-business/step-06.jpeg)

## Tambah platform baru

Pada bagian **Platform**, klik tombol **+ Add Platform** untuk menambahkan akun WhatsApp Business.

![Klik Add Platform](../../static/panduan/connect-whatsapp-business/step-07.jpeg)

## Masukkan Nama Platform

Isi **Nama Platform** sesuai kebutuhan. Gunakan nama yang mudah dikenali, misalnya nama perusahaan atau proyek yang akan menggunakan WhatsApp Business API.

![Masukkan Nama Platform](../../static/panduan/connect-whatsapp-business/step-08.jpeg)

## Isi WABA ID

Ikuti langkah berikut untuk mendapatkan **WABA ID**:

1. Buka Meta Business Settings melalui [https://business.facebook.com/settings](https://business.facebook.com/settings).
2. Pada menu sebelah kiri, pilih **Akun → Akun WhatsApp**.

![Menu Akun WhatsApp](../../static/panduan/connect-whatsapp-business/step-09.jpeg)

3. Pilih **WhatsApp Business Account (WABA)** yang akan digunakan.

![Pilih WhatsApp Business Account](../../static/panduan/connect-whatsapp-business/step-10.jpeg)

4. Di halaman informasi akun, salin **WhatsApp Business Account ID (WABA ID)**.

![Salin WABA ID](../../static/panduan/connect-whatsapp-business/step-11.jpeg)

Gunakan WABA ID tersebut pada kolom **WABA ID** saat membuat platform di ChatbotNesia.

![Isi kolom WABA ID](../../static/panduan/connect-whatsapp-business/step-12.jpeg)

## Isi Phone Number ID

Ikuti langkah berikut untuk mendapatkan **Phone Number ID**:

1. Buka Meta Business Settings melalui [https://business.facebook.com/settings](https://business.facebook.com/settings).
2. Pilih akun WhatsApp Business yang akan digunakan.
3. Buka bagian **Phone Numbers**.

![Pilih akun WhatsApp Business](../../static/panduan/connect-whatsapp-business/step-13.jpeg)

![Bagian Phone Numbers](../../static/panduan/connect-whatsapp-business/step-14.jpeg)

4. Klik nomor telepon yang terhubung, lalu salin nilai **Phone Number ID** yang ditampilkan.

![Salin Phone Number ID](../../static/panduan/connect-whatsapp-business/step-15.jpeg)

Gunakan Phone Number ID tersebut pada kolom **Phone Number ID** saat membuat platform di ChatbotNesia.

![Isi kolom Phone Number ID](../../static/panduan/connect-whatsapp-business/step-16.jpeg)

## Isi Meta App ID

Isi kolom **Meta App ID** pada form Create Platform.

![Kolom Meta App ID](../../static/panduan/connect-whatsapp-business/step-17.jpeg)

Jika Anda menggunakan Meta App Developer sendiri, ikuti langkah berikut:

1. Buka Meta for Developers melalui [https://developers.facebook.com/apps](https://developers.facebook.com/apps).
2. Login menggunakan akun Facebook yang memiliki akses ke Meta App.

![Halaman Meta for Developers](../../static/panduan/connect-whatsapp-business/step-18.jpeg)

3. Setelah masuk ke halaman aplikasi, lihat bagian **Dashboard** atau informasi aplikasi.

![Dashboard Meta App](../../static/panduan/connect-whatsapp-business/step-19.jpeg)

4. Salin nilai **App ID** yang ditampilkan.

![Salin App ID](../../static/panduan/connect-whatsapp-business/step-20.jpeg)

Gunakan Meta App ID tersebut pada kolom **Meta App ID** saat membuat platform di ChatbotNesia.

![Isi kolom Meta App ID](../../static/panduan/connect-whatsapp-business/step-21.jpeg)

## Aktifkan Tracking Status dan Incoming Message

Pastikan opsi **Tracking Status** dan **Incoming Message** dalam keadaan tercentang sebelum membuat platform. Pengaturan ini memungkinkan ChatbotNesia menerima status pengiriman dan status pesan yang telah dibaca (delivery & read receipts), serta meneruskan setiap pesan masuk dari pelanggan ke webhook sehingga chatbot dapat menerima dan memproses pesan secara otomatis.

Lalu klik **Create Platform**.

![Centang Tracking Status dan Incoming Message](../../static/panduan/connect-whatsapp-business/step-22.jpeg)

## WhatsApp Business berhasil ditambahkan

Akun WhatsApp Business berhasil ditambahkan dan siap digunakan di ChatbotNesia.

![WhatsApp Business berhasil ditambahkan](../../static/panduan/connect-whatsapp-business/step-23.jpeg)

## Video tutorial

Tonton juga panduan video berikut untuk mempelajari cara connect akun WhatsApp Business secara visual:

<iframe
  width="100%"
  height="400"
  src="https://www.youtube.com/embed/jLtEkKRGzWE"
  title="Tutorial Connect WhatsApp Business di ChatbotNesia"
  frameBorder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowFullScreen
></iframe>

Atau buka langsung di YouTube: [Tutorial Connect WhatsApp Business di ChatbotNesia](https://youtu.be/jLtEkKRGzWE)
