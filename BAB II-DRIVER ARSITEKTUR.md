# BAB II – DRIVER ARSITEKTUR

## 2.1 Kebutuhan Fungsional Utama (Primary Functionality)

Kebutuhan fungsional utama merupakan fungsi-fungsi yang harus tersedia dalam Sistem Layanan KKN Tematik (Membangun Desa). Sistem ini dirancang untuk membantu proses pelaksanaan kegiatan KKN Tematik mulai dari pendaftaran mahasiswa, penempatan desa, bimbingan dosen, pengumpulan laporan kegiatan, hingga penilaian hasil kegiatan mahasiswa.

Sistem ini melibatkan beberapa pengguna, yaitu mahasiswa, dosen pembimbing, admin, dan pihak pengelola KKN. Setiap pengguna memiliki hak akses dan tanggung jawab yang berbeda sesuai dengan perannya masing-masing.

### Tabel 2.1 Kebutuhan Fungsional Utama

| ID | Use Case | Deskripsi | Alasan Arsitektural |
|---|---|---|---|
| UC-01 | Pendaftaran Mahasiswa | Mahasiswa melakukan pendaftaran dengan mengisi identitas dan data persyaratan KKN. | Membutuhkan pengelolaan data mahasiswa, validasi input, dan penyimpanan data secara terstruktur. |
| UC-02 | Verifikasi Pendaftaran | Admin memeriksa kelengkapan data dan persyaratan mahasiswa. | Membutuhkan pengaturan hak akses dan pengelolaan status verifikasi. |
| UC-03 | Penempatan Desa | Admin mengatur dan menetapkan mahasiswa ke desa tujuan KKN. | Membutuhkan hubungan data mahasiswa, kelompok, desa, dan dosen pembimbing. |
| UC-04 | Bimbingan Dosen | Mahasiswa melakukan konsultasi dan dosen memberikan arahan serta bimbingan. | Membutuhkan komunikasi dan penyimpanan riwayat bimbingan. |
| UC-05 | Pengumpulan Laporan | Mahasiswa mengunggah laporan kegiatan KKN untuk diperiksa dosen. | Membutuhkan pengelolaan dokumen, penyimpanan berkas, dan pemantauan status laporan. |
| UC-06 | Pemeriksaan Laporan | Dosen memeriksa laporan dan memberikan catatan perbaikan. | Membutuhkan proses pemeriksaan, pembaruan status, dan pencatatan umpan balik. |
| UC-07 | Penilaian Mahasiswa | Dosen memberikan nilai berdasarkan kegiatan dan laporan mahasiswa. | Membutuhkan pengolahan data penilaian, penyimpanan nilai, dan pembatasan hak akses. |
| UC-08 | Pengelolaan Data KKN | Admin mengelola data mahasiswa, desa, kelompok, dosen, dan kegiatan KKN. | Membutuhkan basis data terpusat dan pengelolaan data yang konsisten. |

Berdasarkan kebutuhan fungsional tersebut, proses pendaftaran, penempatan desa, bimbingan dosen, laporan kegiatan, dan penilaian menjadi fungsi utama yang harus diperhatikan dalam perancangan arsitektur. Seluruh fungsi saling berhubungan sehingga diperlukan sistem yang terintegrasi agar data dapat dikelola secara terstruktur dan meminimalkan kesalahan dalam proses administrasi.

---

## 2.2 Skenario Atribut Kualitas dan Utility Tree

### 2.2.1 Skenario Atribut Kualitas (Quality Attribute Scenario)

Atribut kualitas merupakan aspek yang digunakan untuk menilai kemampuan sistem dalam menjalankan fungsinya dengan baik. Penyusunan atribut kualitas mengacu pada karakteristik kualitas perangkat lunak ISO/IEC 25010, dengan mempertimbangkan kebutuhan Sistem Layanan KKN Tematik.

Atribut kualitas yang diperhatikan meliputi kinerja (*performance efficiency*), keamanan (*security*), keandalan (*reliability*), dan kemudahan penggunaan (*usability*).

#### QA-01 – Kinerja Sistem (Performance Efficiency)

