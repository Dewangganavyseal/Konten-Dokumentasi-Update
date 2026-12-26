# Konten Dokumentasi — Update

Repo publik untuk auto-update + installer aplikasi **Konten Dokumentasi**
(desktop Windows native, jendela aplikasi sendiri).

- **Download installer (pengguna baru):**
  https://github.com/Dewangganavyseal/Konten-Dokumentasi-Update/releases/download/v0.0.2/Konten-Dokumentasi-Setup.exe
- Release terbaru: https://github.com/Dewangganavyseal/Konten-Dokumentasi-Update/releases/latest
- `Konten-Dokumentasi.exe` di Release adalah asset auto-update aplikasi
  (pengguna lama update dari dalam aplikasi, tidak perlu install ulang).
- `version.json` di branch `main` adalah jalur cadangan pengecekan update.

Cara publish versi baru: buat Release tag `vX.Y.Z`, lampirkan
`Konten-Dokumentasi.exe` + `Konten-Dokumentasi-Setup.exe`, publish
(jangan draft), lalu perbarui `version.json`.
