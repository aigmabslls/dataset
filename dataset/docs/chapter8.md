# Bab 8 PENGUMPULAN DAN PENGOLAHAN DATA

Unsur-unsur pengumpulan dan pengolahan data dalam sistem pemantauan harus mencakup prosedur yang menjamin tingkat perlindungan data yang tinggi. Secara umum, prosedur tersebut harus sesuai dengan yang ditetapkan oleh produsen pencatat data dan didasarkan pada akal sehat. Bab ini menyoroti aspek-aspek utama dari tugas ini, termasuk penyimpanan data di lapangan (data mentah), pengambilan data dan frekuensinya, perlindungan data, serta dokumentasi.

## 8.1 PENYIMPANAN DATA MENTAH

Data yang belum melalui proses validasi atau verifikasi umumnya disebut sebagai data mentah, yang biasanya disimpan oleh data logger dalam format biner. Perangkat penyimpanan harus bersifat non-volatil, sehingga kemampuan penyimpanan data tidak terpengaruh oleh hilangnya daya sistem.

### A. Jenis Penyimpanan Data
Setiap jenis penyimpanan data yang tersedia dan metode transfer data yang sesuai memiliki persyaratan khusus dengan kelebihan dan kekurangan yang berbeda-beda.

*   Perangkat Solid State: Data dapat dibaca di komputer pusat menggunakan perangkat lunak yang disediakan oleh produsen.
*   Kartu Data: Perangkat lunak khusus dan perangkat pembaca kartu data mungkin diperlukan untuk mentransfer data.
*   Media Magnetik: Perangkat lunak dan peralatan khusus diperlukan untuk membaca dan mentransfer data dari pita ke komputer pusat.
*   Chip Data EEPROM: Perangkat lunak pabrikan dan perangkat pembaca EEPROM diperlukan untuk mentransfer data.
*   Komputer Portabel: Kabel khusus, perangkat antarmuka, sumber daya eksternal, dan/atau perangkat lunak mungkin diperlukan.

### B. Kapasitas Penyimpanan Data
Kapasitas penyimpanan yang dibutuhkan bergantung pada interval penghitungan rata-rata, jumlah saluran pencatat data yang aktif, serta pemrosesan tambahan pada pencatat data seperti parameter tambahan yang dijelaskan pada Bagian 4.4. Produsen biasanya menyediakan tabel atau metode untuk menghitung perkiraan kapasitas penyimpanan yang tersedia dalam satuan hari untuk berbagai konfigurasi memori. Tabel 8.1 menyajikan contoh informasi kapasitas penyimpanan untuk kartu data 256 KB dengan interval perekaman sepuluh menit atau per jam.

Menurut tabel tersebut, konfigurasi stasiun pemantauan dengan tujuh saluran aktif (tiga untuk kecepatan angin, tiga untuk arah angin, dan satu untuk suhu) yang diproses dengan interval rata-rata sepuluh menit memiliki kapasitas penyimpanan sekitar 58 hari. Jika pyranometer opsional dan satu anemometer cadangan disertakan, kapasitas penyimpanan berkurang menjadi 49 hari. Ingatlah bahwa ini adalah perkiraan kapasitas penyimpanan; jangan datang pada hari ke-48 untuk mengunduh data. Untuk berjaga-jaga, konsultasikan dengan produsen pencatat data mengenai kebutuhan kapasitas Anda dan asumsikan pengurangan kapasitas penyimpanan yang diharapkan setidaknya satu minggu.

Tabel 8.1 Kapasitas Penyimpanan Kartu 256 kB dalam Hari

| Interval Rata-rata (menit) | 6 Saluran | 7 Saluran | 8 Saluran | 9 Saluran |
| :--- | :--- | :--- | :--- | :--- |
| 10 | 65 | 58 | 53 | 49 |
| 60 | 337 | 308 | 284 | 264 |


Persyaratan kapasitas penyimpanan minimum bergantung pada rentang waktu maksimum antara transfer data. Perkiraan kapasitas juga harus memperhitungkan penundaan dalam mengambil data mentah dari suatu lokasi. Kapasitas penyimpanan minimum data logger harus 40 hari. Hal ini mencerminkan interval transfer data satu bulan (31 hari) dengan tambahan sembilan hari sebagai cadangan untuk menanggapi dan memperbaiki masalah. Rencanakan dengan bijak dan tepat.

## 8.2 PENGAMBILAN DATA

Pemilihan proses transfer dan penanganan data (manual atau jarak jauh), serta model data logger yang digunakan, akan bergantung pada kebutuhan Anda. Hal-hal berikut perlu dipertimbangkan selama proses pemilihan:

*   Ketersediaan tenaga kerja 
*   Waktu tempuh ke lokasi 
*   Aksesibilitas lokasi sepanjang tahun 
*   Ketersediaan layanan telepon seluler 
*   Biaya peralatan 
*   Kebutuhan daya di lokasi 
*   Kemudahan penggunaan 
*   Sistem pendukung yang diperlukan (komputer, modem, perangkat lunak analisis dan presentasi, dll.) .

## 8.3 FREKUENSI PENGAMBILAN DATA

Faktor kunci dalam mencapai tingkat kelengkapan data yang tinggi adalah kemampuan untuk mengidentifikasi masalah potensial dan segera mengambil tindakan . Transfer dan peninjauan data adalah cara utama untuk mencapai tujuan ini. Jadwal transfer data lokasi secara berkala, atau pengunduhan, harus disusun dan dipertahankan. Interval pengunduhan manual maksimum yang disarankan adalah dua minggu sekali. Untuk sistem transfer data jarak jauh, frekuensi pengambilan data mingguan mungkin cukup, tetapi interval yang lebih singkat, seperti dua hari, mungkin diperlukan untuk berhasil mentransfer kumpulan data besar yang terkait dengan rata-rata data sepuluh menit.

