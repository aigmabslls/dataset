# Bab 9 VALIDASI, PEMROSESAN, DAN PELAPORAN DATA 

Setelah data lapangan dikumpulkan dan ditransfer ke lingkungan komputasi kantor Anda, langkah-langkah selanjutnya adalah memvalidasi dan memproses data, serta menghasilkan laporan. Urutan dan peran dari langkah-langkah ini adalah sebagai berikut:

*   Berkas Data Mentah 
*   Mengembangkan Rutinitas Validasi Data 
*   Pemeriksaan Sistem Umum dan Parameter yang Diukur 
    *   Uji rentang 
    *   Uji relasional 
    *   Uji tren 
*   Menyesuaikan Rutinitas Berdasarkan Pengalaman 
*   Memvalidasi Data 
    *   Melakukan validasi terhadap seluruh data 
    *   Mencetak laporan validasi untuk nilai-nilai yang mencurigakan 
    *   Melakukan rekonsiliasi manual terhadap nilai-nilai yang mencurigakan 
    *   Memasukkan kode validasi 
    *   Memberi tahu operator lokasi mengenai dugaan masalah pengukuran 
*   Membuat Berkas Data yang Valid 
*   Memproses Data dan Membuat Laporan 

Validasi data didefinisikan sebagai pemeriksaan terhadap semua data yang dikumpulkan untuk memastikan kelengkapan dan kewajarannya, serta penghilangan nilai-nilai yang salah. Langkah ini mengubah data mentah menjadi data yang telah divalidasi, yang kemudian diproses untuk menghasilkan laporan ringkasan guna analisis. Langkah ini juga sangat penting untuk menjaga tingkat kelengkapan data yang tinggi; oleh karena itu, data harus divalidasi sesegera mungkin, dalam waktu satu hingga dua hari setelah transfer. Semakin cepat operator situs diberi tahu tentang potensi masalah pengukuran, semakin rendah risiko kehilangan data.

## 9.1 METODE VALIDASI DATA 

Data dapat divalidasi baik secara manual maupun otomatis (berbasis komputer). Metode otomatis lebih disukai karena keefisienan dan kecepatannya, meskipun peninjauan manual tetap diperlukan. Perangkat lunak validasi dapat dibeli, dibuat secara internal menggunakan program spreadsheet seperti Microsoft Excel, Quattro Pro, atau Lotus 123, atau diadaptasi dari proyek utilitas lainnya. Program spreadsheet memiliki keunggulan karena juga dapat memproses data dan menghasilkan laporan, yang umumnya memerlukan format file ASCII.

Pada dasarnya, validasi data terdiri dari dua bagian: penyaringan data dan verifikasi data.

*   Penyaringan Data: Bagian pertama menggunakan rutinitas atau algoritma validasi untuk menyaring seluruh data guna mendeteksi nilai-nilai yang mencurigakan (dipertanyakan dan salah). Nilai yang mencurigakan perlu diteliti lebih lanjut, namun belum tentu salah, seperti kecepatan angin yang sangat tinggi akibat badai petir. Hal ini menghasilkan laporan validasi data yang mencantumkan nilai-nilai yang mencurigakan serta rutinitas yang gagal.
*   Verifikasi Data: Bagian kedua memerlukan keputusan kasus per kasus untuk mempertahankan, menolak, atau mengganti nilai yang mencurigakan dengan nilai valid yang tersedia. Hal ini memerlukan penilaian oleh orang yang berkualifikasi dan memahami peralatan serta kondisi meteorologi setempat.

Keterbatasan validasi data termasuk ketidakmampuan untuk mendeteksi semua kesalahan yang halus, seperti kabel yang longgar secara sporadis. Penerapan komponen jaminan kualitas yang tepat dapat mengurangi kemungkinan terjadinya masalah data. Untuk menjaga data asli, selalu terapkan langkah-langkah validasi pada salinan set data mentah.

### A. Prosedur Validasi 

Prosedur validasi memeriksa parameter sebelum disimpan dan digunakan untuk analisis.

1. Pemeriksaan Sistem Umum 
*   Catatan Data: Jumlah kolom data harus sesuai dengan parameter yang diharapkan per catatan.
*   Urutan Waktu: Memeriksa adanya nilai data berurutan yang hilang berdasarkan cap waktu dan tanggal.

2. Pemeriksaan Parameter Terukur 
Pemeriksaan ini mencakup uji rentang, uji relasional, dan uji tren.

*   Uji Rentang: Bandingkan data dengan nilai batas atas dan bawah. Misalnya, kecepatan angin rata-rata biasanya berkisar antara 0 hingga 25 m/s. Nilai negatif menandakan adanya masalah, sedangkan kecepatan tinggi perlu diverifikasi. Batas-batas tersebut sebaiknya disesuaikan berdasarkan pengalaman dan diubah sesuai musim.

Tabel 9.1 Contoh Kriteria Uji Rentang 

| Parameter | Kriteria Validasi |
| :--- | :--- |
| Kecepatan Angin: Horizontal | |
| Rata-rata | `selisih < Rata-rata < 25 m/s` |
| Simpangan Baku | `0 < Simpangan Baku < 3 m/s` |
| Kecepatan Angin Maksimum | `selisih < Maks. < 30 m/s` |
| Arah Angin | |
| Rata-rata | `0° < Rata-rata ≤ 360°` |
| Simpangan Baku | `3° < Simp. Bak. < 75°` |
| Hembusan Maksimum | `0° < Maks. ≤ 360°` |
| Suhu (Musim Panas) | `5°C < Rata-rata < 40°C` |
| Radiasi Matahari (Opsional) | `offset ≤ Rata-rata < 1100 W/m²` |
| Kecepatan Angin: Vertikal | |
| Rata-rata (F/C) | `offset < Rata-rata < ± (2/4) m/s` |
| Simpangan Baku | `offset < Simpangan Baku < ± (1/2) m/s` |
| Hembusan Maksimum | `offset < Maks. < ± (3/6) m/s` |
| Tekanan Barometrik | `94 kPa < Rata-rata < 106 kPa` |
| ∆T (Opsional) | `> 1,0° C (Siang); < -1,0° C (Malam)` |

