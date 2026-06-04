# Bab 5 PERALATAN STASIUN PEMANTAUAN

Peralatan yang digunakan dalam program penilaian sumber daya angin harus memenuhi semua tujuan pemantauan data Anda. Misalnya, peralatan tersebut harus dapat mengukur parameter yang dipilih secara andal pada ketinggian yang ditentukan selama seluruh masa pemantauan, serta memenuhi tingkat pengambilan data dan akurasi yang ditetapkan. Peralatan tersebut juga harus disesuaikan dengan lingkungan lokasi yang dimaksud (misalnya, cuaca ekstrem, debu, garam) dan keterpencilannya (yaitu, apakah data akan diambil secara manual atau melalui sambungan komunikasi). Peralatan tersebut juga harus teruji, terjangkau, dan mudah digunakan. Sistem pemantauan lengkap dapat dibeli dari satu vendor atau komponen yang digabungkan dari berbagai vendor (lihat Lampiran A).

Bab ini menjelaskan komponen-komponen instrumen pada stasiun pemantauan sumber daya angin. Bab ini memaparkan secara rinci mengenai komponen utama stasiun (sensor, menara, dan pencatat data) serta komponen pendukung seperti sumber daya listrik, kabel, sistem pembumian, perangkat penyimpanan data, perangkat lunak, dan sistem komunikasi. Semua pedoman ini sesuai dengan standar industri yang berlaku untuk *pemantauan meteorologi (lihat `Standar AWEA 8.1 - 1986`: Prosedur Standar untuk Pengukuran Meteorologi di Lokasi Potensial kincir Angin).

## 5.1 SENSOR DASAR
Sensor meteorologi dirancang untuk memantau parameter lingkungan tertentu. Bagian ini menjelaskan instrumen untuk mengukur kecepatan angin, arah angin, dan suhu udara. Tabel 5.1 mencantumkan spesifikasi nominal untuk sensor-sensor ini.

A. Kecepatan Angin
Anemometer cangkir atau baling-baling adalah jenis sensor yang paling umum digunakan untuk mengukur kecepatan angin yang mendekati horizontal.

1. Anemometer cangkir: Alat ini terdiri dari sekelompok cangkir (tiga atau empat cangkir) yang dihubungkan secara sentral ke poros vertikal untuk berputar. Setidaknya satu cangkir selalu menghadap ke arah angin yang bertiup. Bentuk aerodinamis cangkir-cangkir tersebut mengubah gaya tekanan angin menjadi torsi rotasi. Putaran cangkir hampir berbanding lurus dengan kecepatan angin dalam rentang tertentu. Sebuah transduser di dalam anemometer mengubah gerakan rotasi ini menjadi sinyal listrik, yang dikirim melalui kabel ke pencatat data. Pencatat data kemudian menggunakan konstanta pengali (atau kemiringan) dan offset (atau titik potong) yang diketahui untuk menghitung kecepatan angin yang sebenarnya.

2. Anemometer baling-baling: Alat ini terdiri dari baling-baling (atau prop) yang dipasang pada poros horizontal yang diarahkan ke arah angin melalui penggunaan sayap ekor. Anemometer baling-baling juga menghasilkan sinyal listrik yang sebanding dengan kecepatan angin.

Meskipun kedua jenis sensor ini sedikit berbeda dalam hal responsivitasnya terhadap fluktuasi kecepatan angin, tidak ada keunggulan yang jelas dari satu jenis dibandingkan yang lain. Dalam praktiknya, jenis cangkir paling sering digunakan untuk penilaian sumber daya.

Tabel 5.1 Spesifikasi untuk Sensor Dasar 

| Spesifikasi | Anemometer (Kecepatan Angin) | Penunjuk Arah Angin (Arah Angin) | Sensor Suhu |
| :--- | :--- | :--- | :--- |
| Rentang Pengukuran | 0 hingga 50 m/s | 0° hingga 360° (≤8° rentang mati) | -40° hingga 60°C |
| Ambang Batas Awal | ≤1,0 m/s | ≤1,0 m/s | N/A |
| Konstanta Jarak | ≤4,0 m | N/A | N/A |
| Rentang Suhu Operasi | -40° hingga 60°C | -40° hingga 60°C | -40° hingga 60°C |
| Rentang Kelembaban Operasional | 0% hingga 100% | 0% hingga 100% | 0% hingga 100% |
| Kesalahan Sistem | ≤3% | ≤5° | ≤1°C |
| Resolusi Perekaman | ≤0,1 m/s | ≤1° | ≤0,1°C |

Saat memilih model anemometer, hal-hal berikut harus dipertimbangkan:

*   Penggunaan yang Ditujukan: Anemometer yang dirancang untuk aplikasi dengan kecepatan angin rendah, seperti studi polusi udara, biasanya terbuat dari bahan yang ringan. Alat ini kemungkinan tidak cocok untuk lingkungan yang sangat berangin atau bersalju.
*   Ambang Batas Awal: Ini adalah kecepatan angin minimum di mana anemometer mulai berputar dan mempertahankan rotasinya. Untuk tujuan penilaian sumber daya angin, lebih penting bagi anemometer untuk bertahan dari hembusan angin 25 m/s daripada merespons angin di bawah 1 m/s.
*   Konstanta Jarak: Ini adalah jarak yang ditempuh udara melewati anemometer selama waktu yang dibutuhkan cangkir atau baling-baling untuk mencapai 63% kecepatan keseimbangan setelah perubahan mendadak kecepatan angin. Ini adalah “waktu respons” anemometer terhadap perubahan kecepatan angin. Konstanta jarak yang lebih panjang biasanya terkait dengan anemometer yang lebih berat; inersia menyebabkan anemometer membutuhkan waktu lebih lama untuk melambat saat angin berkurang. Anemometer dengan konstanta jarak yang lebih besar dapat melebih-lebihkan kecepatan angin.
*   Keandalan dan Perawatan: Sensor angin bersifat mekanis dan pada akhirnya akan aus, meskipun sebagian besar dilengkapi dengan bantalan khusus yang tahan lama (dua tahun ke atas).