Ada kemungkinan timbul situasi yang mengharuskan dilakukannya transfer data tambahan. Misalnya, ketidakteraturan data sensor mungkin terdeteksi selama proses peninjauan data lokasi. Pola cuaca, seperti pembekuan atau badai petir yang parah, yang menimbulkan risiko bagi suatu lokasi, memerlukan transfer dan peninjauan data lanjutan. Untuk menilai setiap situasi dengan lebih baik, tim lapangan dapat dikirim untuk melakukan inspeksi visual atau, jika menggunakan sistem telepon seluler, kumpulan data terkini dapat diunduh dari jarak jauh untuk diperiksa guna menentukan apakah telah terjadi masalah.

## 8.4 PERLINDUNGAN DAN PENYIMPANAN DATA

Terdapat risiko kehilangan atau perubahan data selama program pengukuran. Komponen dan prosedur berikut ini disoroti untuk memberikan panduan dalam meminimalkan risiko tersebut.

### A. Subsistem Pengumpulan Data Elektronik
Selain persyaratan pemrograman pencatat data, proses pengumpulan data yang sebenarnya hanya memerlukan sedikit campur tangan teknisi. Data dilindungi dengan mengikuti prosedur pemasangan, termasuk mengardekan semua peralatan dan penggunaan celah percikan.

### B. Perangkat Keras Komputer
Data lapangan pada akhirnya akan ditransfer ke komputer pribadi untuk dianalisis. Komputer ini akan menjadi lokasi utama basis data kerja, tetapi tidak boleh dijadikan tempat penyimpanan basis data arsip. Lonjakan listrik dan pelepasan muatan statis dapat merusak hard drive dan disket. Ikuti petunjuk dan rekomendasi pabrikan untuk semua sambungan listrik.

### C. Prosedur Penanganan Data
Prosedur penanganan data yang tidak tepat dapat menjadi risiko tertinggi terhadap kehilangan data. Staf teknis akan menjadi pihak yang menangani data dan terus-menerus berinteraksi dengan sejumlah besar basis data mentah dan yang telah diproses. Pastikan bahwa seluruh personel telah dilatih secara menyeluruh dan memahami hal-hal berikut:

*   Perangkat lunak pengambilan data dan sistem operasi komputer (waspadai semua situasi di mana data dapat secara tidak sengaja ditimpa atau dihapus) 
*   Praktik penanganan yang baik untuk semua media penyimpanan data, termasuk kartu RAM, pita, EEPROM, dan disket (lindungi dari muatan statis, medan magnet, dan suhu ekstrem) 
*   Operasi komputer dan praktik keselamatan, termasuk persyaratan grounding.

Untuk mengurangi risiko kehilangan data, simpanlah beberapa salinan basis data, atau cadangan, dan simpanlah setiap salinan di lokasi yang berbeda (bukan di gedung yang sama). Lakukan pencadangan data sesuai jadwal yang sama dengan interval pengambilan data. Tiga media pencadangan data yang umum tersedia adalah disket, pita magnetik, dan CD-ROM. Produsen menyediakan panduan mengenai strategi pencadangan yang paling sesuai dengan kebutuhan spesifik. Berdasarkan kemudahan penggunaan dan harga, sistem pencadangan pita magnetik merupakan metode yang paling disarankan.

## 8.5 DOKUMENTASI

Pekerjaan administrasi tambahan bukanlah tugas yang disukai, tetapi catatan terperinci terkait basis data harus dijaga. Sebuah Log Berkas Data Situs harus dikembangkan untuk berfungsi sebagai log berkas data mentah utama untuk setiap situs. Dengan pemilihan informasi yang relevan, fungsi log dapat diperluas untuk memungkinkan personel melacak keberhasilan transfer data, terutama yang menggunakan teknologi telekomunikasi, serta mendokumentasikan rencana perlindungan data (pencadangan file) sebagaimana dijelaskan pada bagian sebelumnya. Informasi dasar yang harus dimasukkan dalam Log File Data Situs, contohnya disajikan di akhir bab ini, adalah sebagai berikut:

*   Penetapan lokasi 
*   Nama berkas kumpulan data `binary` dan `ASCII` 
*   Tanggal dan waktu awal serta akhir kumpulan data 
*   Tanggal dan waktu transfer data 
*   Metode transfer data: manual atau jarak jauh 
*   Konfirmasi transfer data yang valid: apakah data sudah ada? 
*   Konfirmasi bahwa berkas data telah ditambahkan ke basis data arsip 
*   Tanggal pencadangan basis data 
*   Komentar: masalah, tindakan yang diambil, dll.

Selain manfaat organisasi yang jelas, dokumentasi ini akan memberikan umpan balik pengendalian kualitas yang berharga dan hampir seketika mengenai kinerja peralatan dan kelengkapan data. Misalnya, misalkan entri Log Berkas Data Lokasi menunjukkan bahwa kumpulan data berikutnya harus dimulai pada 1 Juni pukul 13.00. Setelah mengunduh data, cap waktu dan tanggal dari catatan data pertama menunjukkan pukul 10.00 pada tanggal 6 Juni. Perbedaan ini menunjukkan adanya masalah yang jelas. Atau, misalkan entri terbaru menunjukkan bahwa, meskipun data telah berhasil diambil, membangun dan mempertahankan komunikasi situs menjadi semakin sulit. Ini mungkin merupakan indikasi pertama dari kegagalan yang akan terjadi pada telekomunikasi atau catu daya sistem. Inilah saatnya untuk mengunjungi situs dan menyelidikinya sebelum data hilang.