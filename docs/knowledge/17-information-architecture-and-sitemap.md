# 17. Arsitektur Informasi dan Sitemap: Detail untuk LBC

## Prinsipnya

Arsitektur informasi adalah model di bawahnya: kelompok, hierarki, hubungan, dan label. Sitemap adalah diagram dari model itu. Navigasi adalah antarmuka yang mengungkapkannya: menu, breadcrumb, footer, tautan terkait, dan filter. Halaman yang terkubur lima klik dalam, atau tidak tertaut dari mana pun, sulit ditemukan crawler dan sulit dicapai pelanggan.

Navigasi primer adalah ruang yang langka. Cadangkan untuk hal yang penting bagi audiens terluas, lima sampai enam label, tujuh sebagai maksimum. Setiap item tambahan membuat item lain lebih sulit dipindai. Konten sekunder masuk ke footer, navigasi utilitas, atau tautan dalam halaman.

## Struktur yang diusulkan

Navigasi primer, maksimum enam item, dalam urutan ini:

1. Beranda
2. Layanan
3. Produk
4. Portofolio
5. Cara Pemesanan
6. Kontak

Navigasi utilitas, selalu terlihat di header: telepon dan WhatsApp 0813-5084-1828, email, dan pemindah bahasa `id | en`. Jangan sembunyikan nomor telepon di balik menu.

Struktur section, maksimum tiga tingkat, dan konten penting dalam dua sampai tiga klik dari titik masuk apa pun:

### Beranda
Satu halaman. Hero, bukti, ringkasan layanan, sorotan portofolio, ringkasan proses, dan ajakan bertindak yang spesifik. Halaman ini harus berdiri sendiri untuk pengunjung yang datang dari pencarian.

### Layanan
Halaman induk yang meringkas keempat layanan, ditambah satu halaman anak per layanan:
- Cetak digital dan sablon
- Kustomisasi produk
- Layanan prototipe
- Paket bundling untuk event

Setiap halaman layanan menyatakan apa yang dilakukan, untuk siapa, apa yang didapat pengunjung, dan ke mana harus pergi berikutnya. Induk dropdown harus bisa diklik, karena halaman landing melayani orang yang masih menjelajah.

### Produk
Halaman induk dengan filter menurut kategori dan material, ditambah satu halaman anak per kategori:
- ID card PVC dan e-toll
- Lanyard custom
- Tumbler dan gelas
- Card holder
- Lunch box custom
- Apparel dan workwear
- Souvenir set dan gift box
- Tote bag dan spunbond
- Agenda dan kalender
- Plakat, akrilik, dan payung

Setiap halaman produk menunjukkan foto nyata, material, ukuran, teknik cetak, dan jalur konsultasi. Satu halaman, satu topik, satu URL. Jangan biarkan produk yang sama hidup di dua jalur.

### Portofolio
Halaman induk ditambah satu halaman per proyek klien tempat pekerjaan layak mendapatkannya. Setiap halaman proyek membawa foto, nama klien, jumlah unit, dan teknik. Izin penggunaan logo dan foto klien harus dikonfirmasi sebelum dipublikasikan, lihat `05-ai-imagery.md`.

### Cara Pemesanan
Satu halaman sekuensial untuk lima langkah: konsultasi kebutuhan, penawaran harga, konfirmasi desain dan DP, proses produksi, pelunasan dan pengiriman. Ini satu-satunya struktur sekuensial di situs, karena urutannya penting.

### Kontak
Alamat, telepon, WhatsApp, email, Instagram, formulir konsultasi dari `09-ai-forms-and-conversion.md`, dan tautan pemberitahuan privasi dari `20-privacy-uu-pdp-and-forms.md`.

Footer: peta lengkap, halaman legal (pemberitahuan privasi), dan tautan sosial. Footer adalah jaring pengaman untuk semua yang tidak ada di navigasi primer.

## Struktur bahasa

Gunakan halaman khusus untuk setiap bahasa, `/id/` dan `/en/`, bukan terjemahan otomatis browser. Hubungkan yang setara dengan `hreflang`, termasuk `x-default` yang menunjuk ke versi Bahasa Indonesia. Jaga nama, alamat, jam, dan deskripsi layanan tetap konsisten lintas kedua versi, dan gunakan `lang="id"` serta `lang="en"` dengan benar, lihat `11-local-search-and-structured-data.md`.

## Label: kata pengguna, bentuk paralel

