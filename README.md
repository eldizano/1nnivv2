# Our One-nniversary 💙💗

Website kecil untuk merayakan **1 tahun** hubungan **Eldizano & Andini (Bubby)**, dibuat untuk dibuka di HP. Terkunci dengan hitung mundur dan baru terbuka tepat **7 Desember 2026, pukul 00.00 WIB**.

## Isi halaman

- Hitung mundur menuju tanggal anniversary
- Layar pembuka dengan tombol buka, lalu lagu otomatis menyala
- Surat cinta dengan efek mengetik
- Galeri kenangan bergaya polaroid
- Kartu "Hal hal yang bikin aku sayang kamu" yang bisa dibalik
- Kejutan kecil: hati berjatuhan dan kuis
- Pemutar musik di pojok kanan bawah

## Teknologi

Satu file HTML tanpa framework dan tanpa proses build. CSS dan JavaScript ada di dalam file yang sama. Lagu dan foto ditanam langsung di dalam file dalam bentuk base64, jadi tidak ada file lain yang perlu diunggah. Font diambil dari Google Fonts.

## Cara menjalankan

1. Unduh file HTML-nya.
2. Buka dengan browser.
3. Untuk melewati hitung mundur saat mengetes, tambahkan `#buka` di akhir alamat, misalnya `index.html#buka`.

## Cara mengedit

Semua teks ada di blok `const C = { ... }` di bagian atas `<script>`, di bawah komentar `EDIT DI SINI`:

| Bagian | Isinya |
| --- | --- |
| `buka` | Waktu halaman terbuka (zona WIB, `+07:00`) |
| `jadian` | Tanggal jadian, untuk menghitung jumlah hari |
| `lagu` / `laguSrc` | Judul lagu / file lagu (base64) |
| `surat` | Paragraf surat cinta |
| `foto` | Foto (`src`, base64) dan keterangan (`cap`) |
| `alasan` | Isi 6 kartu "Hal hal yang bikin aku sayang kamu" |
| `kuis` | Pertanyaan dan jawaban kuis |

Jangan menghapus tanda kutip atau koma di ujung tiap baris.

### Memasang foto

1. Kecilkan foto ke sekitar 800 piksel (100 sampai 200 KB).
2. Ubah menjadi base64 dengan situs "image to base64".
3. Tempel hasilnya ke `src` di bagian `foto`, misalnya
   `{src:"data:image/jpeg;base64,...",cap:"Keterangan foto"}`

## Hosting dengan GitHub Pages

1. Pastikan file HTML-nya bernama **`index.html`** dan ada di folder utama repository. Kalau namanya lain, ganti nama dulu.
2. Buka repository di GitHub, lalu **Settings → Pages**.
3. Di bagian **Build and deployment**, pilih **Source: Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
5. Tunggu 1 sampai 3 menit. Alamatnya akan muncul di halaman yang sama, biasanya `https://USERNAME.github.io/NAMA-REPO/`.
6. Kirim alamat itu ke pacar **tanpa** `#buka`.

Setiap kali file di-commit ulang, halaman diperbarui otomatis dalam beberapa menit.

## Catatan

- **Privasi**: repository dan halaman GitHub Pages bersifat publik pada akun gratis. Siapa pun yang punya link, atau menemukan repository-nya, bisa membaca isi surat dan melihat foto. Hindari memasang foto atau tulisan yang sangat pribadi.
- **Hitung mundur** hanya berjalan di browser, jadi bukan kunci yang aman. Orang yang menambahkan `#buka` atau membuka kode sumber tetap bisa melihat isinya sebelum waktunya.
- **Musik** tidak bisa menyala sendiri saat halaman dimuat karena aturan browser. Lagu mulai setelah tombol di layar pembuka diketuk.
- **Hak cipta**: lagu di dalam file adalah milik artis dan labelnya. Halaman ini dibuat untuk hadiah pribadi, bukan untuk didistribusikan lebih luas.
- Jam hitung mundur mengikuti jam di HP orang yang membukanya.

---

Dibuat dengan 💙💗 oleh Eldizano.
