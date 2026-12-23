# 30. Preferensi Dinamis: Konten yang Berubah Menurut Konteks, Tanpa Flicker

## Keputusan yang dipilih

Dinamis berarti konten, urutan, dan penekanan berubah menurut konteks pembaca, tanpa flicker, tanpa CLS, dan tanpa kehilangan halaman default yang dapat di-crawl. Model yang dipakai adalah tiga bagian: sumber data, aturan atau template, dan renderer.

Dinamis bukan berarti personalisasi penuh dengan machine learning. Aturan dulu, ML kemudian. Untuk LBC, kebanyakan dinamisme berasal dari data yang sudah ada: katalog, portofolio, dan proses pemesanan. Personalisasi berbasis perilaku hanya dipakai jika datanya ada dan persetujuannya jelas, lihat `20-privacy-uu-pdp-and-forms.md`.

## Yang dipilih

1. Sumber data. Data yang dapat diperiksa dan diperbarui: katalog produk, portofolio, dan spesifikasi. Data disimpan sebagai konten yang terstruktur, bukan teks yang disalin ke dalam template. Lihat `21-stack-and-deployment-decision.md`.
2. Aturan. Kondisi yang dapat dijelaskan, misalnya berdasarkan referral, perangkat, waktu, status pengembalian, dan penelusuran. Aturan ditulis sebagai daftar yang dapat diuji, bukan sebagai model yang tidak dapat dijelaskan.
3. Renderer. Template yang mengambil data dan aturan, lalu menghasilkan tampilan. Renderer harus menghasilkan halaman default yang dapat di-crawl, lalu memperbarui tampilan tanpa flicker.
4. Edge di bawah 100ms. Dinamisme yang datang dari edge harus selesai dalam 100ms, atau pengunjung melihat dua versi halaman. Jika tidak dapat selesai, jangan lakukan dinamisme itu.
5. Tanpa flicker dan tanpa CLS. Konten yang berubah harus mempertahankan dimensi dan posisi, atau menampakkan skeleton sampai data datang. Lihat `14-performance-core-web-vitals.md`.
6. Halaman default yang dapat di-crawl. Mesin pencari harus melihat halaman yang utuh, bukan halaman kosong yang menunggu JavaScript. Dinamisme adalah lapisan atas, bukan fondasi.
7. Aturan sebelum ML. ML hanya dipakai jika datanya cukup, dan hanya setelah aturan yang sederhana terbukti tidak cukup.

## Yang ditolak

- Memuat ulang halaman untuk setiap perubahan. Perubahan yang disebabkan oleh filter atau tab tidak memerlukan navigasi ulang.
- Menampilkan konten yang tidak dapat dibuktikan. Personalisasi yang mengarang data, mengarang jumlah, atau mengarang testimoni merusak kepercayaan. Lihat `06-ai-copy.md`.
- Mengumpulkan data perilaku tanpa persetujuan. Personalisasi berbasis perilaku mengharuskan persetujuan eksplisit dan mematuhi UU PDP, lihat `20-privacy-uu-pdp-and-forms.md`.
- Dinamisme yang menunda fungsi inti. Tombol primer harus terasa instan, dan perubahan konteks tidak boleh menunda pengiriman formulir.
- Mengandalkan cookie pihak ketiga. Cookie pihak ketiga tidak dapat diandalkan, dan persetujuannya harus eksplisit. Lihat `20-privacy-uu-pdp-and-forms.md`.

## Penerapan ke LBC

- Katalog: filter berdasarkan kategori, teknik cetak, dan minimum order. Filter mengubah urutan dan tampilan tanpa memuat ulang halaman, dan state filter dapat dibatalkan.
- Portofolio: filter berdasarkan klien dan jenis produk, dengan spesifikasi yang dapat diverifikasi.
- Beranda: blok yang menekankan layanan yang relevan berdasarkan konteks, misalnya penawaran untuk perusahaan atau untuk event, tanpa mengarang data.
- Formulir: field yang relevan ditampilkan menurut layanan yang dipilih, tetapi field yang tidak diperlukan tidak ditampilkan. Lihat `09-ai-forms-and-conversion.md`.
- WhatsApp: tautan yang membawa nilai formulir, tanpa server. Lihat `21-stack-and-deployment-decision.md`.

## Daftar periksa penerimaan

- [ ] Dinamisme dinyatakan sebagai sumber data, aturan, dan renderer
- [ ] Halaman default dapat di-crawl tanpa JavaScript
- [ ] Perubahan tidak menyebabkan flicker atau CLS
- [ ] Edge latency di bawah 100ms, atau dinamisme dibatalkan
- [ ] Aturan sebelum ML
- [ ] Data perilaku hanya dipakai dengan persetujuan eksplisit
- [ ] Filter tidak memuat ulang halaman dan state dapat dibatalkan

## Sumber

- Contentful, "Dynamic content personalization", https://www.contentful.com/blog/dynamic-content-personalization/
- Digital Thrive AI, "Website personalization examples and dynamic content", https://digitalthriveai.com/en-ca/resources/web-development/website-personalization-examples-dynamic/
- Wingify, "Real-time personalization", https://wingify.com/blog/real-time-personalization/
- web.dev, "CLS: Cumulative Layout Shift", https://web.dev/articles/cls
- web.dev, "Optimize images", https://web.dev/articles/optimize-images
