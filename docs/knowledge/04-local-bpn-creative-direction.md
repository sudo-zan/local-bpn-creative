# 04. Arah untuk Local BPN Creative: Penerapan Riset ke Website

## Fakta dari company profile

Sumber: `local-bpn-creative.pdf`, 18 halaman, dibuat dengan Canva, penulis Muhammad Khairil Abidin.

- Nama: Local BPN Creative. Tagline: Be Creative & Infinity Idea.
- Berdiri sejak 2024, berbasis di Balikpapan, Kalimantan Timur. Alamat: Jl. Bukti Cinta Damai VI, Kel. Damai, Kec. Balikpapan Kota.
- Bidang: corporate merchandise, souvenir, apparel custom, dan percetakan custom, untuk perusahaan, instansi pemerintah, komunitas, dan penyelenggara acara.
- Layanan inti: cetak digital dan sablon, kustomisasi produk, layanan prototipe, dan paket bundling untuk event.
- Keunggulan yang diklaim: kualitas produk, fleksibilitas anggaran, layanan personal, pengalaman pesanan skala besar, dan kedekatan sebagai mitra lokal.
- Katalog: ID card PVC dan e-toll, lanyard, tumbler dan gelas, card holder, lunch box, apparel dan workwear, souvenir set dan gift box, totebag dan spunbond, agenda dan kalender, plakat akrilik dan payung.
- Portofolio yang didokumentasikan: Bank Mandiri, Pertamina Hulu Mahakam, Pertamina Patra Niaga RU V, Halliburton, Barokah Perkasa Group, Pegadaian, dan KKB BCA, dengan jumlah unit yang spesifik, misalnya 60 lanyard, 200 bendera, 400 kartu, dan 4000 kartu.
- Proses pemesanan: konsultasi kebutuhan, penawaran harga, konfirmasi desain dan DP, proses produksi, pelunasan dan pengiriman.
- Kontak: localbpncreative@gmail.com, Instagram @localbpncreative, telepon dan WhatsApp 0813-5084-1828.

## Posisi yang disarankan

Local BPN Creative adalah bengkel cetak dan merchandise lokal yang melayani klien korporat dan industri di Kalimantan Timur. Website harus terasa sebagai mitra produksi yang serius dan bisa dipercaya, bukan sebagai galeri template. Bukti terkuatnya adalah spesifikasi produk, jumlah unit nyata, nama klien, dan proses yang jelas. Itulah yang membuat halaman terasa spesifik, bukan generik.

## Bahasa: id utama, en kedua

1. Bahasa Indonesia adalah bahasa utama. Semua headline, label navigasi, tombol, dan penjelasan ditulis dulu dalam Bahasa Indonesia.
2. Bahasa Inggris adalah bahasa kedua. Gunakan penanda `id | en` di antarmuka, dengan `lang="id"` sebagai default dan `lang="en"` untuk halaman atau segmen Inggris.
3. Terjemahan harus setara secara makna, bukan kata per kata. Istilah produk seperti lanyard, tumbler, dan gift box dapat dipertahankan dalam Bahasa Inggris, tetapi penjelasan dan ajakan ditulis ulang secara alami.
4. Angka dan satuan ditulis konsisten. Gunakan format yang sesuai dengan bahasa aktif, dan jangan mencampur gaya penulisan angka di dalam satu halaman.
5. Tanggal, alamat, dan kontak tetap sama di kedua bahasa. Alamat Balikpapan dan nomor telepon tidak diterjemahkan.

## Larangan: tidak ada em dash

Website, copy, dan dokumen desain tidak memakai tanda hubung panjang. Gunakan tanda hubung pendek, koma, titik dua, atau kalimat baru. Alasan praktisnya: tanda hubung panjang adalah salah satu tanda penulisan hasil AI yang paling mudah dikenali, dan aturan ini membuat pemeriksaan menjadi sederhana, yaitu mencari karakter tersebut dan memastikan tidak ada yang lolos.

Aturan ini juga berlaku pada prompt dan brief yang ditulis untuk alat bantu. Jika brief berisi tanda hubung panjang, betulkan sebelum dikirim.

## Arah visual yang disarankan

Arah yang direkomendasikan: editorial industri lokal. Paduan dari bahasa bengkel cetak dan presentasi korporat: garis hairline yang jelas, foto produk nyata, spesifikasi tertulis, dan tipografi yang tegas. Ini berbeda dari default AI karena identitasnya berasal dari pekerjaan nyata, bukan dari gradien.

Prinsip:

- Satu primitif layout yang diulang. Grid editorial dengan kolom tidak setara adalah kandidat awal yang kuat, karena cocok untuk portofolio dan katalog.
- Warna dari peran, bukan dari default. Bangun token bernama, misalnya warna permukaan, tinta, dan satu aksen, dengan nilai heksadesimal yang dipilih manusia. Larang gradien ungu ke biru dan palet default Tailwind sebagai titik awal.
- Foto produk nyata lebih penting daripada ilustrasi. Setiap portofolio memuat foto, nama klien, dan jumlah unit.
- Spesifikasi adalah konten. Material, ukuran, dan teknik cetak ditulis di halaman, bukan hanya di PDF.
- Tidak ada glassmorphism, tidak ada ikon emoji di navigasi, tidak ada kartu tiga identik, tidak ada hero terpusat dengan dua tombol.

## Tipografi yang disarankan

