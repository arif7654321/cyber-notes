# Threat Model Kantor Akuntan 3 Orang

Tanggal: 02-12-2026 
Disusun oleh: Arif

## 1\. Ringkasan skenario

\<Sebuah kantor akuntan mengelola laporan pajak, neraca keuangan dan rekening bank milik puluhan klien dalam sebuah server lokal. Seluruh staff mengirim dan menerima dokumen sensitif tersebut melalui lampiran email. Penyerang mencoba memantau profil staf kantor di media sosial, lalu mengirim umpan email phishing berisi faktur pajak palsu untuk mengeksploitasi komputer staf yang membuka lampiran tersebut. Setelah berhasil masuk, penyerang menanamkan akses jarak jauh agar bertahan di jaringan internal, sebelum akhirnya mencuri basis data klien dan mengenkripsi seluruh file di server dengan ransomware.\>

## 2\. Empat pertanyaan threat model

### 2.1 Apa yang dilindungi?

- Data sensitif klien: Laporan pajak, neraca keuangan, nomor rekening bank, dan basis data puluhan klien.

### 2.2 Dari siapa?

- Penipu oportunis

### 2.3 Apa yang bisa salah?

- Jika penipu oportunis memanfaatkan rendahnya kewaspadaan staf terhadap lampiran email maka komputer staf dapat terinfeksi perangkat lunak berbahaya.
- Jika penyerang memanfaatkan lemahnya pembatasan akses antara komputer staf dan server lokal, maka penyerang dapat menanamkan akses jarak jauh untuk bertahan di dalam jaringan internal.
- Jika penyerang memanfaatkan basis data yang tidak terenkripsi dan dan tidak ada salinan cadangan terisolasi, maka data keuangan klien akan dicuri dan seluruh file di server terkunci oleh ransomware

### 2.4 Apa yang kita lakukan?

- Melatih staf untuk mengenali ciri email phishing
- Mengaktifkan sistem penyaringan lampiran email dan membatasi hak akses staf ke server lokal
- Membuat offline backup di luar jaringan utama

## 3\. Daftar aset

| Aset | Dampak (1-5) | Alasan |
| :---- | :---- | :---- |
| Basis data dan rekening bank klien | 5 | Pencurian data finansial memicu penipuan langsung, tuntutan hukum, dan denda regulasi perlindungan data. |
| Laporan pajak dan neraca keuangan | 5 | Kebocoran atau manipulasi dokumen merusak validitas pelaporan pajak klien dan menghancurkan kredibilitas firma. |
| Server lokal	| 5 | Enkripsi ransomware pada server menghentikan seluruh akses file dan melumpuhkan layanan kantor secara total. |
| Reputasi dan kepercayaan klien | 4 | Insiden kebocoran data mendorong klien memutus kontrak kerja sama dan menyulitkan mendapatkan klien baru. |
| Sistem email kantor | 4 | Pembajakan akun email mengganggu komunikasi resmi dan mempermudah penyerang menipu klien dengan identitas staf. |
| Komputer kerja staf | 3 | Infeksi pada satu perangkat menghambat produktivitas individu, tetapi operasional kantor tetap berjalan jika infeksi terisolasi. |

## 4\. Tabel risiko

