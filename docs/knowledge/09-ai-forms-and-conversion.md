# 09. Formulir dan Konversi AI: Formulir yang Tidak Melawan Pengguna

## Definisi

AI Forms and Conversion mencakup formulir dan jalur konversi yang dihasilkan alat AI: formulir konsultasi, permintaan penawaran, dan tombol ajakan. Formulir AI biasanya terlihat benar dan gagal pada bagian manusia: label hilang, kesalahan tidak dijelaskan, terlalu banyak field, dan tidak bisa dipakai tanpa mouse.

## Pola yang paling sering muncul

| Pola | Bentuknya | Kenapa bermasalah |
|---|---|---|
| Placeholder sebagai label | `placeholder="Email"` tanpa elemen label | Placeholder hilang saat pengguna mengetik, tidak selalu diumumkan pembaca layar, dan abu terang umumnya gagal kontras |
| Label melayang | Label di dalam field, naik saat fokus | Kontras posisi melayang tidak memadai, gerakan mengacaukan pengguna dengan gangguan vestibular, dan status terisi tidak jelas |
| Kesalahan samar | "Input tidak valid" dalam warna merah | Pengguna tidak tahu apa yang harus diubah |
| Validasi terlalu awal atau terlalu terlambat | Kesalahan saat mengetik, atau semua kesalahan dibuang sekaligus saat submit | Terlalu awal terasa seperti ditegur. Terlalu terlambat memaksa pengguna menggulir kembali dan memperbaiki satu per satu |
| Terlalu banyak field | Telepon, perusahaan, dan jabatan ditambah padahal tidak perlu | Setiap field tambahan adalah alasan untuk berhenti |
| Tombol "Submit" | Tombol hanya menjelaskan tindakan mekanis | Tidak memberi tahu pengguna apa yang ia dapatkan |
| Beberapa CTA primer yang setara | "Simpan Draf" dan "Terbitkan" dengan gaya yang sama | Pengguna tidak tahu tindakan utama |
| Tanpa keadaan loading | Tombol berputar tanpa henti saat permintaan gagal | Pengguna mengklik berulang dan membuat pengiriman ganda |
| Dropdown dan date picker kustom tanpa keyboard | Widget hanya bisa dipakai dengan mouse | Pengguna keyboard tidak bisa menyelesaikan formulir |

## Aturan formulir

1. Pakai label yang terlihat, rata atas, dan tetap terlihat sebelum, selama, dan setelah input. Hubungkan dengan `for` dan `id`. Placeholder hanya untuk petunjuk format, misalnya contoh alamat email atau format tanggal.
2. Validasi saat field kehilangan fokus (on blur), bukan saat setiap ketukan. Setelah kesalahan muncul, validasi real-time boleh dipakai saat pengguna memperbaiki. Saat submit, jalankan validasi penuh, gulir ke kesalahan pertama, dan tampilkan ringkasan kesalahan di atas.
3. Pesan kesalahan harus spesifik dan dapat ditindaklanjuti, ditempatkan di samping field, dan dihubungkan dengan `aria-describedby` dan `aria-invalid="true"`. Contoh yang baik: "Alamat email harus memuat simbol @". Contoh yang buruk: "Input tidak valid".
4. Tandai field opsional, bukan field wajib, jika sebagian besar field wajib. Gunakan atribut `required` atau `aria-required="true"`.
5. Gunakan tipe input yang benar: `email` untuk email, `tel` untuk telepon, dan hindari `number` untuk nomor telepon atau kode pos karena memunculkan kontrol spin yang menyesatkan. Tambahkan atribut `autocomplete` yang benar agar pengisian otomatis dan keyboard mobile bekerja.
6. Ukuran teks minimal 16px pada ponsel agar tidak memicu zoom otomatis browser.
7. Tombol harus menjelaskan hasil. "Kirim pesan" lebih baik dari "Submit". Untuk Local BPN Creative, "Minta penawaran harga" lebih baik dari "Kirim".
8. Satu tombol primer yang jelas, dengan gaya penuh dan kontras tinggi. Aksi sekunder berupa tombol ghost atau teks.
9. Nonaktifkan tombol saat pengiriman dan ganti labelnya atau tambahkan spinner. Jika gagal, pulihkan tombol dan tampilkan pesan kesalahan yang spesifik.
10. Field harus sesedikit mungkin. Minta hanya yang dibutuhkan untuk langkah berikutnya.

## Formulir konsultasi untuk Local BPN Creative

Field yang sesuai dengan proses pemesanan di company profile:

- Nama
- Perusahaan atau instansi
- Email
- Nomor WhatsApp
- Jenis produk (lanyard, tumbler, apparel, kartu, agenda, plakat, atau lainnya)
- Jumlah unit
- Anggaran (opsional)
- Tanggal barang harus diterima
- Catatan tambahan, misalnya logo atau warna

Alternatif WhatsApp tetap penting, karena kontak utama di company profile adalah telepon dan WhatsApp 0813-5084-1828. Formulir tidak boleh menjadi satu-satunya jalur. Tombol WhatsApp harus menjelaskan hasilnya, misalnya "Konsultasi via WhatsApp".

## Daftar periksa formulir

- [ ] Apakah setiap field punya label yang terlihat dan tetap terlihat saat mengetik?
- [ ] Apakah placeholder hanya dipakai untuk petunjuk format?
- [ ] Apakah validasi terjadi saat blur, bukan saat setiap ketukan?
- [ ] Apakah pesan kesalahan spesifik, ditempatkan di samping field, dan terhubung dengan atribut ARIA?
- [ ] Apakah tipe input dan `autocomplete` benar?
- [ ] Apakah teks minimal 16px pada ponsel?
- [ ] Apakah hanya ada satu tombol primer, dengan teks yang menjelaskan hasil?
- [ ] Apakah ada keadaan loading dan pemulihan saat gagal?
- [ ] Apakah field sudah dikurangi ke yang benar-benar perlu?
- [ ] Apakah formulir bisa diselesaikan sepenuhnya dengan keyboard?

## Sumber

- DEV Community, "Forms That Don't Fight Your Users: Prompting AI for Sign-Up and Contact Forms", https://dev.to/riona_he_211b12cf8ae69e74/forms-that-don-t-fight-your-users-prompting-ai-for-sign-up-and-contact-forms-3e09
- Fomr, "Form UX best practices: what the research actually says", https://fomr.io/blog/form-ux-best-practices
- UI/UX Atlas, "Forms & Data Entry Design", https://www.uiuxatlas.com/lessons/ui-patterns/forms-and-data-entry-design/
- Nielsen Norman Group, "Placeholders in Form Fields Are Harmful", https://www.nngroup.com/articles/form-design-placeholders/
- A11yFix, "We Asked 5 AI Code Generators to Build a Contact Form. Axe-Core Said They All Passed.", https://blog.a11yfix.dev/blog/ai-code-generators-contact-form-labels/
