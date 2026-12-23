# 13. Sistem Grid Editorial: Bahasa Tata Letak yang Detail untuk LBC

## Mengapa grid, dan mengapa editorial

`02-ai-layouts.md` menjelaskan mengapa tata letak AI itu datar. File ini mendefinisikan alternatifnya sebagai sistem, bukan suasana: grid kolom, grid modular baris, dan ritme jarak yang diturunkan dari leading teks isi. Asimetri kemudian terbaca sebagai niat, karena struktur di bawahnya ketat. Headline yang menjorok melewati kolom mengejutkan hanya karena marginnya layak didapat.

## Tiga sistem

| Sistem | Yang dikontrol | Keputusan untuk LBC |
|---|---|---|
| Grid kolom | Struktur horizontal: kolom dan gutter | 12 kolom di desktop, 6 di tablet, 4 di ponsel |
| Grid modular | Baris digabung dengan kolom menjadi sel | Tinggi baris adalah kelipatan satuan jarak, bukan nilai piksel sembarangan |
| Ritme baseline | Penyelarasan vertikal teks | Skala jarak digital pada dasar 4 atau 8px: 4, 8, 16, 24, 32, 48, 64. Grid baseline cetak yang ketat pecah dengan isi dinamis, jadi teks dikunci ke skala jarak dan gambar disejajarkan ke kolom dan flowline |

## Angkanya

- Dua belas kolom mendominasi desain web karena 12 habis dibagi dua, tiga, empat, dan enam. Satu grid melayani feature spread dan halaman direktori sekaligus.
- Gutter: satu nilai untuk semua, 16 sampai 24px pada lebar desktop. Konsistensi lebih penting daripada nilai pastinya. Satu gutter menjaga halaman terbaca sebagai satu ritme, bukan tempelan.
- Ukuran isi: 45 sampai 75 karakter per baris untuk bacaan yang nyaman. Satu kolom sempit terlalu rapat, paragraf selebar layar terlalu longgar. Teks isi membentang dua atau tiga kolom pada grid 12 kolom.
- Container: kolom fluida dengan lebar maksimum container. Ini menjaga fleksibilitas proporsional grid fluida dengan batas keterbacaan grid tetap.
- Margin: margin luar mendefinisikan pita isi. Di ponsel, biarkan sebagian asimetri tetap hidup: headline yang di-indent atau gambar full-bleed, agar kepribadian tidak runtuh menjadi satu kolom terpusat.

## Komposisi asimetris

Keseimbangan berasal dari bobot visual, bukan pencerminan. Foto besar di kiri dapat dijawab oleh blok teks padat kecil plus banyak ruang kosong di kanan. Gerakan umum:

- Pembagian 7/5 atau 8/4, bukan 6/6. Gambar menjorok ke tepi halaman di kolom lebar, headline dan isi di kolom sempit, mulai lebih rendah dari bagian atas gambar sehingga kedua blok tidak sejajar.
- Geser headline satu kolom ke kiri dari teks isi, dan ulangi arah geser yang sama di section berikutnya agar terbaca sebagai sistem, bukan kecelakaan.
- Tukar sisi berat dari section ke section. Satu section memimpin dengan gambar di kiri, berikutnya di kanan. Ubah besaran gesernya agar tidak terasa seperti rumus kaku.
- Gunakan skala tipe sebagai bobot: headline besar yang tertambat di satu sisi, dengan isi dan tombol terkelompok di dekatnya, dapat membawa hero tanpa satu pun gambar.

## Mosaik portofolio: satu satuan dasar, empat tipe span

Untuk portofolio, gunakan grid dasar bersama agar ketidakberaturan berasal dari ukuran span, bukan penempatan absolut. Penempatan otomatis mengemas semuanya tanpa celah, dan urutan DOM tetap menjadi urutan baca.

Dasar: 6 kolom, `grid-auto-rows` ditetapkan ke satu satuan, misalnya 108px, dengan gap yang konsisten.

| Tipe tile | Span | Peran |
|---|---|---|
| Feature | 4 kolom kali 3 baris | Proyek utama. Permukaan gelap, heading lebih besar. Satu per halaman atau per kelompok |
| Tall | 2 kolom kali 3 baris | Cerita sempit yang tinggi di samping feature |
| Wide | 4 kolom kali 2 baris | Banner pendek yang lebar. Tata letak internal beralih ke baris agar heading dan meta duduk berdampingan, sesuai bentuk banner |
| Standard | 2 kolom kali 2 baris | Semua yang lain |

Aturan:

