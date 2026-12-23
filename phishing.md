# Phishing & Penipuan Online — latihan membaca email dan pesan mencurigakan

Tanggal: 23 Desember 2026  
Disusun oleh: Arif

Petunjuk: Baca kelima pesan di bawah ini satu per satu. Untuk setiap pesan, tentukan apakah menurut Anda itu phishing, sah (bukan phishing), atau belum yakin, lalu tulis tiga alasan yang mendukung keputusan Anda. Semua nama perusahaan, domain, dan nomor rekening di bawah ini bersifat fiktif, dibuat khusus untuk latihan.

## Pesan A

```
EMAIL
From: "PT Sumber Makmur Supplies" <finance@sumbermakmur-supply.co>
Reply-To: accounts.payable@sumbermakmur-supplies.com
Return-Path: bounce@mailrelay-free.xyz
Subject: Invoice #INV-2026-0847 — Perubahan Rekening Pembayaran

Yth. Bapak/Ibu Bagian Keuangan,
Sehubungan dengan audit internal, rekening pembayaran kami BERUBAH per hari ini.
Mohon transfer invoice terlampir (Rp 48.500.000) ke rekening baru:
BCA 1234567890 a.n. Hendra Wijaya, SELAMBAT-LAMBATNYA BESOK PAGI.
Terima kasih atas pengertiannya.
Hormat kami, Bagian Keuangan
```

**Keputusan saya: Phishing**

Alasan :
1. Urgensi dipakai agar korban tidak sempat memeriksa.
2. Permintaan transfer ke rekening pribadi, bukan rekening atas nama Kantor/PT
3. Alamat pengirim (from), balasan (reply to), dan jalur pengembalian (return-path) semuanya menggunakan domain yang berbeda. Return-path menggunakan domain relay gratis yang mencurigakan untuk korespondensi bisnis resmi. Jika korban membalas email untuk konfirmasi, balasan akan masuk ke kotak masuk penyerang di Reply-To, bukan ke perusahaan asli

## Pesan B

```
EMAIL
From: "Budi Hartono - Direktur" <b.hartono@pt-majuselalu.com>
Reply-To: budihartono.direktur@gmail.com
Subject: URGENT — Confidential, jangan diskusikan dulu dengan siapa pun

Saya sedang meeting dan tidak bisa telepon.
Tolong segera transfer Rp 75.000.000 ke rekening ini untuk keperluan deal mendadak,
nanti saya jelaskan detailnya setelah selesai meeting. Jangan konfirmasi ke siapa pun dulu ya,
ini masih rahasia sampai pengumuman resmi.
Terima kasih, Budi
```

**Keputusan saya: Phishing**

Alasan :
1. Alamat from menggunkan domain resmi perusahaan namun Reply-to diarahkan ke akun email pribadi agar balasan korban masuk ke kotak masuk pribadi yang mereka kendalikan, bukan email resmi direktur
2. Penyerang memanfaatkan otoritas jabatan direktur agar korban merasa takut/sungkan bertanya kepada orang lain
3. Permintaan transfer dilakukan mendadak tanpa menyertakan dokumen pendukung, invoice dan tujuan rekening yang jelas

## Pesan C

```
EMAIL
From: "Keamanan Akun Bank" <no-reply@bank-centra1.co>
Subject: PENTING: Akun Anda akan DIBLOKIR dalam 24 jam

Kami mendeteksi aktivitas mencurigakan pada akun Anda.
Segera verifikasi identitas Anda di tautan berikut agar akun tidak diblokir permanen:
[Verifikasi Sekarang] → tautan yang terlihat: bankcentral.co.id/verifikasi
→ tautan sebenarnya (saat kursor diarahkan tanpa klik): bit.ly/3xKp9z
```

**Keputusan saya: Phishing**

