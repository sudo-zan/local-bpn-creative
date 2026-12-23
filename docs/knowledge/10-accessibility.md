# 10. Aksesibilitas: Kegagalan yang Tidak Terlihat Saat Dipandang

## Definisi

Accessibility adalah kemampuan situs untuk dipakai semua orang, termasuk pengguna keyboard, pembaca layar, pengguna dengan gangguan penglihatan, dan pengguna dengan gangguan motorik atau vestibular. AI sering membuat komponen yang terlihat rapi tetapi gagal pada detail yang tidak mengubah tampilan saat sekilas dilihat: handler keyboard, nama yang dapat diakses, gaya fokus, dan kontrol jeda.

## Pola yang paling sering muncul

| Pola | Bentuknya | Kenapa bermasalah |
|---|---|---|
| `div` yang bisa diklik | `div` dengan peran tombol dan `tabindex="0"` | Memecah penanganan Enter dan Spasi dan membingungkan pembaca layar |
| Label hanya placeholder | Input tanpa elemen label | Placeholder hilang saat fokus dan tidak diumumkan secara andal |
| Kontrol ikon tanpa nama | Ikon SVG tanpa teks, tanpa `aria-label`, tanpa span tersembunyi | Pembaca layar hanya membaca "tombol" |
| Modal tanpa manajemen fokus | Overlay mengunci gulir tetapi tidak mengunci Tab, tombol Escape tidak berfungsi | Fokus kabur ke halaman di belakang |
| Cincin fokus dihapus | `outline: none` tanpa pengganti | Pengguna keyboard tidak melihat di mana posisi mereka |
| Header lengket menutupi fokus | Elemen yang difokuskan tertutup bilah navigasi tetap | Melanggar aturan fokus tidak tertutup |
| Target sentuh terlalu kecil | Tombol ikon 16px | WCAG 2.2 menetapkan minimum 24 kali 24 piksel CSS, dan kontrol primer sebaiknya mendekati 44 kali 44 |
| Kontras gagal di mode gelap | Teks `gray-400` di atas `gray-900` sekitar 2.8 banding 1 | Dibahas lebih lanjut di `07-ai-color-and-motion.md` |
| Heading palsu | Judul berupa teks tebal, bukan heading nyata | Pengguna pembaca layar tidak bisa menavigasi berdasarkan struktur |
| Tautan "klik di sini" | Teks tautan tidak membawa konteks | Daftar tautan tidak memberi tahu pengguna tujuan |
| Alt text yang tidak berguna | "Gambar digital seorang", atau nama berkas dibacakan | Alt text harus menjelaskan untuk apa gambar itu, bukan hanya apa yang terlihat |
| Teks yang dibakar ke dalam gambar | Ajakan, tanggal, atau harga tertanam di berkas gambar | Tidak dapat diakses teknologi bantu dan tidak bisa diperbesar |
| Interaksi hanya dengan drag | Carousel, slider, atau pengurutan hanya merespons drag | Tidak ada alternatif tombol atau keyboard |
| Overlay aksesibilitas | Widget yang dijanjikan memperbaiki masalah | Overlay duduk di atas halaman dan tidak memperbaiki markup yang dibaca teknologi bantu |

## Aturan dasar

1. Semantik dulu, ARIA belakangan. Pakai `button`, `a`, `label`, `dialog`, dan `details` sebelum memakai peran ARIA. Aturan pertama ARIA adalah jangan memakai ARIA jika elemen asli sudah ada.
2. Jangan memakai `tabindex` di atas 0, karena akan merampas urutan tab. Jaga gaya fokus yang terlihat pada setiap elemen interaktif, dan kembalikan fokus ke pemicu saat dialog ditutup.
3. Setiap kontrol punya nama yang dapat diakses. Tombol ikon membutuhkan label yang menjelaskan konteks, bukan hanya kata kerja. Perbaiki desainnya, bukan hanya atributnya.
4. Heading harus nyata dan berurutan: satu H1, lalu H2, H3. Tautan harus membawa konteksnya sendiri, misalnya "Lihat portofolio Pertamina Hulu Mahakam", bukan "klik di sini".
5. Alt text menggambarkan tujuan gambar. Gambar dekoratif memakai `alt=""` agar pembaca layar melewatinya. Jangan menaruh teks penting di dalam gambar.
6. Target sentuh minimal 24 kali 24 piksel CSS, kontrol primer mendekati 44 kali 44. Gunakan `scroll-padding` atau gulir elemen ke dalam pandangan agar fokus tidak tertutup header lengket.
7. Setiap interaksi drag harus punya alternatif tombol atau keyboard. Carousel harus bisa dijeda.
8. Set `lang="id"` sebagai default dan `lang="en"` untuk versi Inggris. Otomatisasi menemukan penurunan jumlah halaman tanpa atribut bahasa, tetapi aturannya tetap harus dipenuhi.
9. Hormati `prefers-reduced-motion: reduce` untuk gerak, dibahas di `07-ai-color-and-motion.md`.