Lihat `03-ai-typography.md` untuk detailnya. Ringkasnya: dua font yang dipasangkan dengan sengaja, satu display berkarakter dan satu isi yang tenang, skala yang tegas, dan bobot yang dipilih per ukuran. Hindari Inter untuk semua hal dan hindari kata serif miring sebagai aksen di headline. Plus Jakarta Sans boleh diuji sebagai kandidat karena asal dan lisensinya jelas, tetapi hanya jika pasangan dan skalanya dibedakan dari default.

## Tata letak yang disarankan

Lihat `02-ai-layouts.md` untuk detailnya. Ringkasnya: pecah simetri dengan pembagian tidak setara, variasikan ritme jarak, pecahkan container untuk section tertentu, dan gunakan struktur semantik. Proses pemesanan boleh dinomori karena urutannya nyata. Katalog sebaiknya berupa daftar atau tabel spesifikasi yang dapat difilter, bukan grid kartu ikon.

## Struktur halaman yang disarankan

Urutan berikut mengikuti kebutuhan pengguna, bukan template baku:

1. Hero yang spesifik: siapa yang dilayani, di kota mana, dan bukti satu angka atau satu klien. Bukan hero terpusat dengan gradien.
2. Bukti nyata: potongan portofolio dengan nama klien dan jumlah unit.
3. Layanan: cetak digital dan sablon, kustomisasi, prototipe, bundling event.
4. Katalog produk dengan spesifikasi.
5. Proses pemesanan lima langkah.
6. Keunggulan dan jangkauan lokal di Kalimantan Timur.
7. Ajakan bertindak yang spesifik: konsultasi kebutuhan, permintaan penawaran, atau WhatsApp, dengan hasil yang jelas bagi pengunjung.
8. Kontak: alamat, telepon, WhatsApp, email, dan Instagram.

## Brief yang aman untuk alat bantu

Setiap brief harus memuat, dalam satu blok yang disalin setiap kali:

- Audiens dan perasaan yang diinginkan dalam tiga detik.
- Anti-referensi: tidak ada gradien ungu ke biru, tidak ada Inter untuk semua, tidak ada grid tiga kartu identik, tidak ada glassmorphism, tidak ada border kiri berwarna, tidak ada em dash.
- Referensi nyata: dua atau tiga sumber yang konkret, misalnya tanda jalan Swiss, situs Aesop, atau sampul kaset Jepang tahun 1970-an, disertai tangkapan layar jika alat menerima gambar.
- Token, bukan kata sifat: font, heksadesimal warna, radius, dan skala ruang.
- Satu aturan layout dan satu gerakan berani: misalnya grid asimetris 60/40 dengan headline besar yang menjorok ke tepi kiri, sisanya tenang.
- Copy nyata dalam Bahasa Indonesia. Jangan meminta lorem ipsum.
- Permintaan tiga arah yang berbeda dalam satu kalimat masing-masing sebelum membangun. Bangun hanya pemenang.

## Daftar periksa audit sebelum halaman dianggap selesai

- [ ] Tidak ada karakter em dash di seluruh halaman, termasuk copy dan atribut.
- [ ] Bahasa default adalah Bahasa Indonesia, dan penanda `id | en` bekerja.
- [ ] Tidak ada gradien ungu ke biru sebagai latar, tombol, atau teks.
- [ ] Tidak ada Inter untuk semua hal. Headline dan isi memakai font yang berbeda atau bobot yang sengaja dibedakan.
- [ ] Tidak ada grid tiga kartu identik berturut-turut.
- [ ] Tidak ada border kiri berwarna sebagai aksen.
- [ ] Tidak ada ikon di dalam lingkaran atau kotak tinted sebagai pengisi.
- [ ] Tidak ada glassmorphism atau blur berlapis.
- [ ] Hero tidak terpusat dengan dua tombol generik.
- [ ] Setiap section punya satu elemen utama yang jelas.
- [ ] Jarak vertikal dan lebar section tidak semuanya sama.
- [ ] Headline menyebutkan sesuatu yang spesifik tentang Local BPN Creative, bukan kata sifat kosong.
- [ ] Tombol menjelaskan hasil, misalnya konsultasi kebutuhan atau permintaan penawaran, bukan "Mulai" atau "Pelajari selengkapnya".
- [ ] Portofolio memuat foto nyata, nama klien, dan jumlah unit.
- [ ] Katalog memuat spesifikasi: material, ukuran, dan teknik cetak.
- [ ] Kontras teks memenuhi WCAG AA.
- [ ] HTML semantik dipakai: `header`, `nav`, `main`, `section`, `article`.
- [ ] Halaman diperiksa pada lebar antara 600px dan 900px.
- [ ] Penomoran hanya dipakai untuk proses yang benar-benar berurutan.
- [ ] Tidak ada kata serif miring sebagai aksen di headline.

## Keputusan yang masih perlu diambil

1. Font display dan font isi final, beserta lisensinya. Kandidat diuji dengan copy nyata dalam Bahasa Indonesia.
2. Palet final: nilai heksadesimal, peran, dan satu aksen. Jangan mulai dari default Tailwind.
3. Satu primitif layout final dan satu gerakan berani untuk hero.
4. Izin dan kualitas foto portofolio dari company profile sebelum dipakai di website.
5. Apakah halaman Bahasa Inggris diterjemahkan penuh atau hanya untuk bagian tertentu. Rekomendasi awal: terjemahkan penuh untuk bagian yang berhubungan dengan konversi, yaitu hero, layanan, dan kontak.

## Sumber

Fakta perusahaan dari `local-bpn-creative.pdf` di repositori ini. Pola dan perbaikan desain dari dokumen riset yang sama di folder ini: `01-ai-design.md`, `02-ai-layouts.md`, dan `03-ai-typography.md`.
