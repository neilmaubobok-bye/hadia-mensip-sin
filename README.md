# 3D Stargazer Lily Bouquet

Website statis untuk GitHub Pages. File utama adalah `index.html`.

## Cara memasang di GitHub Pages

1. Buat repository GitHub baru.
2. Unggah `index.html` ke folder utama repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi selesai dan buka URL GitHub Pages yang diberikan.

## Musik

Tombol piringan hitam di kiri bawah menjalankan atau menghentikan musik.
Sumber audio diarahkan ke file Google Drive yang diberikan.

Agar dapat diputar:
- Atur file audio Google Drive ke **Anyone with the link – Viewer**.
- Pastikan file tersebut benar-benar berupa audio yang didukung browser (misalnya MP3).
- Browser biasanya memerlukan interaksi pengguna sebelum audio dapat diputar. Tekan tombol piringan hitam untuk memulai.

Jika Google Drive tidak mengizinkan pemutaran langsung, unggah audio ke layanan hosting yang menyediakan direct link ke file audio, lalu ganti URL pada elemen `<audio id="bg-music">`.

## Catatan

Proyek yang diunggah hanya berisi HTML, CSS, dan JavaScript di dalam `index.html`. Tidak ada kode Python pada file sumber yang diberikan. GitHub Pages hanya meng-host situs statis dan tidak menjalankan Python sebagai backend.