| Aspek | Isian |
|---|---|
| ID Skenario | QA-01 |
| Atribut | Performance Efficiency |
| Sumber | Mahasiswa dan admin |
| Stimulus | Pengguna mengakses sistem dan mengirimkan data pendaftaran secara bersamaan. |
| Artefak | Modul pendaftaran dan basis data sistem KKN. |
| Lingkungan | Sistem digunakan pada periode pendaftaran dengan aktivitas pengguna yang meningkat. |
| Respons | Sistem menerima, memvalidasi, dan menyimpan data pendaftaran. |
| Ukuran Respons | Waktu respons maksimal 3 detik untuk 95% permintaan pada beban uji yang telah ditentukan. |

**Metode pengukuran / kondisi pengujian:** Pengujian dilakukan menggunakan simulasi beberapa pengguna yang mengakses sistem secara bersamaan. Waktu respons diukur sejak pengguna mengirimkan permintaan sampai sistem memberikan hasil. Target tersebut merupakan kriteria rancangan dan perlu dibuktikan melalui pengujian.

#### QA-02 – Keamanan Sistem (Security)

| Aspek | Isian |
|---|---|
| ID Skenario | QA-02 |
| Atribut | Security |
| Sumber | Mahasiswa, dosen, dan admin |
| Stimulus | Pengguna mencoba mengakses data atau fitur yang tidak sesuai dengan hak aksesnya. |
| Artefak | Modul autentikasi dan pengelolaan hak akses. |
| Lingkungan | Sistem digunakan oleh beberapa jenis pengguna dengan hak akses berbeda. |
| Respons | Sistem memeriksa identitas dan hak akses sebelum memberikan akses terhadap fitur atau data. |
| Ukuran Respons | 100% skenario uji akses tanpa izin yang telah ditentukan harus ditolak oleh sistem. |

**Metode pengukuran / kondisi pengujian:** Pengujian dilakukan dengan mencoba mengakses fitur menggunakan akun yang memiliki peran berbeda. Sistem memenuhi target apabila pengguna hanya dapat mengakses fitur sesuai dengan hak aksesnya.

#### QA-03 – Keandalan Sistem (Reliability)

| Aspek | Isian |
|---|---|
| ID Skenario | QA-03 |
| Atribut | Reliability |
| Sumber | Mahasiswa, dosen, dan admin |
| Stimulus | Pengguna mengirimkan data atau mengunggah laporan kegiatan ke dalam sistem. |
| Artefak | Modul penyimpanan data dan pengelolaan dokumen. |
| Lingkungan | Sistem digunakan dalam kegiatan KKN dengan kondisi jaringan yang dapat berubah. |
| Respons | Sistem menyimpan data dan memberikan informasi keberhasilan atau kegagalan proses kepada pengguna. |
| Ukuran Respons | Seluruh transaksi yang dinyatakan berhasil harus tersimpan dengan benar dan dapat diperiksa kembali. |

**Metode pengukuran / kondisi pengujian:** Pengujian dilakukan dengan mengirimkan data dan dokumen, kemudian memeriksa apakah data berhasil tersimpan dan dapat ditampilkan kembali. Pengujian juga mencakup penanganan kegagalan proses penyimpanan.

#### QA-04 – Kemudahan Penggunaan (Usability)

| Aspek | Isian |
|---|---|
| ID Skenario | QA-04 |
| Atribut | Usability |
| Sumber | Mahasiswa, dosen, dan admin |
| Stimulus | Pengguna menjalankan fungsi pendaftaran, bimbingan, pengumpulan laporan, atau penilaian. |
| Artefak | Antarmuka pengguna sistem KKN. |
| Lingkungan | Sistem digunakan melalui perangkat komputer atau telepon genggam. |
| Respons | Sistem menampilkan menu, petunjuk, dan informasi proses yang mudah dipahami. |
| Ukuran Respons | Minimal 90% tugas dalam skenario uji penggunaan berhasil diselesaikan peserta tanpa bantuan. |

