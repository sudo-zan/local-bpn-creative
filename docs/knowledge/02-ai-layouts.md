# 02. Tata Letak AI: Pola Tata Letak, Kenapa Datar, dan Cara Memperbaikinya

## Definisi

AI Layouts adalah tata letak yang dihasilkan alat AI: susunan hero, section, grid, kartu, dan jarak antar elemen. Layout AI jarang rusak secara fatal, tetapi hampir selalu simetris, terpusat, dan berulang. Ia mengikuti pola yang paling aman, bukan pola yang paling sesuai dengan isi.

## Pola layout yang paling sering muncul

| Pola | Ciri teknisnya | Kenapa terasa AI |
|---|---|---|
| Hero terpusat | Teks, subjudul, dan dua tombol di tengah, latar gradien atau foto penuh dengan overlay | Susunan yang paling umum di internet, tidak menciptakan tegangan dengan visual pendukung |
| Grid tiga kolom | `grid-template-columns: repeat(3, 1fr)` untuk fitur, harga, dan testimoni | Setiap pertanyaan layout dijawab dengan tiga kolom, apa pun isinya |
| Kolom setara | `1fr 1fr`, `1fr 1fr 1fr` | Tidak ada fokus. Semua elemen berbobot sama, sehingga tidak ada yang paling penting |
| Urutan halaman baku | Hero, fitur, bukti sosial, harga, FAQ, footer | Urutan mengikuti mode statistik, bukan kebutuhan pengguna |
| Container yang sama | `max-w-7xl mx-auto` di semua section | Setiap situs terasa selebar yang sama, tanpa ritme |
| Jarak vertikal seragam | `py-20` atau `py-24` di semua section | Metronom. Section penting dan tidak penting bernapas sama |
| Segalanya di tengah | Judul, paragraf, dan tombol selalu terpusat | Tidak ada titik berat, tidak ada arah membaca |
| Grid kaku tanpa pelanggaran | Tidak ada elemen yang tumpang tindih, menjorok keluar, atau offset | Kehilangan dinamika yang menunjukkan keputusan manusia |
| Radius dan bayangan seragam | `rounded-2xl shadow-lg p-6` di hampir semua komponen | Hierarki visual dihapus, semua kotak terasa sama |
| `div` tanpa semantik | Hanya `div` dan `span`, tanpa `header`, `main`, `nav`, `section`, `article` | Struktur dokumen hilang untuk browser dan pembaca layar |
| Lebar piksel kaku | Sidebar `width: 300px`, kolom `min-width: 350px` | Berantakan pada tablet dan ponsel, karena tidak dihitung dari ruang yang tersedia |
| Posisi absolut berlebihan | Elemen ditempatkan dengan `position: absolute` dan koordinat tetap | Bekerja di pratinjau, rusak saat isi berubah |
| Box model salah | `width: 100%` ditambah padding tanpa `box-sizing: border-box` | Muncul scrollbar horizontal yang tidak disengaja |
| Media query generik | "Jadikan responsif" tanpa definisi per ukuran layar | Kolom ditumpuk atau disembunyikan dengan cara yang tidak diinginkan |
| Wrapper berlebih | Lapisan `div` tambahan yang tidak membawa arti | Hierarki komponen kabur, tombol bisa jatuh di luar kartu induknya |
| Border kiri berwarna | Garis aksen pada kartu dan kutipan | Tanda visual paling mudah dikenali sebagai output AI |

## Kenapa layout AI tidak punya hierarki

Layout yang baik membuat pembaca tahu apa yang paling penting hanya dari struktur. Layout AI menghindari keputusan itu. Ia memakai kolom setara, jarak seragam, dan kartu identik, sehingga mata tidak punya alasan untuk berhenti di satu tempat. Tiga kartu identik bahkan lebih buruk: mata membaca kartu pertama, memastikan kedua dan ketiga sama bentuknya, lalu berhenti memproses. Fitur kedua dan ketiga menjadi tidak terlihat secara fungsional.

## Perbaikan yang terbukti, dengan contoh

### 1. Pecah simetri dengan pembagian tidak setara

Gunakan `2fr 1fr`, `3fr 2fr`, atau `60/40`. Satu elemen utama mengambil ruang, sisanya menjadi pendukung. Contoh hero asimetris: konten di kolom kedua, bukan di tengah halaman, dan visual memble dari kolom isi ke tepi.

### 2. Satu primitif layout, diulang dengan konsisten

Pilih satu struktur kuat, misalnya grid editorial, split asimetris, atau tabel hairline, lalu ulangi sampai menjadi tanda visual situs. Jangan mencampur tujuh pola berbeda dalam satu halaman.

### 3. Variasikan ritme jarak

Jangan memakai padding vertikal yang sama di semua section. Section penutup boleh lebih longgar, section daftar boleh lebih rapat. Skala ruang harus punya ritme, bukan metronom.

### 4. Pecahkan container untuk section tertentu

Kadang konten perlu lebih sempit dari container utama, kadang perlu full-bleed. Gunakan lebar yang bervariasi dengan sengaja. Jangan membiarkan satu `max-w-7xl` mengatur seluruh halaman.

### 5. Beri hierarki struktural, bukan dekoratif

