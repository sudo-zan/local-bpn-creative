# 01. Desain AI: Apa Itu, Kenapa Terlihat Generik, dan Polanya

## Definisi

AI Design adalah desain antarmuka atau halaman yang dihasilkan atau dibantu alat kecerdasan buatan, misalnya generator landing page, asisten kode, atau alat desain berbasis model bahasa. Hasilnya sering benar secara teknis: tata letak rapi, tombol bisa diklik, warna tidak bertabrakan. Masalahnya bukan pada kesalahan teknis, melainkan pada ketiadaan sudut pandang. Semua pilihan terlihat aman, rata, dan tidak spesifik untuk bisnis tertentu.

Istilah yang dipakai komunitas untuk kondisi ini adalah "AI slop": desain yang secara statistik paling umum, sehingga tidak terasa dibuat untuk siapa pun.

## Kenapa hasil AI cenderung konvergen

### 1. Model memprediksi jawaban yang paling mungkin

Model bahasa bekerja dengan memilih token berikutnya yang paling mungkin berdasarkan data pelatihan. Untuk pertanyaan desain yang terbuka seperti "buatkan landing page modern", jawaban yang paling mungkin adalah rata-rata dari ribuan landing page yang pernah dilihat model. Adjektif seperti modern, bersih, profesional, dan minimal tidak menunjuk ke gaya tertentu, karena hampir semua gaya mengklaim kata yang sama. Akibatnya model kembali ke default.

### 2. Data pelatihannya sempit

Banyak sumber menyebut korpus yang sama: contoh dokumentasi Tailwind, komponen shadcn/ui, template populer di Vercel, dan halaman startup tahap awal sekitar 2022 sampai 2024. Karena sumbernya sempit, outputnya juga sempit. Ungu ke biru, Inter, dan kartu fitur tiga kolom muncul bukan karena itu selalu paling cocok, tetapi karena itu yang paling sering muncul di data.

### 3. Penilaian manusia cenderung memilih yang aman

Penilai manusia biasanya menilai desain yang aman lebih tinggi daripada desain yang menarik tetapi berisiko. Setelah banyak putaran umpan balik, model belajar mengoptimalkan untuk keamanan. Hasilnya adalah median, bukan ciri khas.

### 4. Brief yang kosong menyerahkan keputusan ke default

Satu prompt yang meminta tiga pekerjaan sekaligus, yaitu memilih gaya, mengeksplorasi ide, dan membangun halaman, membuat semua keputusan terbuka jatuh ke default. Brief yang baik memisahkan pekerjaan itu: tulis brief desain dulu, pilih satu arah, lalu baru bangun.

## Pola visual yang paling sering muncul

| Pola | Bentuknya | Kenapa terasa AI |
|---|---|---|
| Hero terpusat dengan gradien ungu ke biru | Judul besar di tengah, subjudul, dua tombol, latar gradien | Ini adalah urutan dan palet yang paling umum di data pelatihan, bukan hasil keputusan merek |
| Kartu fitur tiga kolom | Ikon di lingkaran atau kotak tinted, judul, paragraf pendek, tiga kali identik | Mengisi ruang tanpa mengatakan apa pun yang spesifik tentang produk |
| Ikon di dalam wadah | Ikon selalu dibungkus lingkaran, kotak, atau badge | Hiasan untuk terlihat "designed", padahal tidak membawa informasi |
| Garis aksen di sisi kiri | Border kiri berwarna pada kartu, kutipan, dan callout | Tanda paling mudah dikenali, dan muncul di hampir semua output |
| Radius dan bayangan yang sama di mana-mana | Misalnya `rounded-2xl` dan `shadow-lg` untuk semua elemen | Menghapus perbedaan hierarki antar elemen |
| Glassmorphism berlebihan | Blur latar berlapis di banyak permukaan | Efek yang dulu trendi, kini menjadi tanda default |
| Blur, glow, dan gradien di mana-mana | Tombol gradien, teks gradien, bayangan berwarna | Warna dipakai sebagai dekorasi, bukan sebagai sinyal fungsi |
| Stok foto dan ilustrasi abstrak | Orang di kantor terang, blob 3D melayang | Tidak berhubungan dengan produk atau tempat usaha yang nyata |

## Pola konten dan copy

