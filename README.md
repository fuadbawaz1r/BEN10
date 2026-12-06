# BEN10

Tugas Proyek Kelompok Dasar-Dasar Pemrograman 1 Semester Gasal 2026-2027.

Anggota:
1. Fuad Bawazir - 2606806433
2. Muhammad Hersya Saputra - 2606859755
3. Dwiana Asyura Ningsih - 2606748194

## Tentang Proyek (NestMate UI)

Aplikasi web berbasis Django 5 untuk mahasiswa Asrama Universitas Indonesia agar dapat memilih teman sekamar (roommate) berdasarkan kecocokan gaya hidup, mutual match, dan reservasi kuota kategori kamar.

## Struktur Proyek

- `nestmate/settings.py`, `nestmate/urls.py`: Konfigurasi Django, SQLite, dan pengaturan CAS SSO UI.
- `matching/models.py`: Model `RoomType`, `StudentProfile`, `Swipe`, dan `RoommatePair`.
- `matching/services.py`: Logika matching (hard filter, skor kompatibilitas, mutual match, reservasi kuota, pembatalan, waitlist FIFO, penempatan kamar, dan auto-match dengan `networkx`).
- `matching/cas.py`: Client CAS SSO UI (`login`, `serviceValidate`, parser XML, `logout`, dan sinkronisasi profil tanpa menyimpan password UI).
- `matching/forms.py`: Form registrasi `@ui.ac.id`, login demo, survey 4 langkah, dan manajemen tipe kamar.
- `matching/views.py`, `matching/urls.py`: Views mahasiswa, swipe/konfirmasi HTMX, callback SSO, dan dashboard admin.
- `matching/management/commands/seed_demo.py`: Command untuk mengisi data awal (4 tipe kamar, 16 profil mahasiswa, dan akun admin).
- `matching/static/matching/rooms/`: Foto tiap kategori kamar.
- `templates/`: Template responsif untuk mobile dan desktop (Tailwind CSS CDN + HTMX).

## Cara Menjalankan

1. Aktifkan virtual environment dan instal dependensi:
   ```powershell
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```
2. Jalankan migrasi database dan seed data demo:
   ```powershell
   .\.venv\Scripts\python.exe manage.py migrate
   .\.venv\Scripts\python.exe manage.py seed_demo
   ```
3. Jalankan server development:
   ```powershell
   .\.venv\Scripts\python.exe manage.py runserver 0.0.0.0:8000
   ```
   - Desktop: buka `http://127.0.0.1:8000/`
   - Mobile (Wi-Fi yang sama): cek IP lokal PC lewat `ipconfig`, lalu buka `http://<IP_LOKAL>:8000/`

## Akun Demo

Login mode demo mendukung Username, Email `@ui.ac.id`, atau NPM:

| Peran | Username / Email | Password | Catatan |
|---|---|---|---|
| Admin Asrama | `admin` / `admin.asrama@ui.ac.id` | `admin12345` | Dashboard `/manage/` & `/admin/` |
| Demo Laki-laki 1 | `demo1` / `rafli.demo@ui.ac.id` | `demo12345` | Standar & Superior Non AC |
| Demo Laki-laki 2 | `demo2` / `dimas.demo@ui.ac.id` | `demo12345` | Standar & Superior Non AC |
| Demo Standar AC 1 | `ac1` / `bagas.ac@ui.ac.id` | `demo12345` | Demo kuota Standar AC (`4 -> 3`) |
| Demo Standar AC 2 | `ac2` / `farhan.ac@ui.ac.id` | `demo12345` | Demo kuota Standar AC (`4 -> 3`) |
| Demo Perempuan 1 | `demo_f1` / `alya.putri@ui.ac.id` | `demo12345` | Matching khusus Perempuan |

## Konfigurasi SSO UI (CAS)

Pengaturan SSO UI dan mode demo dapat diubah lewat environment variable di `nestmate/settings.py`:

- `SSO_ENABLED` (default `True`): set `False` untuk menonaktifkan login SSO.
- `DEMO_MODE` (default `True`): menampilkan form login username/password demo di `/login/`.
- `CAS_SERVER_URL` (default `https://sso.ui.ac.id/cas2`): URL dasar server CAS UI.
- `CAS_SERVICE_URL` (default `http://127.0.0.1:8000/sso/callback/`): URL callback yang didaftarkan ke CAS UI.
- `CAS_LOGOUT_REDIRECT_URL` (default `http://127.0.0.1:8000/login/`): URL tujuan setelah logout CAS.
- `CAS_LOG_RAW_XML` (default `True`): mencetak respons XML dari `serviceValidate` ke console saat development.

## Menjalankan Test

```powershell
.\.venv\Scripts\python.exe manage.py test matching -v 2
```