Sensor angin yang paling populer untuk pengukuran sumber daya angin adalah anemometer tiga cangkir `NRG Maximum #40`. Alat ini telah terbukti memiliki keandalan jangka panjang dan stabilitas kalibrasi. Rangkaian cangkir terbuat dari plastik polikarbonat hitam yang dicetak. Rangkaian tersebut dipasang pada poros tembaga berilium yang diperkeras, yang menggunakan bantalan Teflon yang dimodifikasi untuk perputaran. Rangkaian bantalan ini tidak memerlukan perawatan dan tetap akurat setidaknya selama dua tahun di sebagian besar lingkungan.

Penggunaan anemometer cadangan pada ketinggian tertentu direkomendasikan untuk meminimalkan risiko kehilangan data kecepatan angin akibat kegagalan sensor utama. Sensor cadangan ditempatkan sedemikian rupa agar tidak mengganggu pengukuran angin oleh sensor utama. Sensor cadangan juga dapat digunakan untuk menyediakan data pengganti ketika sensor utama berada di ekor menara (yaitu, ketika arah angin menempatkan sensor utama tepat di hilir menara, yang mengakibatkan data yang salah). Secara umum, menyediakan redundansi sensor akan lebih murah daripada melakukan kunjungan lapangan yang tidak terjadwal untuk mengganti atau memperbaiki sensor yang rusak.

Pada awal program pengukuran, hasil pengukuran dari sensor cadangan harus dibandingkan dengan sensor utama melalui perbandingan lapangan secara berdampingan terhadap nilai-nilai yang terekam secara berurutan. Uji ini akan menentukan perbedaan pembacaan yang disebabkan oleh instrumen itu sendiri. Untuk memastikan bahwa jumlah sampel yang dikumpulkan cukup dan mewakili rentang kecepatan angin yang luas, periode pengujian harus berlangsung setidaknya satu minggu. Arah angin harus dicatat selama periode ini agar nilai yang diambil saat salah satu sensor berada di hilir menara tidak dimasukkan dalam perbandingan. Analisis regresi kuadrat terkecil terhadap nilai data yang valid akan memberikan konstanta kalibrasi kemiringan dan offset untuk sensor cadangan.

B. Arah Angin
Sebuah penunjuk arah angin digunakan untuk mengukur arah angin. Jenis yang paling umum menggunakan sirip yang terhubung ke poros vertikal. Baling-baling tersebut terus mencari posisi keseimbangan gaya dengan menyelaraskan dirinya ke arah angin. Sebagian besar baling-baling angin menggunakan transduser tipe potensiometer yang mengeluarkan sinyal listrik yang berkaitan dengan posisi baling-baling. Sinyal listrik ini dikirim melalui kabel ke pencatat data dan menghubungkan posisi baling-baling dengan titik referensi yang diketahui (biasanya utara sejati). Oleh karena itu, penyelarasan (atau orientasi) baling-baling angin ke titik referensi yang ditentukan sangatlah penting.

Data logger memberikan tegangan yang diketahui pada seluruh elemen potensiometer dan mengukur tegangan di titik di mana lengan penyapu bersentuhan dengan elemen konduktif. Rasio antara kedua tegangan ini menentukan posisi penunjuk arah angin. Sinyal ini diinterpretasikan oleh sistem data logger, yang menggunakan rasio (pengali yang diketahui) dan offset (koreksi yang diketahui untuk setiap ketidaksejajaran terhadap titik referensi standar) guna menghitung arah angin yang sebenarnya. Secara elektrik, elemen potensio meter linier tidak mencakup 360° penuh. Area “terbuka” ini merupakan zona mati (deadband) penunjuk arah angin. Ketika lengan penunjuk berada di area ini, sinyal keluaran menjadi acak. Beberapa produsen mengkompensasi zona mati ini dalam perangkat lunak perekam data mereka untuk mencegah sinyal acak. Oleh karena itu, area zona mati tidak boleh sejajar dengan atau dekat dengan arah angin dominan.

Saat memilih penunjuk arah angin, Anda harus menggunakan kriteria pemilihan yang sama seperti untuk anemometer. Perhatikan dengan seksama ukuran area deadband terbuka pada potensio; ini tidak boleh melebihi 8°. Resolusi penunjuk arah angin juga penting. Beberapa membagi rotasi 360° penuh menjadi 16 segmen masing-masing 22,5°. Resolusi ini terlalu kasar untuk mengoptimalkan tata letak array kincir angin.

Model penunjuk arah angin yang populer adalah `NRG 200P` karena desainnya yang sederhana dan kebutuhan perawatannya yang rendah. Alat ini merupakan potensiometer pasif yang terbuat dari komponen termoplastik dan baja tahan karat. Model lain menawarkan kinerja yang lebih baik, seperti sensitivitas yang lebih tinggi, namun hal ini disertai dengan harga yang jauh lebih mahal, yang biasanya tidak sebanding dengan tujuan program.