**Metode pengukuran / kondisi pengujian:** Pengujian dilakukan dengan meminta pengguna mencoba beberapa fungsi utama sistem. Keberhasilan dinilai berdasarkan kemampuan pengguna menyelesaikan tugas sesuai instruksi yang diberikan.

### 2.2.2 Utility Tree (Pohon Prioritas Atribut Kualitas)

Utility Tree merupakan diagram yang digunakan untuk mengelompokkan atribut kualitas berdasarkan tingkat kepentingan dan tingkat kesulitan teknis dalam penerapannya.

Pada sistem Layanan KKN Tematik, prioritas atribut kualitas ditentukan berdasarkan kebutuhan utama sistem, yaitu menjaga keamanan data mahasiswa, memastikan proses penyimpanan berjalan dengan baik, memberikan kinerja yang memadai, dan menyediakan antarmuka yang mudah digunakan.

| Utility | Atribut Kualitas | Skenario / Leaf | Prioritas (Penting / Sulit) |
|---|---|---|---|
| Kualitas Sistem KKN Tematik | Performance Efficiency | QA-01: Waktu respons sistem | H/H |
| Kualitas Sistem KKN Tematik | Security | QA-02: Pengendalian hak akses | H/H |
| Kualitas Sistem KKN Tematik | Reliability | QA-03: Ketepatan penyimpanan data | H/H |
| Kualitas Sistem KKN Tematik | Usability | QA-04: Kemudahan antarmuka | H/M |

**Gambar 2.1 Utility Tree Sistem Layanan KKN Tematik**

> Tambahkan gambar Utility Tree di sini. Simpan gambar di folder `docs/images/`, kemudian gunakan:
>
> <img width="945" height="588" alt="image" src="https://github.com/user-attachments/assets/806a8f0d-0628-4b11-a30e-02dffad41c02" />


**Penjelasan Utility Tree:**

1. **Performance Efficiency:** sistem harus mampu memproses pendaftaran dan aktivitas pengguna dengan waktu respons yang memadai.
2. **Security:** sistem harus melindungi data mahasiswa, dosen, dan informasi penilaian melalui autentikasi dan pembatasan hak akses.
3. **Reliability:** sistem harus mampu menyimpan data pendaftaran, bimbingan, laporan, dan penilaian secara benar.
4. **Usability:** sistem harus menyediakan tampilan dan navigasi yang mudah dipahami oleh setiap pengguna.

### 2.2.3 Prioritas Utility Tree

Penentuan prioritas dilakukan berdasarkan kepentingan bisnis dan tingkat kesulitan teknis. Keterangan: H (*High*) menunjukkan tingkat tinggi, M (*Medium*) menunjukkan tingkat sedang, dan L (*Low*) menunjukkan tingkat rendah.

| Atribut | Penyempurnaan | ID QA | Penting / Sulit | Alasan |
|---|---|---|---|---|
| Performance Efficiency | Waktu respons sistem | QA-01 | H/H | Proses pendaftaran dan akses data harus berjalan dengan cepat. |
| Security | Autentikasi dan hak akses | QA-02 | H/H | Data mahasiswa dan nilai harus dilindungi dari akses tidak sah. |
| Reliability | Ketepatan penyimpanan data | QA-03 | H/H | Data dan laporan kegiatan harus tersimpan dengan benar. |
| Usability | Kemudahan navigasi | QA-04 | H/M | Pengguna harus mudah memahami dan menjalankan fungsi sistem. |

Berdasarkan tabel tersebut, QA-01, QA-02, dan QA-03 menjadi skenario prioritas utama karena memiliki tingkat kepentingan bisnis dan kesulitan teknis yang tinggi (H/H). Ketiganya menjadi *Architecturally Significant Requirements* (ASR) yang perlu diperhatikan dalam proses perancangan arsitektur.

---

## 2.3 Kendala (Constraints)

Kendala merupakan batasan yang harus diperhatikan dalam proses perancangan dan pengembangan Sistem Layanan KKN Tematik. Kendala dapat berasal dari aturan institusi, teknologi, sumber daya, maupun kondisi penggunaan sistem.