- Headline samar: "Bangun masa depan", "Platform all-in-one", "Skala tanpa batas". Tidak ada klaim spesifik.
- Urutan halaman yang sama: hero, fitur, bukti sosial, harga tiga tingkat, banner ajakan, footer. Urutan ini adalah mode statistik, bukan kebutuhan pengguna.
- Tombol generik: "Mulai", "Pelajari selengkapnya", "Coba gratis", "Daftar sekarang". Tidak menjelaskan hasil yang diterima pengguna.
- Kata buzzword tanpa bukti: mulus, canggih, inovatif, mutakhir, tanpa angka, nama klien, atau spesifikasi.
- Label nomor 01, 02, 03 pada konten yang sebenarnya bukan urutan. Penomoran hanya dibenarkan untuk proses nyata.
- Baris statistik dan badge "baru" atau "live" yang bergerak tanpa makna.

## Pola warna dan token

- Palet default Tailwind: netral abu (slate, gray, zinc) ditambah satu aksen biru, indigo, atau violet.
- Gradien ungu ke fuchsia untuk teks, tombol, dan latar.
- Mode gelap permanen dengan teks abu sedang yang kontrasnya sering tidak lulus WCAG AA.
- Warna dinamai dari angka alat (`indigo-600`) alih-alih dari peran (`--color-aksen-utama`). Palet seperti ini tidak membawa identitas merek.

## Apa yang tidak salah dengan AI

AI berguna sebagai asisten, bukan sebagai pengganti art direction. Kegunaan yang sah:

- Membuat kerangka awal dan draf pertama untuk kemudian dikritik manusia.
- Menghasilkan beberapa arah berbeda dalam satu brief yang ketat, lalu manusia memilih satu.
- Memperluas set karakter font dari inti yang sudah dirancang manusia.
- Mendeteksi inkonsistensi: lebar batang huruf, jarak antar huruf, dan glyph yang keluar dari sistem.
- Memeriksa aksesibilitas dasar, kontras, dan hierarki setelah desain dibuat.

Batasnya: model tidak punya selera internal untuk sebuah merek. Di antara instruksi, ia akan kembali ke rata-rata. Karena itu arah harus ditulis sebagai aturan yang bisa diterapkan, bukan sebagai kata sifat. Contoh aturan yang bisa diterapkan: palet heksadesimal bernama, satu font display, satu font isi, skala ruang, radius satu bahasa, dan satu primitif layout.

## Aturan untuk Local BPN Creative

1. Jangan meminta "modern" atau "premium". Minta nilai yang spesifik dan larangan yang jelas.
2. Larangan default: gradien ungu ke biru, Inter untuk semua, hero terpusat dengan dua tombol, grid tiga kartu identik, glassmorphism, border kiri berwarna, ikon di dalam lingkaran tinted.
3. Satu primitif layout kuat yang diulang sampai menjadi tanda visual, bukan tujuh pola berbeda dalam satu halaman.
4. Foto dan spesifikasi produk nyata lebih penting daripada ilustrasi abstrak. Bukti seperti jumlah unit, material, dan nama klien lebih kuat daripada kata sifat.
5. Simpan aturan ini sebagai file yang dibaca alat bantu setiap kali bekerja, bukan hanya sekali di prompt.

## Sumber

- Curio, "Why AI-Generated Design All Looks the Same (AI Slop)", https://designbycurio.com/learn/why-ai-design-looks-generic
- Clevyr, "Why AI Design All Looks the Same (and How to Fix It)", https://clevyr.com/blog/post/why-ai-design-looks-the-same
- Rottoways, "Why do all AI websites look the same? 8 tells and the fix", https://rottoways.com/blog/ai-generated-website-looks-generic
- Developers Digest, "AI Design Slop: 16 Patterns That Mark a Site as Vibe-Coded", https://www.developersdigest.tech/blog/ai-design-slop-and-how-to-spot-it
- Superdesign, "Why AI Design Looks Generic (2026)", https://superdesign.dev/blog/why-ai-design-looks-generic
- medjiz, "Why AI Designs All Look the Same (and How to Fix It in 2026)", https://medjiz.com/ai-design-looks-generic-fix/
- GitHub, "anti-ai-design", https://github.com/verma-sankalp/anti-ai-design
- 925 Studios, "AI Slop Web Design: Complete Guide to Spotting and Fixing Generic Websites (2026)", https://www.925studios.co/blog/ai-slop-web-design-guide