## Cara memeriksa, bukan sekadar memindai

Otomatisasi menangkap sekitar sepertiga sampai setengah hambatan nyata. Ia baik untuk kontras dan label yang hilang, tetapi buta terhadap jebakan keyboard, urutan fokus, urutan baca, dan ARIA yang disalahgunakan. Skor Lighthouse yang tinggi bukan audit WCAG. Sebuah halaman bisa mendapat skor 95 dan tetap gagal pada navigasi keyboard dan kualitas alt text.

Urutan pemeriksaan yang disarankan:

1. Tab dengan keyboard saja dari atas halaman. Setiap elemen interaktif harus dapat dicapai, dioperasikan dengan Enter atau Spasi, dan menunjukkan indikator fokus yang terlihat.
2. Periksa semantik di sumber: apakah yang diklik adalah `button` atau `a`, bukan `div` dengan handler.
3. Konfirmasi setiap kontrol punya nama yang dapat diakses.
4. Pastikan fokus tidak pernah dihapus atau terjebak. Modal mengunci fokus saat terbuka dan mengembalikannya saat ditutup.
5. Ukur target sentuh.
6. Jalankan pemindaian otomatis (axe-core atau setara) sebagai lantai, bukan langit-langit.
7. Dengarkan halaman dengan pembaca layar selama dua menit. Jika hanya terdengar dinding "tombol, teks edit, kosong", halaman itu gagal.

Catatan penting dari riset: meminta aksesibilitas secara eksplisit dalam prompt tidak selalu memperbaiki hasil, dan kadang memperburuk. Karena itu aksesibilitas harus ditulis sebagai aturan yang dicek, bukan sebagai harapan yang diminta sekali.

## Penerapan ke Local BPN Creative

- Formulir konsultasi mengikuti aturan di `09-ai-forms-and-conversion.md`.
- Portofolio memakai alt text yang menyebut produk, klien, dan jumlah unit, bukan "gambar produk".
- Foto produk tidak boleh memakai teks harga atau spesifikasi yang dibakar ke dalam gambar. Spesifikasi ditulis sebagai teks HTML.
- Bahasa default `id`, dengan versi Inggris memakai `lang="en"`. Penanda `id | en` harus berupa kontrol yang dapat diakses keyboard.
- Halaman diperiksa ulang setiap kali diterbitkan dan setiap kali diubah. Situs yang lulus kuartal lalu bisa gagal setelah satu suntikan kecil.

## Daftar periksa aksesibilitas

- [ ] Apakah semua elemen yang bisa diklik adalah `button` atau `a`?
- [ ] Apakah setiap input punya label yang terlihat dan terhubung dengan `for` dan `id`?
- [ ] Apakah fokus selalu terlihat, tidak dihapus, dan tidak tertutup header lengket?
- [ ] Apakah setiap tombol ikon punya nama yang menjelaskan konteks?
- [ ] Apakah heading nyata dan berurutan?
- [ ] Apakah tautan membawa konteksnya sendiri?
- [ ] Apakah alt text menjelaskan tujuan gambar, dan gambar dekoratif memakai `alt=""`?
- [ ] Apakah target sentuh minimal 24 kali 24 piksel, kontrol primer mendekati 44 kali 44?
- [ ] Apakah setiap interaksi drag punya alternatif keyboard?
- [ ] Apakah `prefers-reduced-motion` dihormati?
- [ ] Apakah `lang` benar untuk setiap bahasa?
- [ ] Apakah halaman sudah ditab dengan keyboard dan didengarkan dengan pembaca layar, bukan hanya dipindai otomatis?

## Sumber

- CmdCntr, "AI-Generated UI Components Fail WCAG 2.2: The Review Checklist That Catches It", https://cmdcntr.io/blog/ai-best-practices/ai-generated-ui-components-fail-wcag-2-2-review-checklist
- Web Developer, "Accessibility for AI-Built Sites", https://webdeveloper.com/learn/guides/accessibility-for-ai-built-sites/
- Miinideck, "Prompt AI for accessible HTML: labels, contrast, keyboard (2026)", https://www.miinideck.com/blog/prompt-ai-for-accessible-html-output
- AudioEye, "AI-Generated Content and Websites: Do WCAG Rules Apply?", https://www.audioeye.com/post/wcag-guidelines-ai-generated-content/
- Zylyn, "Web accessibility got worse in 2026 for the first time in six years and AI-generated code is why", https://zylyn.co/blog/web-accessibility-regression-2026-ai-generated-code
- A11yFix, "We Asked 5 AI Code Generators to Build a Contact Form. Axe-Core Said They All Passed.", https://blog.a11yfix.dev/blog/ai-code-generators-contact-form-labels/