| ID | Kendala | Sumber | Dampak Desain |
|---|---|---|---|
| CON-01 | Sistem harus mengikuti prosedur dan ketentuan pelaksanaan KKN yang ditetapkan pihak universitas. | Kebijakan universitas | Sistem harus menyesuaikan alur pendaftaran, penempatan, bimbingan, dan penilaian dengan prosedur yang berlaku. |
| CON-02 | Data mahasiswa, dosen, desa, dan penilaian harus dikelola secara terstruktur. | Kebutuhan pengelolaan data | Membutuhkan basis data yang terorganisasi dan memiliki hubungan antardata yang jelas. |
| CON-03 | Pengguna memiliki tingkat kemampuan penggunaan teknologi yang berbeda. | Karakteristik pengguna | Antarmuka harus sederhana dan menyediakan petunjuk penggunaan. |
| CON-04 | Akses sistem bergantung pada ketersediaan perangkat dan jaringan internet. | Kondisi infrastruktur pengguna | Sistem perlu dirancang agar dapat digunakan melalui perangkat umum dan menangani gangguan koneksi dengan baik. |
| CON-05 | Data pribadi dan dokumen kegiatan mahasiswa harus dijaga kerahasiaannya. | Kebutuhan perlindungan data | Diperlukan autentikasi, otorisasi, dan pengaturan akses terhadap dokumen. |

Kendala tersebut menjadi pertimbangan dalam menentukan teknologi, struktur basis data, pengelolaan hak akses, serta rancangan antarmuka. Sistem harus dirancang dengan memperhatikan kebutuhan pengguna sekaligus menyesuaikan ketentuan yang berlaku di lingkungan universitas.

**Catatan:** Sumber kendala di atas merupakan identifikasi awal berdasarkan ruang lingkup sistem. Ketentuan universitas dan kondisi infrastruktur perlu dikonfirmasi melalui studi lapangan.

---

## 2.4 Concern Arsitektural

Concern arsitektural merupakan aspek-aspek penting yang harus diperhatikan dalam proses perancangan arsitektur perangkat lunak agar sistem dapat berjalan sesuai kebutuhan.

Pada Sistem Layanan KKN Tematik, concern arsitektural berkaitan dengan pengelolaan data, keamanan, integrasi antarmodul, penyimpanan dokumen, dan kemudahan pemeliharaan sistem.

| ID | Concern | Jenis | Catatan |
|---|---|---|---|
| CRN-01 | Keamanan data pengguna | Eksternal / kualitas | Sistem harus membatasi akses berdasarkan peran mahasiswa, dosen, dan admin. |
| CRN-02 | Integrasi antarmodul | Internal / struktur | Modul pendaftaran, penempatan desa, bimbingan, laporan, dan penilaian harus saling terhubung. |
| CRN-03 | Konsistensi basis data | Internal / data | Data mahasiswa, kelompok, desa, dosen, dan nilai harus tersimpan secara konsisten. |
| CRN-04 | Pengelolaan dokumen | Internal / operasional | Sistem harus menyediakan penyimpanan dan pengelolaan dokumen laporan kegiatan. |
| CRN-05 | Kemudahan pemeliharaan | Internal / maintainability | Struktur sistem harus modular agar perubahan pada satu bagian tidak mengganggu keseluruhan sistem. |

**Penjelasan Concern Arsitektural:**

1. **Keamanan data pengguna:** sistem perlu memastikan bahwa setiap pengguna hanya dapat melihat dan mengelola informasi sesuai dengan hak aksesnya.
2. **Integrasi antarmodul:** setiap modul harus saling terhubung agar proses KKN dapat berjalan secara berurutan dan tidak terjadi pemisahan data.
3. **Konsistensi basis data:** sistem harus menjaga agar informasi mahasiswa, desa, dosen pembimbing, laporan, dan nilai tetap sesuai.
4. **Pengelolaan dokumen:** sistem harus dapat menyimpan laporan kegiatan dan memudahkan dosen dalam melakukan pemeriksaan.
5. **Kemudahan pemeliharaan:** sistem sebaiknya dibangun menggunakan pembagian modul yang jelas sehingga pengembangan dan perbaikan dapat dilakukan dengan lebih mudah.