C. Suhu Udara
Sensor suhu udara ambien pada umumnya terdiri dari tiga bagian: transduser, perangkat antarmuka, dan pelindung radiasi. Transduser mengandung elemen material (biasanya nikel atau platinum) yang memiliki hubungan antara resistansi dan suhunya. Termistor, detektor termal resistansi (RTD), dan semikonduktor adalah jenis elemen umum yang direkomendasikan untuk digunakan. Nilai resistansi diukur oleh data logger (atau perangkat antarmuka), yang menggunakan persamaan yang diketahui untuk menghitung suhu udara aktual. Transduser ditempatkan di dalam pelindung radiasi untuk melindunginya dari radiasi matahari langsung. Pelindung radiasi umum adalah tipe Gill, pelindung pasif berlapis-lapis.

## 5.2 SENSOR OPSIONAL
Selain pengukuran yang diwajibkan, Anda mungkin ingin menyertakan sensor opsional untuk radiasi matahari, kecepatan angin vertikal, ∆T, dan tekanan barometrik. Tabel 5.2 mencantumkan spesifikasi nominal untuk sensor-sensor ini.

Tabel 5.2 Spesifikasi Sensor Opsional

| Spesifikasi | Pyranometer (Radiasi Matahari) | Anemometer W (Kecepatan Angin Vertikal) | Sensor ∆T (Selisih Suhu) | Barometer (Tekanan Atmosfer) |
| :--- | :--- | :--- | :--- | :--- |
| Rentang Pengukuran | 0 hingga 1500 W/m² | 0 hingga 50 m/s | -40 hingga 60°C | 94 hingga 106 kPa (setara permukaan laut) |
| Ambang Batas Awal | N/A | ≤1,0 m/s | N/A | N/A |
| Konstanta Jarak | N/A | ≤4,0 m | N/A | N/A |
| Rentang Suhu Operasi | -40 hingga 60°C | -40 hingga 60°C | -40 hingga 60°C | -40 hingga 60°C |
| Rentang Kelembaban Operasi | 0 hingga 100% | 0 hingga 100% | 0 hingga 100% | 0 hingga 100% |
| Akurasi Sistem | ≤5% | ≤3% | ≤0,1°C | ≤1 kPa |
| Resolusi Perekaman | ≤1 W/m² | ≤0,1 m/s | ≤0,01° | ≤0,2 kPa |

A. Radiasi Matahari Global
Pyranometer digunakan untuk mengukur radiasi matahari global, atau total, yang merupakan gabungan dari sinar matahari langsung dan radiasi langit yang tersebar. Salah satu jenis yang umum menggunakan fotodioda yang menghasilkan tegangan kecil (milivolt) pada resistansi tetap yang sebanding dengan jumlah radiasi matahari (insolasi). Pyranometer yang direkomendasikan, yaitu `LI-COR Model LI-200S`, merupakan sensor fotodioda. Jenis lain yang umum menggunakan termopile, sekelompok sensor termal yang bereaksi terhadap energi radiasi dan menghasilkan tegangan yang sebanding dengan suhu.

Arus keluaran diukur dari kedua jenis tersebut oleh data logger (atau perangkat antarmuka), yang menggunakan faktor pengali dan offset yang diketahui untuk menghitung radiasi matahari global. Arus keluaran biasanya sangat kecil (mikroampere atau kurang). Biasanya, alat ukur akan dilengkapi dengan resistor “penurun” dan penguat yang mengondisikan sinyal untuk mendapatkan rentang keluaran yang memadai.

Pyranometer harus berada pada posisi horizontal yang rata di lokasi pemasangan akhir agar dapat mengukur dengan akurat. Alat ini sebaiknya ditempatkan di atas penghalang apa pun atau dengan lengan boom mengarah ke selatan (di Belahan Bumi Utara) untuk mencegah atau meminimalkan bayangan.

B. Anemometer “W”
Anemometer baling-baling sangat cocok untuk mengukur komponen angin vertikal. Alat ini terdiri dari sebuah baling-baling yang dipasang pada lengan vertikal yang tetap. Sensor ini memerlukan transduser yang dapat mentransmisikan secara elektrik baik arah putaran (yang menunjukkan gerakan ke atas atau ke bawah) maupun kecepatan baling-baling. Sinyal ini biasanya berupa tegangan DC terpolarisasi yang diinterpretasikan oleh sistem pencatatan data (atau perangkat antarmuka). Polaritas menunjukkan arah rotasi; besaran menunjukkan kecepatan rotasi. Perekam data kemudian menggunakan faktor pengali dan offset yang diketahui untuk menghitung kecepatan angin vertikal yang sebenarnya.

C. Sensor Suhu Delta
Parameter ∆T digunakan untuk menentukan stabilitas atmosfer dan didefinisikan sebagai selisih suhu antara sepasang subsistem pengukur suhu yang serasi yang ditempatkan pada ketinggian yang berbeda. Jenis sensor yang disebutkan sebelumnya dapat digunakan dan biasanya diuji pada rentang tertentu serta disesuaikan oleh pabrikan. Diperlukan subsistem yang identik karena adanya kesalahan bawaan dalam metode dan *peralatan yang digunakan. Jika Anda ingin mematuhi pedoman ketat yang disebutkan dalam `EPA Quality Assurance Handbook (1989)`, kesalahan ∆T maksimum yang diperbolehkan adalah 0,003°C/m*. Dengan konfigurasi pemantauan pada ketinggian 10 m dan 40 m, kesalahan yang diperbolehkan akan sekitar 0,1°C, yang cukup kecil. Untuk meminimalkan kesalahan yang disebabkan oleh faktor lingkungan seperti sinar matahari langsung, kedua ketinggian pemantauan harus menggunakan peralatan yang identik (misalnya, pelindung radiasi, perangkat pemasangan, dll.) sehingga keduanya merespons kondisi lingkungan dengan cara yang serupa. Ketika selisih antara kedua nilai tersebut dihitung, kedua kesalahan tersebut hampir sama dan saling meniadakan dalam persamaan. Untuk mengurangi kesalahan radiasi dalam semua kondisi, diperlukan pelindung radiasi yang menggunakan aspirasi paksa (mekanis) atau alami (pasif). Untuk memenuhi pedoman EPA, aspirasi paksa biasanya diperlukan. Anda harus berkonsultasi dengan produsen pencatat data untuk menentukan jenis dan model sensor yang kompatibel.

