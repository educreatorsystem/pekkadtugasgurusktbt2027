# Pek Kad Tugas Guru SK Taman Bukit Tiram 2027

Aplikasi web (PWA) untuk mencari nama guru dan melihat tugasnya melalui animasi membuka pek kad. Data diambil daripada Buku Pengurusan SKTBT 2027.

## Cara terbitkan di GitHub Pages

1. Cipta repositori baharu di GitHub, contohnya `pek-kad-tugas-guru`.
2. Tekan **Add file > Upload files**, kemudian seret semua fail **dan folder `icons`** ke situ. `index.html` mesti berada di aras paling atas.
3. Tekan **Commit changes**.
4. Buka **Settings > Pages**. Di bawah **Source** pilih **Deploy from a branch**, pilih `main` dan `/ (root)`, kemudian tekan **Save**.
5. Tunggu beberapa minit. Pautan laman dipaparkan pada halaman yang sama.

## Cara pasang pada telefon

- **Android (Chrome):** buka pautan, tekan **Pasang aplikasi** atau menu tiga titik > **Tambah pada skrin utama**.
- **iPhone (Safari):** buka pautan, tekan **Kongsi > Tambah ke Skrin Utama**.

## Kemas kini data guru

Data berada dalam `index.html` pada `const demo`. Setiap tugas ditulis sebagai `[kategori, tugas, halaman]`:
`0` Guru kelas dan bertugas, `1` Pentadbiran, `2` Kurikulum, `3` Hal Ehwal Murid, `4` Kokurikulum. Nilai `n` ialah jumlah tugas.

Jika fail selain `index.html` berubah, naikkan nombor versi `CACHE` dalam `sw.js`.

## Privasi

Laman GitHub Pages boleh dibuka oleh sesiapa yang mempunyai pautannya. Laman ini memaparkan nama guru dan tugas sahaja. Tag `noindex` meminta enjin carian supaya tidak menyenaraikannya, tetapi ia bukan kawalan akses.