Concern tersebut menjadi dasar dalam menentukan struktur komponen, hubungan antarmodul, pengelolaan basis data, serta mekanisme keamanan pada tahap perancangan arsitektur berikutnya.

---

## 2.5 Daftar Driver Terpilih

Daftar driver terpilih merupakan kumpulan kebutuhan utama yang menjadi dasar dalam menentukan keputusan arsitektur sistem. Driver dipilih berdasarkan kebutuhan fungsional, atribut kualitas, kendala, dan concern yang telah diidentifikasi sebelumnya.

Dalam Sistem Layanan KKN Tematik, driver arsitektur diprioritaskan agar sistem mampu mendukung seluruh proses KKN mulai dari pendaftaran hingga penilaian.

| ID | Jenis | Ringkasan | Prioritas | Status |
|---|---|---|---|---|
| UC-01 | Fungsional | Sistem menyediakan fitur pendaftaran mahasiswa KKN. | Tinggi | Belum ditangani |
| UC-03 | Fungsional | Sistem mengelola penempatan mahasiswa ke desa tujuan. | Tinggi | Belum ditangani |
| UC-04 | Fungsional | Sistem menyediakan fitur bimbingan mahasiswa dengan dosen pembimbing. | Tinggi | Belum ditangani |
| UC-05 | Fungsional | Sistem menyediakan fitur pengumpulan dan pengelolaan laporan kegiatan. | Tinggi | Belum ditangani |
| UC-07 | Fungsional | Sistem menyediakan fitur penilaian mahasiswa oleh dosen. | Tinggi | Belum ditangani |
| QA-01 | Kualitas | Sistem memiliki waktu respons yang memadai ketika diakses pengguna. | Tinggi | Belum ditangani |
| QA-02 | Kualitas | Sistem menjaga keamanan data dan membatasi hak akses pengguna. | Tinggi | Belum ditangani |
| QA-03 | Kualitas | Sistem menjaga keandalan penyimpanan data dan dokumen. | Tinggi | Belum ditangani |
| QA-04 | Kualitas | Sistem memiliki antarmuka yang mudah digunakan. | Sedang | Belum ditangani |
| CON-01 | Kendala | Sistem harus mengikuti prosedur pelaksanaan KKN universitas. | Tinggi | Perlu validasi |
| CRN-02 | Concern | Seluruh modul sistem harus terintegrasi dengan baik. | Tinggi | Belum ditangani |
| CRN-03 | Concern | Sistem harus menjaga konsistensi data antarmodul. | Tinggi | Belum ditangani |

**Keterangan status:**

- **Belum ditangani** berarti driver sudah diidentifikasi, tetapi belum diwujudkan atau dievaluasi dalam rancangan arsitektur.
- **Perlu validasi** berarti kendala masih harus dikonfirmasi dengan pihak terkait.

Status pada tabel ini merupakan status awal sebelum proses iterasi ADD dilakukan. Status perlu diperbarui setelah setiap iterasi perancangan dan evaluasi.

---

## Kesimpulan BAB II

Berdasarkan hasil identifikasi kebutuhan fungsional, atribut kualitas, kendala, dan concern arsitektural, dapat disimpulkan bahwa Sistem Layanan KKN Tematik (Membangun Desa) membutuhkan rancangan arsitektur yang terintegrasi dan mampu mendukung seluruh proses pelaksanaan KKN.

Kebutuhan utama sistem meliputi pendaftaran mahasiswa, penempatan desa, bimbingan dosen, pengumpulan laporan kegiatan, dan penilaian. Selain itu, aspek keamanan, kinerja, keandalan, dan kemudahan penggunaan menjadi faktor penting yang harus diperhatikan.

Driver dengan prioritas tertinggi adalah keamanan sistem, keandalan penyimpanan data, kinerja sistem, serta integrasi antarmodul. Seluruh driver tersebut akan menjadi dasar dalam menentukan alternatif desain, pemilihan komponen, dan pengembangan arsitektur pada BAB III menggunakan metode Attribute-Driven Design (ADD) 3.0.