D. Sensor Tekanan Barometrik
Barometer mengukur tekanan atmosfer (barometrik). Berbagai jenis sensor tekanan barometrik tersedia di pasaran. Sebagian besar model menggunakan transduser piezoelektrik yang menghasilkan sinyal keluaran standar ke data logger. Hal ini mungkin memerlukan sumber daya eksternal agar dapat beroperasi dengan baik. Sekali lagi, konsultasikan dengan produsen data logger untuk menentukan model sensor yang kompatibel.

## 5.3 PENCATAT DATA
Pencatat data (atau perekam data) tersedia dalam berbagai jenis dan telah berkembang dari perekam grafik strip sederhana menjadi kartu elektronik terintegrasi yang terpasang pada komputer pribadi. Banyak produsen menawarkan sistem pencatatan data lengkap yang mencakup perangkat penyimpanan dan transfer data tambahan.

Data logger dapat dikelompokkan berdasarkan metode transfer datanya, baik di lapangan maupun jarak jauh. Data logger yang dilengkapi dengan kemampuan transfer data melalui modem telepon jarak jauh atau ponsel memungkinkan Anda untuk memperoleh dan memeriksa data yang tersimpan tanpa harus sering mengunjungi lokasi. Bagian 5.5 memberikan informasi terperinci mengenai opsi peralatan transfer data.

Data logger harus bersifat elektronik dan kompatibel dengan jenis sensor, jumlah sensor, parameter pengukuran, serta interval pengambilan sampel dan perekaman yang diinginkan. Data logger harus dipasang dalam wadah listrik yang tahan korosi, kedap air, dan dapat dikunci untuk melindungi dirinya sendiri dan peralatan periferal dari lingkungan dan vandalisme. Data logger juga harus:

*   Mampu menyimpan nilai data dalam format serial beserta cap waktu dan tanggal yang sesuai 
*   Menimbulkan kesalahan yang dapat diabaikan pada sinyal yang diterima dari sensor 
*   Memiliki kapasitas penyimpanan data internal minimal 40 hari 
*   Beroperasi dalam kondisi lingkungan ekstrem yang sama seperti yang tercantum dalam Tabel 5.1 
*   Menyediakan media penyimpanan data yang dapat diakses kembali 
*   Beroperasi dengan daya baterai.

Sejumlah pencatat data elektronik yang memenuhi kriteria ini tersedia secara komersial. Daftar vendor disertakan dalam Lampiran A.

## 5.4 PERANGKAT PENYIMPANAN DATA
Setiap pencatat data elektronik dilengkapi dengan perangkat lunak operasi yang mencakup buffer data internal berkapasitas kecil untuk menyimpan sementara data secara bertahap (misalnya, sekali per detik). Algoritma internal menggunakan buffer ini untuk menghitung dan merekam parameter data yang diinginkan. Nilai-nilai data tersebut disimpan dalam salah satu dari dua format memori. Beberapa perekam data memiliki program internal tetap yang tidak dapat diubah; yang lain bersifat interaktif dengan pengguna dan dapat diprogram untuk tugas tertentu. Program ini, beserta buffer data, biasanya disimpan dalam memori volatil. Kelemahannya adalah mereka memerlukan sumber daya listrik yang terus-menerus untuk mempertahankan data. Perekam data yang menggunakan baterai cadangan internal atau memori non-volatil juga tersedia. Perekam data ini lebih disukai karena data tidak akan hilang akibat tegangan baterai yang rendah.

A. Pemrosesan dan Penyimpanan Data
Metode pemrosesan dan penyimpanan data bergantung pada data logger yang dipilih. Pemahaman dasar tentang cara logger memproses data penting terkait masalah perlindungan data (lihat Bab 8). Ada dua format yang umum digunakan untuk merekam dan menyimpan data, yaitu ring memory dan fill and stop.

*   Memori Berputar: Dalam format ini, pengarsipan data berlangsung secara berkelanjutan. Namun, begitu memori yang tersedia terisi penuh, catatan data terbaru akan menimpa yang tertua. Kumpulan data harus diambil sebelum kapasitas memori perangkat penyimpanan tercapai.
*   Memori Isi dan Henti: Dalam konfigurasi ini, begitu memori terisi penuh, tidak ada data tambahan yang diarsipkan. Hal ini secara efektif menghentikan proses pencatatan data hingga memori tambahan tersedia. Perangkat harus diganti atau diunduh dan dihapus sebelum pencatat data dapat mengarsipkan data baru.

## B. Perangkat Penyimpanan 

Sebagian besar produsen menawarkan beberapa opsi untuk perangkat penyimpanan data. Yang paling umum disajikan dalam Tabel 5.3 di bawah ini. 