*   Uji Relasional: Berdasarkan hubungan fisik yang diharapkan antara parameter. Misalnya, memverifikasi bahwa kecepatan angin pada ketinggian 40 m umumnya lebih tinggi daripada pada ketinggian 25 m.

Tabel 9.2 Contoh Kriteria Uji Relasional 

| Parameter | Kriteria Validasi |
| :--- | :--- |
| Kecepatan Angin: Horizontal | |
| Kecepatan Angin Maksimum vs. Rata-rata | `Kecepatan Angin Maksimum ≤ 2,5 * Rata-rata` |
| Selisih Rata-rata 40 m/25 m | `≤ 2,0 m/s` |
| Selisih Rata-rata 40 m/10 m | `≤ 4 m/s` |
| Kecepatan Angin: Redundansi | |
| Rata-rata ∆ | `≤ 0,5 m/s` |
| Arah Angin | |
| Rata-rata ∆ 40 m/25 m | `≤ 20°` |

*   Uji Tren: Berdasarkan laju perubahan seiring waktu, seperti perubahan suhu udara lebih dari 5°C dalam satu jam.

Tabel 9.3 Contoh Kriteria Uji Tren

| Parameter | Kriteria Validasi |
| :--- | :--- |
| Rata-rata Kecepatan Angin | `Perubahan dalam 1 Jam < 5,0 m/s` |
| Rata-rata Suhu | `Perubahan dalam 1 Jam ≤ 5°C` |
| Tekanan Barometrik | `Perubahan dalam 3 Jam ≤ 1 kPa` |
| Perubahan Suhu | `Perubahan dalam 3 Jam berubah tanda dua kali` |

### B. Penanganan Data yang Mencurigakan dan Data yang Hilang 

Pedoman untuk menangani data yang mencurigakan meliputi:
1. Buat laporan validasi yang mencantumkan nilai, cap waktu, dan kriteria yang tidak terpenuhi.
2. Mintalah orang yang berkualifikasi untuk memeriksa data; ganti data yang tidak valid dengan kode validasi.
3. Gunakan data sensor cadangan jika tersedia dan valid.
4. Simpan Catatan Validasi Data Lokasi yang mencakup nama file, parameter, kode, dan sumber penggantian.

Penting: Simpan file mentah dan file yang telah divalidasi secara terpisah dengan menggunakan ekstensi seperti `.raw` dan `.ver`.

Tabel 9.4 Contoh Kode Validasi 

| Kode | Kriteria Penolakan |
| :--- | :--- |
| -990 | Kejadian tidak dikenal |
| -991 | Kejadian pembekuan atau salju basah |
| -992 | Pelepasan tegangan statis |
| -993 | Bayangan angin dari menara |
| -997 | Kerusakan peralatan |
| -999 | Data hilang |

### C. Pemulihan Data

Didefinisikan sebagai rasio catatan data yang valid yang dikumpulkan terhadap jumlah catatan data yang mungkin :
`Tingkat Pemulihan Data = (Catatan Data yang Dikumpulkan / Catatan Data yang Mungkin) * 100` 

## 9.2 PEMROSESAN DATA DAN PELAPORAN

Hal ini mencakup pelaksanaan perhitungan serta pengelompokan data ke dalam subset untuk laporan seperti tabel ringkasan dan grafik kinerja. Rata-rata per jam merupakan standar, namun perlu diperhatikan agar kode seri yang ditandai dengan `-900` dikecualikan dari perhitungan.

Tabel 9.5 Contoh Pelaporan Data Bulanan 

| Laporan Produk | Presentasi | Ketinggian Pelaporan |
| :--- | :--- | :--- |
| Kecepatan angin rata-rata per jam | Grafik/Tabel | Semua |
| Frekuensi gabungan kecepatan dan arah angin | Tabel | Semua |
| Shear angin rata-rata per jam | Grafik/Tabel | Di semua ketinggian |
| Intensitas turbulensi rata-rata | Grafik/Tabel | Semua |
| Bunga angin | Grafik | Semua |
| Kepadatan daya angin rata-rata per jam | Grafik/Tabel | Semua |

### Parameter dan Perhitungan

1.  Eksponen geser angin vertikal (α):
    `α = Log10(v2 / v1) / Log10(z2 / z1)` 
2.  Intensitas turbulensi (TI):
    `TI = σ / V` (di mana `σ` adalah simpangan baku dan `V` adalah kecepatan rata-rata) 
3.  Kepadatan daya angin (WPD):
    `WPD = 1/(2n) * Σ (ρ * vi³)` 
    *WPD harus dihitung menggunakan semua nilai individual dalam suatu interval, bukan rata-rata jangka panjang tunggal, untuk menghindari penghitungan daya yang terlalu rendah (perbedaan hingga 34%)*.
4.  Kepadatan Udara (ρ):
    `ρ = P / (R * T)` atau diperkirakan berdasarkan ketinggian: `ρ = (353,05 / T) * exp(-0,034 * z / T)`

## 9.3 PELAPORAN JAMINAN MUTU

Laporan berkala (bulanan atau triwulanan) harus memuat:
*   Tanggal kunjungan lapangan dan kegiatan.
*   Masalah pemantauan dan tindakan korektif.
*   Catatan kalibrasi peralatan.
*   Temuan validasi data.
*   Tingkat pemulihan data.