- Gunakan kata yang benar-benar dikatakan pengunjung. Jika pelanggan bilang "penawaran harga", jangan beri label halaman "Proposal". Jika mereka bilang "lanyard", biarkan "lanyard".
- Satu label per konsep. Jangan sebut tindakan yang sama "Minta Penawaran", "Dapatkan Kuotasi", dan "Ajukan Permintaan" di tiga halaman berbeda.
- Jaga label primer satu sampai tiga kata, dalam bentuk paralel. Kata benda mengalahkan slogan: "Produk", bukan "Apa yang Kami Buat".
- Hindari label penangkap semua seperti "Lainnya" atau "Berbagai". Jika kategori tidak dapat dinamai secara spesifik, kategori itu belum siap.
- Menu ponsel harus identik urutan dan kataannya dengan desktop. Label berbeda di perangkat berbeda menghancurkan kemampuan belajar.
- Sorot section saat ini, gunakan breadcrumb pada halaman dalam, dan jaga target sentuh cukup besar, setidaknya sekitar 44px.

## Pintu depan

Asumsikan setidaknya setengah pengunjung tiba di halaman selain beranda. Setiap halaman internal harus mengorientasikan pembaca dengan sendirinya: halaman apa ini, untuk siapa, dan ke mana harus pergi berikutnya. Halaman layanan yang hanya masuk akal setelah membaca beranda adalah pintu depan yang gagal.

## Rencana pengujian, kecil dan nyata

1. Inventaris. Catat setiap halaman saat ini, halaman yang direncanakan, URL, pemilik, dan tindakan yang disarankan: simpan, revisi, gabung, pindah, atau hapus. Company profile 18 halaman adalah sumber inventaris isi, bukan halaman untuk direproduksi.
2. Card sorting. Pilih 30 sampai 50 item isi dalam bahasa polos, rekrut 12 sampai 15 peserta yang menyerupai pembeli korporat dan penyelenggara event, lalu minta mereka mengelompokkan item dan menamai setiap kelompok dengan kata-kata mereka sendiri. Gunakan label mereka, bukan jargon internal.
3. Draf hierarki dari card sort, lalu validasi dengan tree testing. Tampilkan hierarki teks saja dan berikan tugas realistis, misalnya "Temukan berapa lanyard yang bisa dipesan dan bagaimana meminta sampel". Ukur tingkat keberhasilan, ketepatan, klik pertama, dan waktu. Selidiki jalur pertama yang dipilih, penelusuran kembali, dan keragu-raguan, bukan hanya tingkat keberhasilan utama.
4. Tinjau kueri pencarian internal setiap bulan. Pencarian tanpa hasil adalah umpan balik label gratis. Perhatikan halaman dengan entri tinggi dan keluar tinggi: itu jalan buntu yang membutuhkan tautan kontekstual.

## Tata kelola

Arsitektur membusuk ketika setiap inisiatif baru menambah item tingkat atas. Tentukan siapa yang dapat mengubah navigasi primer, membuat tipe konten, menambah taksonomi, dan menyetujui label. Ketika layanan baru melintasi beberapa topik, ungkapkan dalam beberapa konteks yang dapat ditemukan dengan satu catatan otoritatif, bukan beberapa salinan yang drift.

## Daftar periksa

- [ ] Maksimum enam item primer, urutan dan kataannya konsisten
- [ ] Telepon dan WhatsApp terlihat di header pada semua ukuran layar
- [ ] Maksimum tiga tingkat, halaman kunci dalam dua sampai tiga klik
- [ ] Satu halaman, satu topik, satu URL
- [ ] Setiap halaman internal berdiri sendiri dengan langkah berikutnya
- [ ] Menu ponsel identik dengan desktop
- [ ] Card sort dan tree test dilakukan dengan pembeli nyata sebelum peluncuran
- [ ] XML sitemap dikirim ke Search Console, HTML sitemap di footer

## Sumber

- Yale, "Site Mapping and Information Architecture", https://usability.yale.edu/ux/plan/establish-structure-findability/site-mapping-and-information-architecture
- Wandr, "Website Information Architecture: A Practical Guide", https://www.wandr.studio/blog/website-information-architecture
- MyTek Rescue, "Website Information Architecture: A Small Business Guide", https://mytekrescue.com/website-information-architecture/
- Emote Digital, "Website Information Architecture: Sitemap and Navigation", https://www.emotedigital.com.au/digital-agency-blog/website-information-architecture-sitemap-navigation/
- Michigan State University, "Information Architecture", https://dxstudio.msu.edu/experience-design/ia-navigation
- Top UX Design Agencies, "Information Architecture in UX: The Complete Guide (2027)", https://www.topuxdesignagencies.com/blog/information-architecture/
- GetPurlize, "What Is Information Architecture in Web Design?", https://www.getpurlize.com/what-is-information-architecture-in-web-design-a-beginners-guide-to-structuring-site-content/
- Astute, "Best Practices For User-Friendly Website Navigation", https://astute.co/user-friendly-website-navigation-best-practices-for-better-ux/