| No | Risiko | Peluang | Dampak | Skor | Tindakan murah |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Pencurian basis data dan rekening bank klien dari server lokal. | 4 | 5 | 20 | Aktifkan fitur enkripsi bawaan sistem operasi dan terapkan pembatasan izin akses folder berdasarkan peran staf. |
| 2 | Penguncian seluruh file server akibat infeksi ransomware. | 4 | 5 | 20 | Lakukan pencadangan data rutin ke media penyimpanan eksternal dan cabut perangkat tersebut dari server setelah proses selesai. |
| 3 | Infeksi perangkat lunak berbahaya pada komputer staf melalui lampiran faktur pajak palsu. | 5 | 3 | 15 | Terapkan aturan konfirmasi melalui telepon sebelum membuka lampiran baru dan aktifkan filter pemblokiran ekstensi file berbahaya pada email. |
| 4 | Penanaman akses jarak jauh oleh penyerang untuk bertahan di jaringan internal. | 3 | 4 | 12 | Aktifkan firewall bawaan pada setiap komputer dan cabut hak akses administrator dari akun kerja harian staf. |
| 5 | Kebocoran laporan pajak dan neraca keuangan saat dikirim melalui lampiran email. | 3 | 4 | 12 | Kunci file lampiran dengan kata sandi dan kirimkan kata sandi tersebut melalui saluran komunikasi terpisah. |
| 6 | Pengumpulan informasi staf dari media sosial untuk merancang umpan phishing. | 5 | 2 | 10 | Tetapkan kebijakan pembatasan unggahan detail pekerjaan dan atur privasi akun media sosial seluruh staf. |

## 5\. Tiga risiko teratas dan tindakannya (tugas mandiri)


### Risiko 1: Pencurian basis data dan rekening bank klien dari server lokal

- Skor:  20 
- Mengapa tinggi:  Data finansial karena bernilai jual tinggi. Kebocoran data finansial dapat memicu tuntutan hukum, denda regulasi, dan hilangnya kepercayaan klien secara permanen.
- Tindakan murah:  Aktifkan fitur enkripsi bawaan sistem operasi dan terapkan pembatasan izin akses data berdasarkan peran masing-masing staf
- Siapa dan kapan:  Administrator TI mengatur hak akses dan enkripsi pada awal bulan dan meninjau ulang daftar izin setiap akhir bulan.
- Titik rantai serangan yang diputus:  pencurian data
- Tanda tindakan berhasil: Staf tidak dapat membuka folder klien di luar tanggung jawabnya, dan file yang disalin ke luar server tidak dapat terbaca tanpa kunci dekripsi

### Risiko 2: Penguncian seluruh file akibat ransomware

- Skor:  20 
- Mengapa tinggi:  serangan ransomware biasa menyasar usaha kecil melalui email phishing dan dapat menghentikan seluruh operasional kantor seketika karena semua laporan pajak berada dalam satu server.
- Tindakan murah:  Lakukan backup rutin ke penyimpanan eksternal dan cabut perangkat penyimpanan tersebut dari server setelah proses backup selesai.
- Siapa dan kapan:  Penanggung jawab TI menjalankan backup setiap hari kerja pukul 17.00 WIB sebelum kantor tutup
- Titik rantai serangan yang diputus:  penghancuran ketersediaan data
- Tanda tindakan berhasil: Tersedia salinan data terbaru yang terpisah secara fisik dari jaringan dan uji coba restore data berjalan lancar setiap bulan


### Risiko 3: Infeksi perangkat lunak berbahaya pada komputer staf melalui lampiran faktur pajak palsu

- Skor:  15 
- Mengapa tinggi:  Pekerjaan harian staf bergantung pada kirim/terima lampiran email dari luar. Penipu membuat umpan faktur pajak yang meyakinkan dengan memanfaatkan profil staf di media sosial
- Tindakan murah:  Terapkan aturan konfirmasi melalui telepon sebelum membuka lampiran dari pengirim baru dan aktifkan pemblokiran ekstensi file berbahaya pada sistem email.
- Siapa dan kapan:  Seluruh akuntan wajib memverifikasi lampiran setiap kali menerima email mencurigakan. Administrator TI mengaktifkan filter email mulai pekan ini.
- Titik rantai serangan yang diputus:  pTahap pengiriman umpan dan eksploitasi awal.
- Tanda tindakan berhasil: Lampiran berekstensi berbahaya otomatis terblokir oleh sistem email.

## 6\. Catatan belajar

- Hal baru yang saya pelajari:  Penyerang dapat mendapatkan profil kita di media sosial untuk mencari tahu kelemahan kita.
- Yang masih membingungkan: -