Alasan :
1. Domain pengirim palsu. Alamat From menggunakan bank-centra1.co—mengganti huruf l dengan angka 1, memakai tanda hubung, dan memakai TLD .co alih-alih domain resmi bank.
2. Ancaman blokir permanen memicu rasa takut agar korban langsung klik dan mengisi data tanpa membuka aplikasi resmi atau menghubungi call center
3. Teks tautan menampilkan seolah-olah mengarah ke bankcentral.co.id/verifikasi, tetapi tujuan aslinya adalah URL shortener bit.ly/3xKp9z. yang bisa saja dipakai untuk menyembunyikan halaman login tiruan sebelum mencuri username, password, atau OTP

## Pesan D

```
WHATSAPP
Pengirim: +62 821-xxxx-xxxx (tidak tersimpan di kontak)

Selamat! Paket Anda tertahan di gudang karena alamat tidak lengkap.
Lakukan konfirmasi alamat dengan membuka aplikasi berikut:
cek-resi-paket.apk
— Kurir Ekspres Nusantara
```

**Keputusan saya: Phishing**

Alasan :
1. Permintaan Instalasi File Berbahaya (.apk). Layanan kurir resmi tidak meminta pelanggan mengunduh dan menginstal file (cek-resi-paket.apk) lewat chat WhatsApp untuk sekadar mengecek resi atau mengonfirmasi alamat. File .apk di Android berpotensi menjadi spyware atau trojan yang mencuri SMS OTP, notifikasi perbankan, kontak, maupun mengambil alih akun
2. Pesan datang dari nomor pribadi/tidak dikenal tanpa identitas akun bisnis terverifikasi atau rujukan nomor resi yang jelas
3. Pembuka "Selamat!" bertolak belakang dengan kabar "paket tertahan di gudang", lalu dipaksa bertindak cepat dengan alasan alamat tidak lengkap.

## Pesan E

```
EMAIL
From: "Vendor ABC Indonesia" <invoice@vendorabc.co.id>
Reply-To: invoice@vendorabc.co.id
Return-Path: invoice@vendorabc.co.id
Subject: Invoice #2026-114 — Jatuh Tempo 30 Hari

Yth. Bapak/Ibu, berikut invoice No. 2026-114 untuk PO-2026-0391,
jatuh tempo 30 hari sesuai kontrak. Pembayaran ke rekening perusahaan
yang sama seperti transaksi sebelumnya (BCA 2000112233 a.n. PT Vendor ABC Indonesia).
Hubungi kami di (021) 5550-1234 bila ada pertanyaan.
Hormat kami, Tim Keuangan Vendor ABC
```

**Keputusan saya: Sah**

Alasan :
1. Domain pada Header Email konsisten
2. Konteks Transaksi Jelas & Tidak Ada Perubahan Rekening
3. Bebas Tekanan Urgensi & Mencantumkan Kontak Resmi

## Bonus: telepon (dibacakan mentor)
Mentor akan membacakan satu skrip telepon secara lisan. Dengarkan baik-baik, lalu jawab: apa yang akan Anda lakukan?

```
SKRIP TELEPON (dibacakan mentor, peserta berperan sebagai penerima)
“Selamat siang, saya menelepon dari bagian keamanan Bank Central. Kami mendeteksi
transaksi mencurigakan senilai Rp 15.000.000 dari rekening Bapak. Untuk membatalkan
transaksi ini, saya perlu memverifikasi kode OTP yang baru saja dikirim ke ponsel Bapak.
Bisa disebutkan 6 digit kodenya sekarang juga, Pak? Waktu kita terbatas sebelum
transaksi diproses sistem.”
```

**Tindakan saya : Tolak Permintaan dan tutup teleponnya**

**Alasan :**
1. Pihak bank resmi tidak meminta OTP lewat telepon
2. Kode OTP (6 digit) dipakai untuk menyetujui atau memvalidasi aksi (seperti login, transfer, atau perubahan pengaturan), bukan untuk membatalkan transaksi
3. Urgensi waktu agar kita tidak melakukan verifikasi