Fitur utama dapat mengambil `col-span-3` dengan panel berbeda, sementara dua fitur lain berbagi kolom samping yang lebih ramping. Hierarki dibaca sebelum satu kata pun dibaca. Jika fitur memang setara, gunakan daftar atau tabel teks yang jujur, bukan tiga kartu dengan ikon.

### 6. Gunakan grid yang dapat dibaca dan fleksibel

`grid-template-areas` membuat susunan mudah dipahami dan diubah. `subgrid` menyelaraskan isi kartu bertingkat pada grid induk, sehingga elemen dalam kartu tidak melompat. Container queries membuat komponen merespons ukuran wadahnya, bukan hanya viewport, dan lebih sulit terlihat seperti hasil default.

### 7. Buat radius dan bayangan satu bahasa

Pilih satu pendekatan radius (tajam, lunak, atau bulat) dan terapkan dengan sengaja. Radius dalam sama dengan radius luar dikurangi padding. Untuk banyak merek, border dan kontras warna lebih jelas daripada bayangan lembut yang tidak berarah.

### 8. Tulis responsif secara spesifik

Jangan hanya meminta "responsif". Tulis: pada layar di bawah 768px, tumpuk dua kolom secara vertikal dengan gambar di atas dan teks di bawah. Spesifikasi per ukuran mencegah media query generik.

### 9. Lindungi hierarki komponen

Aturan sederhana yang mencegah banyak kerusakan: tombol hanya di dalam formulir atau kartu, item navigasi hanya di dalam wadah navigasi, kartu memuat header, isi, dan footer. Jika hierarki komponen dikodekan sebagai aturan, output AI lebih mudah divalidasi.

### 10. Gunakan semantik HTML

`header`, `nav`, `main`, `section`, dan `article` memberi struktur gratis kepada browser dan teknologi bantu. Jangan menulis halaman hanya dengan `div`.

## Penerapan ke Local BPN Creative

- Portofolio tidak boleh menjadi grid tiga kartu identik. Tampilkan foto produk nyata (lanyard, tumbler, jersey, kartu e-toll) dengan nama klien dan jumlah unit, misalnya 200 bendera, 400 kartu, 4000 kartu. Satu proyek utama besar, sisanya pendukung.
- Katalog produk (ID card PVC, lanyard, tumbler, lunch box, apparel, agenda, plakat) lebih cocok sebagai daftar atau tabel spesifikasi yang dapat difilter daripada kartu ikon. Spesifikasi seperti material, ukuran, dan teknik cetak adalah isi, bukan hiasan.
- Proses pemesanan memang punya urutan nyata: konsultasi, penawaran harga, konfirmasi desain dan DP, produksi, pelunasan dan pengiriman. Penomoran 01 sampai 05 di sini dibenarkan karena urutannya benar-benar berurutan.
- Layanan (cetak digital dan sablon, kustomisasi produk, prototipe, paket bundling event) sebaiknya tidak dipaksakan menjadi empat kartu yang sama persis. Beri satu layanan utama ruang lebih besar, atau susun sebagai daftar editorial dengan pembatas hairline.
- Jarak dan lebar section harus bervariasi agar halaman tidak terasa seperti satu template yang digulir.

## Daftar periksa layout

- [ ] Apakah ada satu elemen utama yang jelas di setiap section?
- [ ] Apakah ada kolom setara yang sebenarnya perlu dibedakan bobotnya?
- [ ] Apakah semua section memakai padding vertikal yang sama? Jika ya, variasi-kan.
- [ ] Apakah semua section memakai container yang sama? Jika ya, pecahkan setidaknya satu.
- [ ] Apakah ada tiga kartu identik berturut-turut? Jika ya, ubah strukturnya.
- [ ] Apakah ada `position: absolute` yang tidak perlu atau lebar piksel kaku?
- [ ] Apakah hierarki HTML semantik sudah dipakai?
- [ ] Apakah halaman sudah diperiksa pada lebar di antara 600px dan 900px, bukan hanya desktop dan ponsel?

## Sumber

- DEV Community, "How to fix the 'AI-generated' look in your frontend", https://dev.to/alanwest/how-to-fix-the-ai-generated-look-in-your-frontend-1ahh
- Sailop, "AI Slop Encyclopedia: Every Pattern, Every Fix, Every Tool", https://www.sailop.com/blog/ai-slop-encyclopedia
- Sailop, "The Card Grid Problem: Why Three Identical Cards Get Skipped", https://sailop.com/blog/card-grid-problem-why-3-identical-cards-kill-conversion
- DEV Community, "Reviewing and Debugging AI-Generated UI Layouts: Detecting Inconsistent Component Hierarchies", https://dev.to/mspk97/reviewing-and-debugging-ai-generated-ui-layouts-detecting-inconsistent-component-hierarchies-18fo
- Vibe Coder Blog, "Debugging CSS When Your Layout Does Not Look Right at All", https://blog.vibecoder.me/debugging-css-layout-doesnt-look-right
- Developers Digest, "AI Design Slop: 16 Patterns That Mark a Site as Vibe-Coded", https://www.developersdigest.tech/blog/ai-design-slop-and-how-to-spot-it