- Jaga total span kolom seimbang per kelompok baris. Feature ditambah tall berjumlah 6 kolom, yang menjaga komposisi tetap rapi.
- Menambah tipe tile berarti menambah satu kelas modifier dengan span kolom dan barisnya sendiri, plus perubahan tata letak internal yang dibutuhkan bentuknya.
- Di layar kecil, setiap span diatur ulang menjadi tumpukan dua kolom dengan baris otomatis, dan tata letak baris tile wide kembali menjadi kolom. Mosaik runtuh dengan bersih, bukan rusak.
- Gunakan mosaik asimetris hanya ketika isi benar-benar punya hierarki. Daftar datar dari item yang sama pentingnya harus tetap grid seragam, yang merupakan tata letak yang lebih jujur.

## Zona bernama, bukan penempatan ad-hoc

Beri nama zona agar seluruh tim berbagi bahasa tata letak: header membentang 12 kolom kali 2 baris, gambar feature 8 kali 4, sidebar 4 kali 6. Memberi nama pada zona mengubah grid menjadi sistem yang bertahan di halaman baru. Jangan biarkan elemen berakhir tepat di tengah gutter. Tepi selalu jatuh pada batas kolom.

## Template halaman untuk LBC

### Hero

Asimetris 8/4 atau 7/5. Foto produk atau bengkel nyata menjorok ke satu tepi, headline dan isi di kolom sempit, satu ajakan bertindak yang spesifik. Tanpa teks terpusat, tanpa hero dua tombol, lihat `01-ai-design.md`.

### Portofolio

Satu proyek utama sebagai tile feature, proyek pendukung sebagai tile tall, wide, dan standard. Setiap tile membawa foto, nama klien, dan jumlah unit. Urutan DOM harus cocok dengan hierarki visual, sehingga pembaca layar mendapat cerita yang sama dengan pembaca yang melihat.

### Katalog

Tabel atau daftar yang dapat difilter berisi spesifikasi, bukan grid kartu ikon yang identik. Kategori dari company profile: ID card PVC dan e-toll, lanyard, tumbler dan gelas, card holder, lunch box, apparel dan workwear, souvenir set dan gift box, totebag dan spunbond, agenda dan kalender, plakat, akrilik, dan payung. Setiap baris menunjukkan material, ukuran, dan teknik cetak.

### Proses

Lima langkah dalam urutan nyata, sehingga penomoran 01 sampai 05 dibenarkan. Gerak stagger boleh dipakai di sini karena urutannya benar-benar berurutan, lihat `07-ai-color-and-motion.md`.

### Kontak

Alamat, telepon, WhatsApp, email, dan Instagram dalam blok asimetris yang jelas. Formulir mengikuti `09-ai-forms-and-conversion.md`.

## Memecah grid, dengan sengaja

Memecah grid terbaca sebagai niat hanya ketika struktur di bawahnya kokoh. Cadangkan breakout untuk gambar dominan, kutipan menonjol, atau momen tipografi setingkat folio. Setelah sebuah breakout dipakai, ulangi arahnya agar menjadi bagian dari sistem. Tata letak freehand tanpa grid di bawahnya terbaca sebagai berantakan, bukan berani.

## Daftar periksa

- [ ] Satu nilai gutter dipakai di seluruh lebar desktop
- [ ] Teks isi membentang dua atau tiga kolom, 45 sampai 75 karakter per baris
- [ ] Pembagian asimetris memakai 7/5 atau 8/4, diulang ke arah yang sama
- [ ] Portofolio memakai span feature, tall, wide, dan standard yang berjumlah 6 kolom per kelompok
- [ ] Urutan DOM cocok dengan hierarki visual
- [ ] Tidak ada elemen yang berakhir tepat di tengah gutter
- [ ] Ponsel mempertahankan satu asimetri, misalnya headline di-indent atau gambar full-bleed
- [ ] Grid adalah zona bernama, bukan penempatan ad-hoc

## Sumber

- WebDevPuneet, "Magazine Asymmetric Grid Layout", https://webdevpuneet.com/ui-snippets/magazine-asymmetric-grid-layout/
- Affinity, "Grid design for editorial and web layouts", https://www.affinity.studio/blog/grid-design-for-editorial-and-web-layouts
- Design Work Life, "How to Design a Magazine Layout: A Practical Guide", https://designworklife.com/how-to-design-a-magazine-layout/
- MM Wax Models, "How to Use Grids in Layout Design: Column, Modular and Baseline Systems Explained", https://www.mmwaxmodels.com/how-to-use-grids-in-layout-design-column-modular-and-baseline-systems-explained/
- Jargon Buster, "Asymmetric layout", https://jargon-buster.sivaram.dev/layout-composition/asymmetric-layout/
- Framer Websites, "Asymmetrical Layout Design: A Complete Guide", https://framerwebsites.com/blog/asymmetric-layout-design
- GridMaker Pro, "Column grid: the multi-column layout system explained", https://gridmakerpro.com/grids/typography-grids/column-grid
