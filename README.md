# GitHub Render Video

Template render video memakai GitHub Actions dan FFmpeg.

## Cara pakai

1. Taruh video sumber di folder `input/`.
2. Buka tab Actions di GitHub.
3. Pilih workflow **Render Video**, lalu **Run workflow**.
4. Pilih preset reel vertikal 1080x1920 atau landscape 1920x1080.
5. Unduh artifact `hasil-render-video` setelah workflow selesai.

## Catatan

- Repo ini publik agar runner standar GitHub Actions tidak memakai jatah menit repo privat. Semua berkas yang diunggah ke repo ini dapat dilihat publik, jadi hanya unggah aset yang memang siap dibuka.
- GitHub Actions cocok untuk render FFmpeg/Remotion yang berat atau banyak video sekaligus.
- Untuk satu reel pendek, antrean, unggah aset, dan unduh artifact bisa membuat total waktu lebih lama daripada render lokal.
- Jangan simpan kata sandi, token, cookie, atau data pribadi di repo.