| Perangkat Penyimpanan | Deskripsi | Konfigurasi Memori/Penyimpanan | Metode Pengunduhan/Kebutuhan |
| :--- | :--- | :--- | :--- |
| Modul Solid State | Perangkat elektronik terintegrasi yang terhubung langsung dengan data logger. | Ring atau Fill and Stop Volatile | Dibaca dan dihapus di lokasi atau diganti.  Diperlukan perangkat pembaca dan perangkat lunak.  |
| Kartu Data | Perangkat baca-tulis yang dapat diprogram yang dipasang ke soket perekam data khusus. | Isi dan Hentikan Volatil/Non-volatil | Dibaca dan dihapus di lokasi atau diganti.  Diperlukan perangkat pembaca dan perangkat lunak.  |
| Chip Data EEPROM | Chip sirkuit terpadu yang menggabungkan perangkat memori baca-saja yang dapat dihapus dan diprogram secara elektrik. | Isi dan Hentikan Non-volatil | Diperlukan perangkat pembaca EEPROM dan perangkat lunak.  |
| Media Magnetik | Disk floppy atau pita magnetik (misalnya, kaset). | Isi dan Hentikan Volatil/Non-volatil | Perangkat lunak diperlukan untuk membaca data dari media. |
| Komputer Portabel | Komputer jenis laptop atau notebook. | Jenis Media Magnetik | Kabel khusus, perangkat antarmuka, dan/atau perangkat lunak mungkin diperlukan.  |

# 5.5 PERALATAN TRANSFER DATA 

Pemilihan proses transfer dan penanganan data serta model pencatat data akan bergantung pada sumber daya dan persyaratan Anda.  Sebagai aturan umum, bekerjasamalah dengan produsen saat memilih peralatan Anda.  Beberapa vendor mungkin mengizinkan Anda menguji sistem mereka sebelum membelinya.  Data biasanya diambil dan ditransfer ke komputer baik secara manual maupun jarak jauh. 

## A. Transfer Data Manual 

Metode ini memerlukan kunjungan ke lokasi untuk mentransfer data.  Biasanya, proses ini melibatkan dua langkah: (1) melepas dan mengganti perangkat penyimpanan yang ada (misalnya, kartu data) atau mentransfer data secara langsung ke laptop; dan (2) mengunggah data ke komputer pusat di kantor.  Keuntungan dari metode manual ini adalah mendorong dilakukannya pemeriksaan visual terhadap peralatan di lokasi.  Kekurangannya meliputi langkah-langkah penanganan data tambahan (sehingga meningkatkan potensi kehilangan data) dan kunjungan ke lokasi yang sering. 

## B. Transfer Data Jarak Jauh 

Transfer jarak jauh memerlukan sistem telekomunikasi untuk menghubungkan data logger di lapangan ke komputer pusat.  Sistem komunikasi tersebut dapat menggunakan kabel langsung, modem, saluran telepon, peralatan telepon seluler, atau peralatan telemetri RF, atau kombinasi dari beberapa di antaranya.  Keuntungan dari metode ini adalah Anda dapat mengambil dan memeriksa data lebih sering daripada melakukan kunjungan ke lokasi. Hal ini memungkinkan Anda untuk segera mengidentifikasi dan menyelesaikan masalah di lokasi. Kerugiannya meliputi biaya dan waktu yang diperlukan untuk membeli dan memasang peralatan. Hal ini mungkin akan bermanfaat dalam jangka panjang jika masalah pemantauan data dapat terdeteksi lebih awal dan segera diatasi. 

Ada dua jenis dasar pengambilan data jarak jauh: yang mengharuskan pengguna untuk memulai komunikasi (call out) dan yang menghubungi komputer pusat melalui sambungan (phone home), keduanya dilakukan pada interval yang telah ditentukan.  Jenis pertama mengharuskan Anda untuk mengawasi operasi telekomunikasi.  Anda memulai komunikasi ke data logger di lapangan, mengunduh data, memverifikasi transfer data, dan menghapus memori logger. Beberapa model pencatat data “call out” kompatibel dengan paket perangkat lunak emulasi terminal berbasis komputer yang dilengkapi fitur panggilan batch.  Panggilan batch mengotomatiskan proses transfer data dengan menginisiasi urutan panggilan modem pada interval yang ditentukan untuk mengakses berbagai situs pemantauan secara berurutan.  Program batch juga dapat ditulis untuk menyertakan rutin verifikasi data.  Anda disarankan berkonsultasi dengan produsen pencatat data untuk memastikan kompatibilitas peralatan mereka dengan fitur bermanfaat ini. 

Data logger tipe “phone home” secara otomatis menelepon komputer pusat untuk mentransfer data. Satu komputer pribadi dapat berkomunikasi dengan jumlah situs yang lebih besar dalam mode panggilan massal dibandingkan dengan mode “phone home”. Dalam kasus terakhir, waktu yang cukup harus dialokasikan untuk setiap panggilan guna memperhitungkan waktu transfer data normal dan beberapa upaya ulang untuk transfer yang gagal. 

Perekam data berbasis seluler semakin populer saat ini berkat kemudahan penggunaannya dan harganya yang terjangkau.  Saat meneliti sistem jenis ini, Anda perlu menentukan persyaratan kekuatan sinyal minimum dari perekam data tersebut dan mengaitkannya dengan pengujian lapangan yang sebenarnya.  Ponsel dapat digunakan di lokasi yang direncanakan untuk mengukur kekuatan sinyal dan mengetahui operator seluler yang tersedia.  Lokasi yang mengalami kekuatan sinyal lemah dapat diperbaiki dengan memilih antena yang memiliki gain lebih tinggi.  Panduan untuk membuat akun seluler biasanya disediakan oleh pemasok pencatat data.  Bekerjasamalah secara erat dengan pemasok dan operator seluler Anda untuk menyelesaikan pertanyaan apa pun sebelum Anda mulai memantau.  Untuk menghindari konflik dengan penggunaan jaringan seluler lokal atau regional, Anda sebaiknya menjadwalkan transfer data selama jam-jam di luar jam sibuk.  Hal ini sering kali memiliki keuntungan ekonomi, karena banyak jaringan seluler menawarkan diskon untuk penggunaan volume di luar jam sibuk.  Selain itu, kemampuan untuk melakukan transfer data secara sering akan memaksimalkan pemulihan data Anda. 

