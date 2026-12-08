# Latihan Kuis ala Kahoot

Situs statis untuk latihan Kuis 5–9. Berisi 304 soal, timer 30 detik, skor dan streak, filter soal, pause, lompat soal, musik, pembahasan, serta opsi mengulang soal yang salah. Tampilan menyesuaikan layar ponsel.

## GitHub Pages

Repo ini disiapkan untuk dipublikasikan sebagai GitHub Pages melalui GitHub Actions (`.github/workflows/pages.yml`). Setiap push ke branch `main` akan menerbitkan ulang situs. Pada akun GitHub Free, repo harus public dan situs Pages dapat diakses siapa pun di internet. Pastikan isi kuis ini memang boleh dibagikan secara publik sebelum menerbitkannya.

## Jalankan secara lokal

```powershell
py -m http.server 8000
```

Buka http://localhost:8000 di browser, atau hentikan server dengan Ctrl+C.

Folder `soal/` berisi data kuis, sedangkan `song/` berisi musik untuk sesi latihan.
