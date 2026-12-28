<div align="center">
  <img src="frontend/src/app/icon.svg" width="76" height="76" alt="">
  <h1>NIFSERVER</h1>
  <p><strong>Pantau server Ubuntu dan kelola rilis aplikasi dari satu dasbor pribadi.</strong></p>
  <p>
    <a href="#coba-di-komputer-lokal">Mulai lokal</a> ·
    <a href="docs/PANDUAN-HOSTING-PEMULA.md">Hosting pertama</a> ·
    <a href="#deployment-di-ubuntu">Instalasi Ubuntu</a> ·
    <a href="docs/API.md">Referensi API</a>
  </p>
</div>

Saat sebuah situs melambat, buka **Monitoring** untuk melihat kapan beban CPU, memori, atau jaringan berubah. Periksa status layanan di **Services**, lalu cocokkan waktunya dengan log rilis di **Hosting**. Jika masalah muncul setelah deploy, Anda bisa mengaktifkan kembali rilis sebelumnya.

| Menu | Yang bisa Anda lakukan |
| --- | --- |
| **Monitoring** | Baca metrik Linux saat ini dan telusuri grafik historis dari Netdata. |
| **Services & Storage** | Periksa layanan yang dipantau, kapasitas disk, dan folder bersama. |
| **Applications** | Buka layanan pribadi dari daftar pintasan dan lihat hasil pemeriksaan kesehatan. |
| **Hosting** | Unggah situs statis, kirim ZIP, atau ambil kode dari GitHub. Pantau build, atur domain, dan kelola rilis. |

Pemantauan sistem bersifat **hanya baca**. Tombol start, stop, dan restart hanya berlaku untuk aplikasi yang dikelola Hosting Manager. Runtime yang tersedia mencakup situs statis, React/Vite, Next.js, Node.js/Express, PHP, dan Laravel.

## Coba di komputer lokal

Gunakan **Node.js 24**, npm, dan Git. Mode simulasi memakai data contoh sehingga Anda bisa menjelajahi dasbor tanpa server Ubuntu, Netdata, atau systemd.

### 1. Siapkan proyek

```bash
git clone https://github.com/qwertyboyy/Personal-Server.git
cd Personal-Server
npm ci --prefix backend
npm ci --prefix frontend
npm run hash-password --prefix backend
```

Masukkan kata sandi baru minimal 12 karakter saat diminta. Perintah terakhir menghasilkan satu baris `ADMIN_PASSWORD_HASH`. Simpan baris itu untuk langkah berikutnya.

### 2. Buat konfigurasi lokal

Buat file `.env` di folder utama `Personal-Server/`, sejajar dengan `backend/` dan `frontend/`. Pilih nama pengguna sepanjang 3–64 karakter dan ganti **seluruh baris** `ADMIN_PASSWORD_HASH` dengan hasil langkah pertama, termasuk tanda petiknya.

```dotenv
ADMIN_USERNAME=<nama-pengguna>
ADMIN_PASSWORD_HASH='<hash-bcrypt>'
MOCK_MODE=true
HOSTING_EXECUTOR=simulated
HOSTING_ROOT=../.hosting-dev
```

Simpan file ini hanya di komputer Anda. Git mengabaikan semua file `.env`, termasuk `.env.example`. Daftar opsi dan nilai bawaan tersedia di [skema konfigurasi backend](backend/src/config/env.ts).

### 3. Jalankan dua terminal

Jalankan kedua perintah dari folder utama proyek, masing-masing di terminal terpisah.

| Terminal | Perintah |
| --- | --- |
| API | `npm run dev --prefix backend` |
| Dasbor | `npm run dev --prefix frontend -- --hostname 127.0.0.1` |

Buka **[halaman login](http://127.0.0.1:3000/login)** dan gunakan nama pengguna serta kata sandi asli. [Endpoint kesehatan](http://127.0.0.1:3001/api/v1/health) seharusnya mengembalikan `data.status = "ok"` dan `data.mock = true`.

> **Coba alur hosting** dengan membuat aplikasi bertipe *Website statis* dan mengunggah folder berisi `index.html`. Mode simulasi menyimpan data di `.hosting-dev/` tanpa menjalankan build atau layanan systemd.

## Cara kerja

```mermaid
flowchart LR
    B[Browser] --> UI["Next.js 16 · React 19"]
    UI -->|/api/v1| API["Express 5 · TypeScript"]
    API -->|Baca| OS["Linux dan systemd"]
    API -->|Grafik| N[Netdata]
    API -->|Kelola rilis| H[Hosting Manager]
    H --> S[Berkas statis]
    H --> U[Unit aplikasi terisolasi]
```

Diagram ini menunjukkan alur permintaan melalui Next.js. Di Ubuntu, proxy panel juga dapat meneruskan `/api/` langsung ke backend. Jika Netdata tidak tersedia, ringkasan sistem tetap memakai data Linux.

## Deployment di Ubuntu

1. **Periksa server** dengan [inventaris infrastruktur](docs/INFRASTRUKTUR.md). Verifikasi alamat Wi-Fi dan layanan yang memakai port panel `8088`.
2. **Pasang dasbor** mengikuti [panduan instalasi dan konfigurasi Apache](doc.md). Jika memakai Nginx, lihat [template panel](deploy/nginx-nifserver.conf) dan [integrasi phpMyAdmin](deploy/phpmyadmin/README-nginx.md). Pilih satu proxy pada alamat dan port tersebut. Pertahankan frontend, API, gateway, dan aplikasi di loopback.
3. **Aktifkan hosting bila diperlukan** dengan [installer dan panduan Hosting Manager](deploy/hosting/README.md). Pisahkan kode di `/opt/nifserver`, rahasia di `/etc/nifserver`, data hosting di `/srv/nifhost`, dan state aplikasi di `/var/lib/nifhost/<id>`.
4. **Verifikasi** login dan kesehatan API dengan [panduan operasional](docs/OPERASIONAL.md). Pada server produksi, pastikan `data.mock = false`.

> Rollback rilis aplikasi hanya mengembalikan kode. Cadangkan database sebelum menjalankan migrasi.

## Pengembangan

| Direktori | Pemeriksaan sebelum mengirim perubahan |
| --- | --- |
| [backend/](backend/) | `npm run typecheck` → `npm test` → `npm run build` |
| [frontend/](frontend/) | `npm run lint` → `npm run build` |

Baca [aturan proyek](AGENTS.md) sebelum mengubah kode. Untuk menyesuaikan dasbor, lihat [daftar layanan](config/services.json) dan [contoh pintasan aplikasi](config/applications.example.json). Simpan pintasan pribadi di `config/applications.json`.

**Panduan lanjutan** &nbsp; [Fitur dasbor](DASHBOARD_GUIDE.md) · [Deploy dan rollback melalui GitHub](docs/DEPLOYMENT-GITHUB.md) · [phpMyAdmin](deploy/phpmyadmin/README.md) · [HTTPS dengan Caddy](deploy/caddy/README.md)