# 5.6 SUMBER DAYA LISTRIK 

Semua sistem pencatat data elektronik memerlukan sumber daya utama yang dirancang untuk memenuhi total kebutuhan daya sistem.  Sumber daya cadangan harus disertakan untuk meminimalkan risiko kehilangan data akibat kegagalan listrik.  Sistem cadangan harus dirancang dengan tujuan menyelamatkan data yang tersimpan. Hal ini dapat dilakukan dengan mematikan perangkat periferal (modem, telepon seluler, dan peralatan transfer data lainnya) pada tingkat tegangan rendah yang telah ditentukan, atau memisahkan sumber daya listrik tertentu yang khusus digunakan untuk melindungi data. 

Sebagian besar sistem menawarkan berbagai pilihan baterai, termasuk baterai litium berumur panjang atau sel asam timbal dengan berbagai opsi pengisian daya (listrik AC atau tenaga surya).  Baterai nikel kadmium tidak dapat menyimpan daya dengan baik pada suhu dingin.  Contoh catu daya disajikan di bawah ini. 

## A. Daya AC 

Daya AC (melalui trafo daya) sebaiknya digunakan sebagai sumber daya langsung sistem hanya jika tersedia cadangan baterai.  Dalam hal ini, Anda harus menggunakan daya AC untuk mengisi daya secara perlahan baterai penyimpanan yang menyediakan daya ke pencatat data.  Pastikan untuk memasang perangkat penekan lonjakan/puncak arus untuk melindungi sistem dari transien listrik.  Selain itu, pastikan kedua sistem terhubung dengan benar ke ground bumi yang sama (lihat Bagian 5.9). 

## B. Baterai Asam Timbal 

Baterai penyimpanan asam timbal tipe gel dengan kemampuan pengosongan mendalam merupakan sumber daya yang disarankan.  Baterai ini tahan terhadap siklus pengosongan dan pengisian ulang yang berulang tanpa secara signifikan memengaruhi kapasitas penyimpanan energinya.  Baterai ini juga menawarkan tingkat keamanan yang lebih tinggi dibandingkan baterai asam basah, karena asamnya terkandung dalam gel dan tidak mudah tumpah.  Selalu berhati-hati saat menangani baterai untuk menghindari korsleting antara terminal baterai. 

## C. Tenaga Surya 

Opsi pengisian ulang tenaga surya merupakan cara yang praktis untuk mengisi ulang baterai asam timbal saat listrik AC tidak tersedia.  Panel surya harus menyediakan daya yang cukup untuk mengisi ulang baterai dan mempertahankan pasokan daya sistem selama periode panjang kondisi sinar matahari rendah (misalnya, bulan-bulan musim dingin).  Sebagai tindakan pencegahan, baterai harus dipilih dengan kapasitas cadangan minimal satu minggu untuk mengoperasikan seluruh sistem tanpa perlu pengisian ulang.  Pastikan panel surya dilengkapi perlindungan bias terbalik dengan dioda untuk mencegah pengosongan daya dari baterai pada malam hari. Selain itu, panel surya harus dilengkapi regulator tegangan untuk menyediakan tegangan yang kompatibel dengan baterai dan mencegah pengisian berlebih. 

# 5.7 MENARA DAN PERALATAN PENUNJANG SENSOR 

## A. Menara 

Ada dua jenis menara dasar untuk pemasangan sensor: menara tabung dan menara rangka.  Untuk kedua jenis tersebut, tersedia varian menara yang dapat dimiringkan, teleskopik, dan tetap.  Selain itu, varian-varian ini dapat berupa menara yang ditopang tali penopang atau menara mandiri.  Untuk lokasi baru, disarankan menggunakan menara tabung yang dapat dimiringkan dan ditopang tali penopang karena kemudahan pemasangannya (menara dapat dirakit serta sensor dapat dipasang dan diperbaiki dari permukaan tanah), persiapan lahan yang minimal, dan biaya yang relatif rendah.  Menara harus: 

* Memiliki ketinggian setelah didirikan yang cukup untuk mencapai tingkat pengukuran tertinggi 
* Mampu menahan beban angin dan es ekstrem yang diperkirakan di lokasi tersebut 
* Memiliki stabilitas struktural untuk meminimalkan getaran yang disebabkan oleh angin 
* Memiliki kabel penopang yang diamankan dengan jenis jangkar yang tepat, yang harus sesuai dengan kondisi tanah di lokasi (lihat Bagian 6.6)
* Dilengkapi dengan sistem perlindungan petir termasuk penangkal petir, kabel, dan tiang pembumian 
* Dilindungi dari vandalisme dan pendakian menara tanpa izin 
* Memiliki semua komponen di permukaan tanah yang ditandai dengan jelas untuk menghindari bahaya tabrakan 
* Dilindungi dari korosi akibat pengaruh lingkungan, termasuk yang terdapat di lingkungan laut 
* Dilindungi dari ternak atau hewan pemakan rumput lainnya. 

## B. Perangkat Keras Penopang Sensor 

Perangkat penyangga sensor mencakup tiang (ekstensi vertikal) dan lengan pemasangan (ekstensi horizontal).  Keduanya harus menempatkan sensor menjauh dari menara penyangga guna meminimalkan pengaruh apa pun terhadap parameter yang diukur yang disebabkan oleh menara dan perangkat pemasangan itu sendiri.  Perangkat penyangga sensor harus: 

* Mampu menahan beban angin dan es ekstrem yang diperkirakan terjadi di lokasi tersebut 
* Memiliki stabilitas struktural untuk meminimalkan getaran yang disebabkan oleh angin 
* Diorientasikan dengan benar sesuai arah angin dominan dan diamankan ke menara 
* Dilindungi dari korosi akibat pengaruh lingkungan, termasuk yang terdapat di lingkungan laut 
* Tidak menghalangi lubang drainase pada rumah sensor.  Penumpukan air dan ekspansi saat kondisi beku kemungkinan besar akan merusak komponen internal sensor.  Tiang sensor berbentuk tabung (berongga) harus digunakan sebagai pengganti bahan padat. 

# 5.8 PENGKABELAN 

Berikut adalah beberapa pedoman untuk memilih jenis kabel listrik yang tepat: 

* Gunakan kabel kelas yang sesuai dengan tingkat tegangan yang digunakan (biasanya tegangan rendah) 
* Gunakan kabel dengan selubung isolasi yang tahan UV 
* Gunakan jenis isolasi dan konduktor yang fleksibel di seluruh rentang suhu yang diperkirakan di lokasi
* Gunakan kabel berpelindung dan/atau kabel pasangan terpilin.  Keduanya mencegah gangguan listrik dari lingkungan memengaruhi pengukuran Anda.  Praktik umum adalah mengikat hanya satu ujung kabel drainase kabel berpelindung ke ground. 

# 5.9 PENYALURAN ARUS TANAH DAN PERLINDUNGAN PETIR 

Peralatan penyaluran arus tanah sangat penting saat menggunakan pencatat data elektronik dan sensor.  Peristiwa lonjakan arus listrik, seperti pelepasan muatan listrik statis, lonjakan atau gelombang arus akibat petir, atau perbedaan potensial tanah, kemungkinan besar akan terjadi selama periode pemantauan yang panjang.  Pada setiap peristiwa tersebut, aliran data berkelanjutan berisiko terganggu akibat kegagalan sensor individu atau kerusakan pada pencatat data.  Produsen menara dan pencatat data mungkin menyediakan kit pembumian lengkap yang dirancang untuk melindungi sistem mereka. Perlu diingat bahwa area pemantauan yang berbeda mungkin memiliki persyaratan yang berbeda. Lokasi yang rentan terhadap aktivitas petir kemungkinan memerlukan tingkat perlindungan yang lebih tinggi. Perlindungan terhadap sambaran langsung tidak dapat dijamin. Setiap jenis kebutuhan pembumian dijelaskan di bawah ini. 

Sistem pembumian titik tunggal, seperti yang ditunjukkan pada Gambar 5.1, merupakan konfigurasi yang direkomendasikan. Pengaturan ini akan meminimalkan potensi timbulnya tegangan offset akibat loop pembumian. Dalam sistem ini, kabel konduktor bawah (`≤10 gauge`) dihubungkan langsung ke tanah melalui tiang pembumian, cincin atau pelat yang ditanam (atau kombinasi keduanya).  Kabel ini tidak dialirkan melalui stud grounding data logger.  Kabel drain atau pelindung sensor secara elektrik dihubungkan ke ground bumi yang sama melalui bus grounding umum data logger (terminal strip).  Ground bumi adalah tingkat potensial listrik (tegangan) yang merujuk pada bumi.  Biasanya, tiang, cincin, dan pelat grounding terbuat dari bahan berbasis tembaga untuk memberikan resistivitas rendah guna pembuangan muatan.  Dimensi-dimensi tersebut akan menentukan luas permukaan kontak dengan tanah, yang merupakan elemen kunci untuk grounding sistem yang tepat. Kombinasi ketiganya dapat digunakan untuk meningkatkan luas area kontak jika semuanya terhubung secara elektrik. 

Sangatlah berguna untuk mengetahui karakteristik resistivitas tanah guna memilih sistem pembumian yang tepat.  Ini adalah resistansi listrik terhadap aliran arus dalam satu satuan volume tanah, yang biasanya terletak di dekat permukaan bumi.  Nilai ini dapat diperkirakan dengan mengukur resistansi antara dua batang konduktif yang ditancapkan ke dalam tanah pada kedalaman dan jarak tertentu.  Secara umum, semakin rendah resistivitas tanah, semakin baik pula kualitas pembumian yang dihasilkannya.  Tanah dengan resistivitas rendah (misalnya, tanah basah) akan dengan cepat menghilangkan potensi tegangan yang terbentuk antara dua titik dan memberikan sistem grounding yang lebih baik.  Tanah dengan resistivitas tinggi (misalnya, pasir kering) dapat menumpuk potensi tegangan dan/atau arus yang besar, yang mungkin bersifat merusak.  Resistansi antara sistem grounding dan tanah harus kurang dari 100 ohm.  Resistivitas tanah kemungkinan akan berubah secara musiman.  Nilai pada awal musim semi, setelah pencairan salju musim dingin, mungkin tidak mencerminkan kondisi tanah selama musim petir. Selain itu, menara di iklim kering mungkin rentan terhadap pelepasan listrik statis jika sistem grounding dilakukan dengan buruk. Jika ragu, ambil pendekatan konservatif dan berikan perlindungan tambahan. Dalam jangka panjang, ini adalah cara yang paling hemat biaya. Bagian 6.7 menyajikan cara tambahan untuk meningkatkan grounding sistem. 

## A. Pemasangan Ground pada Data Logger dan Sensor 

Perangkat pelindung petir, seperti celah percikan, transorb, dan varistor oksida logam (MOV), sebaiknya diintegrasikan ke dalam sistem elektronik data logger untuk melengkapi sistem grounding.  Anemometer dan penunjuk arah angin tersedia dengan MOV sebagai bagian dari rangkaiannya, dan jika tidak, dapat dengan mudah dilengkapi.  Tujuan utamanya adalah membatasi arus lonjakan puncak yang diizinkan mencapai peralatan yang dilindungi sambil mengalihkan arus lonjakan yang merusak.  Anda sebaiknya menanyakan perlindungan yang ditawarkan oleh masing-masing produsen perekam data.  Peralatan perlindungan tambahan mungkin diperlukan di daerah yang rawan petir. 

## B. Grounding Menara 

Peralatan perlindungan petir harus dipasang pada menara dan dihubungkan ke ground umum.  Contoh kit perlindungan petir terdiri dari terminal udara, yang kadang-kadang disebut sebagai penangkal petir, bersama dengan kabel tembaga berukuran besar (`≤10 gauge`), tanpa isolasi, yang disebut sebagai konduktor turun yang dihubungkan ke ground bumi dengan tiang atau lingkaran grounding.  Terminal udara harus memiliki setidaknya satu titik, dengan beberapa titik lebih disukai (terminal udara penunda aliran). 

Peralatan pelindung ini dirancang untuk menyamakan potensi tegangan yang mungkin timbul antara tanah dan udara di puncak menara. Hal ini dicapai dengan menyediakan jalur bagi elektron untuk mengalir dari permukaan tanah ke atas melalui konduktor bawah, lalu disebarkan ke udara sekitar melalui terminal udara. Peralatan ini tidak dimaksudkan sebagai jalur bagi petir untuk mengalir. 

# 5.10 AKURASI DAN KEBERLANJUTAN SISTEM PENGUKURAN 

Produsen menggunakan berbagai definisi dan metode untuk menyatakan akurasi dan keandalan produk mereka.  Dengan mempertimbangkan hal tersebut, bagaimana Anda dapat memastikan bahwa sistem yang Anda rakit akan memenuhi spesifikasi yang tercantum dalam Tabel 5.1?  Bagian ini menyediakan informasi dasar yang diperlukan untuk memilih peralatan yang tepat. 

## A. Akurasi 

Akurasi suatu sistem ditentukan oleh komponen terlemahnya, atau komponen yang paling tidak akurat.  Hal ini juga dipengaruhi oleh kompleksitasnya, serta jumlah total komponen atau tautan.  Pengukuran kecepatan angin, misalnya, memerlukan interkoneksi beberapa komponen (sensor, kabel, dan pencatat data), di mana masing-masing berpotensi menyumbang kesalahan (atau ketidakakuratan) pada parameter yang diukur.  Kombinasi dari kesalahan-kesalahan ini akan menentukan kesalahan sistem untuk parameter tersebut.  Kesalahan yang disebabkan oleh subsistem fisik (sensor) merupakan perhatian utama, karena kesalahan yang terkait dengan subsistem elektronik (pencatat data, pengkondisi sinyal, serta kabel dan konektor terkait) biasanya dapat diabaikan (kurang dari 0,1%). 

Kesalahan sistem adalah selisih (atau ketidakakuratan) antara hasil pengukuran yang dilaporkan dan standar yang berlaku (atau nilai sebenarnya).  Dengan kembali menggunakan kecepatan angin sebagai contoh, ketidakakuratan sistem pada kecepatan angin yang dilaporkan harus kurang dari atau sama dengan 3% dari nilai kecepatan angin sebenarnya pada kecepatan angin 4,5 m/s (10 mph) ke atas.  Hal ini memungkinkan jendela kesalahan sebesar 6% (±3%) yang berpusat pada kecepatan angin sebenarnya. 

Akurasi biasanya dinyatakan dalam tiga cara:

1. Sebagai selisih (seperti pada suhu, `≤1°C`), dihitung sebagai: 
```text
Nilai Terukur - Nilai Standar yang Diterima
``` 

2. Selisih yang dinyatakan sebagai persentase dari nilai standar yang diterima (seperti pada kecepatan angin, `≤3%`), dihitung sebagai: 
```text
((Nilai Terukur - Nilai Standar yang Diterima) / Nilai Standar yang Diterima) * 100
``` 

3. Rasio kesesuaian yang dinyatakan sebagai persentase dari nilai standar yang diterima (seperti, akurasi 95%), dihitung sebagai: 
```text
(Nilai Terukur / Nilai Standar yang Diterima) * 100
``` 

Akurasi sering disalahartikan dengan presisi.  Presisi sistem (kadang-kadang dinyatakan dalam bentuk deviasi standar) adalah ukuran kesesuaian antara nilai-nilai yang diulang dalam kondisi konstan. Dengan kata lain, ini adalah perbandingan antara nilai terukur dengan nilai rata-rata. 

## B. Keandalan 

Keandalan sistem adalah ukuran kemampuan suatu sistem untuk secara konsisten menyediakan data yang valid untuk suatu parameter dalam rentang pengukurannya.  Pemasok biasanya menguji keandalan peralatan mereka untuk menentukan siklus hidup produk. Mereka sering kali memberikan informasi dalam bentuk waktu rata-rata antara kegagalan (MTBF) di bawah kondisi tertentu. Secara umum, indikator terbaik keandalan suatu produk adalah riwayat kinerjanya. Mintalah beberapa referensi kepada pemasok. Prosedur jaminan kualitas yang komprehensif dan sensor cadangan adalah dua cara terbaik untuk meningkatkan keandalan sistem. 