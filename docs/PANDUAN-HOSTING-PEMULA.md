# Panduan Hosting NIFSERVER untuk Pemula

**Dari menyiapkan proyek sampai website bisa dibuka**<br>
Versi: 5 November 2026<br>
Runtime: Website statis, React/Vite, Next.js, Node.js/Express/API, Laravel, dan PHP.

Panduan ini mengikuti kode Hosting Manager pada proyek NIFSERVER ini. Fitur yang terlihat di dashboard tetap membutuhkan komponen server yang sudah terpasang. Nama domain, ID, nama database, dan password pada contoh harus disesuaikan dengan aplikasi Anda.

## Daftar isi

1. Istilah dan cara menggunakan panduan
2. Memilih runtime
3. Persiapan server oleh administrator
4. Menyiapkan file dan ZIP
5. Membuat aplikasi di dashboard
6. Mengatur Environment dan secret
7. Hosting website statis
8. Hosting React/Vite
9. Hosting Next.js
10. Hosting Node.js/Express/API
11. Hosting Laravel
12. Hosting PHP biasa
13. Menyiapkan database
14. Menghubungkan domain dan HTTPS
15. Deploy melalui GitHub
16. Update, restart, dan rollback
17. Mencari penyebab error
18. Daftar pemeriksaan sebelum dibagikan

## 1. Istilah dan cara menggunakan panduan

**Hosting** adalah menaruh website di server agar dapat diakses orang lain. **Deploy** adalah proses mengirim versi aplikasi ke server, menyiapkannya, lalu mengaktifkannya.

| Istilah | Arti sederhana | Contoh |
| --- | --- | --- |
| Runtime | Jenis aplikasi yang akan dijalankan | Laravel atau Next.js |
| Source/kode sumber | File proyek yang masih perlu disiapkan | `src/`, `package.json`, `artisan` |
| Build | Mengolah kode menjadi versi siap pakai | `npm run build` |
| Dependency | Paket tambahan yang dibutuhkan aplikasi | Express, React, paket Composer |
| Folder output | Tempat hasil build | `dist` |
| File entry | File pertama yang dijalankan aplikasi Node | `dist/server.js` |
| Document root | Folder yang isinya boleh dilayani ke pengunjung | `public` pada Laravel |
| Domain | Nama alamat website | `toko.example.com` |
| Environment | Pengaturan di luar kode aplikasi | URL API, konfigurasi email |
| Secret | Pengaturan rahasia | Password database, token privat |
| Database | Tempat menyimpan data terstruktur | Akun pengguna, pesanan |
| Migrasi | Kode untuk membuat atau mengubah tabel database | Membuat tabel `users` |
| Health path | Alamat untuk memeriksa apakah aplikasi siap | `/health` |
| Rilis | Satu salinan versi aplikasi hasil deploy | Versi sebelum/sesudah update |
| Rollback | Kembali ke rilis kode sebelumnya | Memulihkan website setelah update gagal |

Ada tiga tempat kerja yang berbeda:

1. **Komputer lokal/laptop:** menyiapkan kode, mencoba build, dan membuat ZIP. Perintah PowerShell hanya dijalankan di sini jika Anda memakai Windows.
2. **Dashboard lewat browser:** membuat aplikasi, mengatur konfigurasi, upload, deploy, dan membaca log.
3. **Terminal server lewat SSH:** instalasi komponen server dan pemeriksaan administrator. Perintah `sudo` pada panduan ini dijalankan di server Ubuntu.

Baca bagian 2, 4, 5, dan 6 terlebih dahulu. Setelah itu ikuti bagian runtime Anda. Jika aplikasi membutuhkan database atau domain publik, lanjutkan ke bagian 13 dan 14. Bagian 3 khusus administrator server; pengguna biasa dapat meminta administrator menyiapkannya.

## 2. Memilih runtime

Lihat isi folder proyek Anda, kemudian cocokkan dengan tabel ini.

| Isi atau jenis proyek | Pilih di dashboard | Yang dikirim |
| --- | --- | --- |
| Sudah ada `index.html`, CSS, JS, gambar | Website statis (HTML/CSS/JS) | File siap ditampilkan |
| React/Vite; ada `package.json` dan script build | React / Vite | Source proyek |
| Ada dependency `next` di `package.json` | Next.js | Source proyek Next.js |
| Express, API, atau server Node | Node.js / Express / API | Source beserta entry JavaScript atau script build |
| Ada `artisan`, `composer.json`, `public/index.php` | Laravel | Source Laravel tanpa `vendor` |
| Ada `index.php`, bukan Laravel | PHP | Source PHP |

**React bukan selalu Next.js.** Periksa `package.json`: proyek yang memakai Next.js harus dipilih sebagai Next.js. React/Vite menghasilkan file statis dan tidak otomatis menjalankan backend.

Jika aplikasi terdiri dari frontend React dan backend Express, buat **dua aplikasi hosting**. Contohnya `web-toko` di `toko.example.com` dan `api-toko` di `api.example.com`. Database dipasang pada backend. Next.js yang sudah memiliki fungsi server dalam proyek yang sama dapat di-host sebagai satu aplikasi.

## 3. Persiapan server oleh administrator

### 3.1 Pemeriksaan awal

Dokumentasi instalasi proyek menargetkan Ubuntu 24.04 dengan systemd. Mode simulasi pada Windows atau `MOCK_MODE=true` tidak menjalankan hosting sungguhan.

Di dashboard, buka **Hosting** dan lihat **Prasyarat server**. Jangan lanjut ke deploy aplikasi dinamis jika builder, gateway, atau runtime yang dibutuhkan belum tersedia.

Di terminal server, administrator dapat memeriksa:

```bash
cat /etc/os-release
systemctl --version
/usr/bin/node --version
npm --version
git --version
```

Untuk Laravel/PHP, periksa juga:

```bash
/usr/bin/php -v
composer --version
php -m
```

Versi PHP, Node, Composer, dan extension harus memenuhi kebutuhan proyek. Tidak ada satu versi PHP yang pasti cocok untuk semua proyek. Contohnya, dependency yang meminta PHP `>=8.4.1` tidak bisa dipasang pada PHP 8.3.

### 3.2 Memasang atau memperbarui komponen hosting

Jika source dashboard ada di `/opt/nifserver` dan user backend adalah `nifserver`, jalankan:

```bash
cd /opt/nifserver
sudo bash deploy/hosting/install.sh nifserver
sudo systemctl restart nifserver-backend
```

Ganti path dan user jika instalasi server berbeda. Installer memasang skrip runtime, unit build/aplikasi/migrasi, serta izin dashboard. Jalankan setelah source dashboard yang sesuai sudah tersedia di server. Pembaruan source saja belum tentu memperbarui skrip yang terpasang di `/usr/local/lib/nifhost`.

Verifikasi gateway dan komponen migrasi:

```bash
curl -fsS http://127.0.0.1:8090/__nifhost/healthz
sudo systemctl cat nifmigrate@.service
sudo ls -l /usr/local/lib/nifhost/nifmigrate-run
```

Gateway seharusnya memberikan respons berhasil. Komponen migrasi harus tersedia sebelum mengaktifkan migrasi otomatis Laravel.

### 3.3 Batas platform yang perlu dipahami

- Build JavaScript memakai npm. Perintah build/start bebas, Docker, pnpm, dan yarn belum disediakan sebagai pilihan umum.
- Laravel/PHP saat ini menggunakan server bawaan PHP dengan dua worker. Untuk trafik tinggi, administrator perlu merencanakan runtime yang sesuai di luar pengaturan dasar ini.
- Database lokal menggunakan localhost. Jangan mengasumsikan database di IP jaringan lokal lain bisa diakses karena sandbox membatasi jaringan privat.
- File rilis aplikasi dinamis bersifat read-only. File pengguna yang harus bertahan disimpan pada direktori state aplikasi, bukan source rilis.
- Queue worker dan scheduler Laravel tidak otomatis dijalankan oleh deploy website. Administrator perlu menyiapkannya terpisah jika aplikasi membutuhkannya.
- Resource build dan runtime dibatasi. Proyek besar mungkin membutuhkan penyesuaian oleh administrator.

## 4. Menyiapkan file dan ZIP

### 4.1 Kenali root proyek

Root proyek adalah folder yang berisi manifest utama, bukan selalu folder bernama `src`.

Untuk Node/Vite/Next.js, `package.json` sebaiknya langsung terlihat saat ZIP dibuka. Untuk Laravel, `artisan` dan `composer.json` sebaiknya langsung terlihat. Dashboard dapat melepas satu folder pembungkus pada ZIP, tetapi struktur langsung di root lebih mudah diperiksa.

Untuk monorepo dengan folder `frontend` dan `backend`, siapkan sumber masing-masing aplikasi. Dashboard belum menyediakan pengaturan working directory monorepo umum. Pastikan file bersama yang dibutuhkan tetap ikut dalam sumber deploy.

### 4.2 File yang disertakan

| Runtime | File/folder yang biasanya diperlukan |
| --- | --- |
| Statis | `index.html`, CSS, JS, gambar, font, dan aset pendukung |
| Vite | `package.json`, `package-lock.json`, `index.html`, `src`, `public` jika ada, konfigurasi Vite/TypeScript |
| Next.js | `package.json`, lockfile, `app`/`pages`/`src`, `public` jika ada, konfigurasi Next/TypeScript |
| Node | Manifest, lockfile, source, konfigurasi build, file yang dibaca aplikasi |
| Laravel | `artisan`, `composer.json`, `composer.lock`, `app`, `bootstrap`, `config`, `database`, `public`, `resources`, `routes`, struktur `storage`, manifest frontend jika ada |
| PHP | Source PHP, folder publik, konfigurasi aplikasi tanpa secret, manifest/lock Composer jika digunakan |

### 4.3 File yang tidak dimasukkan

Jangan sertakan `.git`, `node_modules`, `.env` atau `.env.production` yang berisi kredensial, log lama, backup database, serta ZIP deploy sebelumnya. Untuk Laravel/PHP berbasis Composer, jangan sertakan `vendor`; biarkan server memasang dependency dari lockfile.

Dashboard memang melewati `.git`, `node_modules`, dan `.env*` kecuali `.env.example`. **Folder `vendor` belum otomatis dilewati oleh kode saat panduan ini dibuat**, sehingga Anda harus mengeluarkannya sendiri. Ini membantu mencegah masalah ownership/permission dari dependency yang ikut di-upload.

Untuk source Next.js, jangan sertakan `.next`. Untuk Node TypeScript, hasil `dist` boleh tidak disertakan jika build server memang menghasilkannya. Untuk runtime statis, hasil build justru merupakan file yang akan di-upload.

Laravel: jangan mengirim cache konfigurasi dari komputer lokal seperti `bootstrap/cache/config.php`, file penanda development `public/hot`, log lama, atau data upload pengguna. Pertahankan struktur folder yang dibutuhkan proyek.

### 4.4 Membuat ZIP di Windows

Cara termudah: buat folder salinan khusus deploy, masukkan file yang diperlukan, pilih seluruh isinya, lalu gunakan menu kompresi ZIP. Periksa ZIP dengan membukanya sebelum upload.

Alternatif PowerShell berikut dijalankan **di root proyek aplikasi yang akan di-host**, bukan otomatis di root dashboard:

```powershell
$excluded = @(
    'vendor', 'node_modules', '.git', '.next',
    'coverage', 'deploy-source.zip'
)
$source = Get-ChildItem -Force | Where-Object {
    $_.Name -notin $excluded -and $_.Name -notlike '.env*'
}
Compress-Archive -LiteralPath $source.FullName `
    -DestinationPath deploy-source.zip -Force
```

Contoh ini mengecualikan `.env.example` juga; file contoh tersebut opsional saat deploy. `Compress-Archive` dapat melewatkan hidden files/folders. Jika proyek membutuhkan file tersembunyi tertentu, gunakan aplikasi ZIP yang menyertakannya dan periksa isi arsip. Pengecualian contoh hanya berlaku pada tingkat root; jangan menyimpan secret di subfolder.

## 5. Membuat aplikasi di dashboard

1. Login ke dashboard dan buka **Hosting**.
2. Periksa **Prasyarat server**.
3. Pilih **Aplikasi baru** atau tombol pembuatan aplikasi yang tersedia.
4. Isi nama yang mudah dikenali, misalnya `Website Toko`.
5. Gunakan ID singkat, misalnya `web-toko`, `api-toko`, atau `wawancara`.
6. Pilih runtime menggunakan bagian 2.
7. Pilih sumber **Upload** atau **GitHub**.
8. Isi domain yang Anda miliki jika diminta. Tulis hostname saja, misalnya `toko.example.com`, tanpa `https://` atau path.
9. Buat konfigurasi aplikasi terlebih dahulu tanpa memilih ZIP jika perlu mengisi environment/database sebelum deploy pertama.
10. Buka halaman detail aplikasi dan selesaikan konfigurasi runtime, database, serta environment.
11. Upload sumber atau picu deploy GitHub melalui bagian deploy pada **Ringkasan**.
12. Buka **Deployment** untuk melihat proses sampai selesai.

**Gunakan ID 3–24 karakter pada konfigurasi runtime saat ini.** Form mengizinkan sampai 32 karakter, tetapi unit aplikasi dan migrasi membentuk user `nifapp-<id>`. ID yang terlalu panjang dapat menyebabkan systemd gagal membuat user dinamis. Bagian 17 menjelaskan penanganan aplikasi lama dengan ID panjang.

Tab pada detail aplikasi:

| Tab | Digunakan untuk |
| --- | --- |
| Ringkasan | Melihat status, deploy, dan kontrol proses |
| Deployment | Membaca log, melihat riwayat, dan rollback |
| Domain | Mengatur hostname dan melihat kesiapan akses publik |
| Environment | Mengisi konfigurasi dan secret |
| Database | Menghubungkan/membuat database dan migrasi Laravel |
| Pengaturan | Sumber, output/entry, health path, token GitHub, pengaturan lain |

Build selesai belum berarti deploy selesai. Tunggu migrasi jika aktif, aktivasi, dan health check. Keberhasilan akhir harus terlihat pada status deployment.

## 6. Mengatur Environment dan secret

### 6.1 Mengisi satu variabel

1. Buka **Environment** pada aplikasi yang tepat.
2. Tambah baris variabel.
3. Isi nama pada kolom key, misalnya `APP_URL`.
4. Isi nilai saja, misalnya `https://toko.example.com`.
5. Centang **Secret** jika nilainya password atau token privat.
6. Klik **Simpan**.

Jangan menempelkan seluruh file `.env` ke satu kolom. Satu baris dashboard mewakili satu variabel. Jangan tambahkan tanda kutip luar seperti pada file `.env`; untuk nama aplikasi cukup isi `Website Toko`. Nilai multiline tidak didukung.

### 6.2 Kapan perubahan berlaku?

| Jenis pengaturan | Cara menerapkan |
| --- | --- |
| Pengaturan runtime Node/Next/Laravel/PHP | Restart aplikasi; atau deploy ulang |
| `VITE_*` atau `NEXT_PUBLIC_*` yang masuk hasil build | Deploy ulang dengan build baru |
| File statis yang sudah dibuild di laptop | Build ulang di laptop, lalu upload hasil baru |
| Koneksi database untuk migrasi deploy berikutnya | Simpan sebelum memulai deploy |

Secret tersedia saat runtime, bukan tahap build. Jangan membuat build bergantung pada password database production. Jika Next.js melakukan query database saat prerender, pengembang perlu menyesuaikan cara render atau proses build.

Nilai yang dipakai kode browser dapat dilihat pengunjung. Jangan menaruh password database pada `VITE_*` atau `NEXT_PUBLIC_*`.

Jangan mengisi `PORT`, `HOST`, `PATH`, `STATE_DIRECTORY`, `NIF_*`, atau variabel sistem lain yang dicadangkan. Dashboard mengaturnya sendiri.

Jika tab Database digunakan, hindari variabel koneksi duplikat di Environment. Kode dashboard menerapkan Environment sesudah konfigurasi Database sehingga nilai manual dapat menimpanya. Periksa juga `DB_URL` jika proyek Laravel Anda menggunakannya.

## 7. Hosting website statis

### 7.1 Kapan digunakan?

Gunakan untuk HTML/CSS/JavaScript siap pakai, landing page, dokumentasi statis, atau hasil build frontend yang sudah dibuat di laptop. Runtime ini tidak menjalankan PHP, server Node, atau perintah build.

### 7.2 Siapkan folder

```text
website/
  index.html
  css/style.css
  js/app.js
  images/logo.png
```

Buka `index.html` untuk memeriksa tampilan dasar. Pastikan penulisan huruf besar/kecil nama file dan link cocok; server Linux membedakan `Logo.png` dan `logo.png`.

### 7.3 Deploy

1. Buat aplikasi dengan runtime **Website statis (HTML/CSS/JS)**.
2. Pilih upload.
3. Gunakan pilihan **Folder**, beberapa **File**, satu `index.html`, atau ZIP sesuai sumber Anda.
4. Sertakan semua aset yang digunakan. Satu HTML tanpa folder gambarnya dapat menghasilkan tampilan rusak.
5. Mulai deployment dan tunggu status berhasil.
6. Hubungkan domain mengikuti bagian 14.
7. Buka domain, periksa gambar, menu, link, dan tampilan ponsel.

Dashboard mencari `index.html` di root, `dist`, `build`, atau satu subfolder yang tidak ambigu dalam batas deteksi. Agar mudah, upload folder yang langsung berisi `index.html` dan asetnya.

**Tanda berhasil:** halaman dan semua aset tampil, tidak ada request aset gagal pada browser. Jika situs memanggil API eksternal, uji juga fitur yang mengambil data.

## 8. Hosting React/Vite

### 8.1 Persiapan lokal

Periksa `package.json`. Harus ada script build yang sesuai, misalnya:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

Ini hanya contoh bagian manifest; jangan mengganti seluruh `package.json` dengan potongan ini. Pertahankan dependency dan langkah TypeScript yang sudah digunakan proyek.

Di terminal lokal, dari root proyek:

```bash
npm ci
npm run build
```

`npm ci` membutuhkan `package-lock.json`. Jika proyek belum memiliki lockfile npm, pengembang perlu menyiapkannya dengan `npm install`, menguji hasilnya, lalu menyertakan manifest dan lockfile tersebut.

Build Vite biasanya menghasilkan `dist/index.html`. Jika proyek mengubah lokasi output, catat nama folder sebenarnya.

### 8.2 Konfigurasi dashboard

1. Buat aplikasi runtime **React / Vite**.
2. Pada pengaturan output, isi `dist`, atau lokasi hasil build proyek.
3. Jika frontend memakai API, tambahkan environment yang benar-benar dibaca kode, misalnya `VITE_API_URL=https://api.example.com`.
4. Simpan environment sebagai non-secret agar tersedia saat build.
5. Upload source beserta `package.json` dan `package-lock.json`, tanpa `node_modules`.
6. Deploy. Server memasang dependency lalu menjalankan `npm run build`.
7. Setelah berhasil, buka domain dan uji halaman utama, halaman dalam, serta refresh langsung di halaman dalam.

Contoh konfigurasi:

| Pengaturan | Nilai contoh |
| --- | --- |
| ID | `web-toko` |
| Runtime | React / Vite |
| Folder output | `dist` |
| Domain | `toko.example.com` |
| Database | Tidak ada; database milik backend |

Jika hasil build sebenarnya `build`, gunakan folder itu. Periksa kompatibilitas proyek dengan perintah build npm yang tersedia.

### 8.3 Alternatif tanpa build server

Build di laptop, lalu pilih runtime **Website statis** dan upload isi folder `dist`. Environment frontend harus sudah benar ketika build lokal dilakukan. Mengubah Environment dashboard tidak mengubah file JavaScript yang sudah jadi.

Jika data tidak tampil, periksa URL API. `localhost` di browser pengunjung mengarah ke komputer pengunjung, bukan server hosting. Backend dengan domain berbeda juga harus mengizinkan origin frontend melalui CORS.

## 9. Hosting Next.js

### 9.1 Persiapan lokal

Pastikan `package.json` memiliki dependency `next` dan script build, biasanya `next build`. Uji:

```bash
npm ci
npm run build
```

Siapkan source tanpa `.next`, `node_modules`, dan `.env`. Jangan hanya mengirim folder `src`.

### 9.2 Konfigurasi dan deploy

1. Buat aplikasi dengan runtime **Next.js** dan ID singkat, misalnya `portal`.
2. Isi environment sebelum deploy pertama. Nilai `NEXT_PUBLIC_*` tersedia untuk browser; rahasia hanya dipakai kode server saat runtime.
3. Jika memakai database, siapkan tab Database dan pastikan driver/kode Next.js membaca variabel yang diberikan.
4. Atur health path ke halaman atau endpoint yang benar-benar tersedia, misalnya `/` atau `/api/health` yang dibuat pengembang.
5. Upload source atau deploy dari GitHub.
6. Tunggu install dependency, build, start, dan health check.
7. Buka domain dan uji halaman, login, API, serta fitur database jika digunakan.

Launcher menjalankan `next start` pada port internal yang diberikan dashboard. Jangan mematok port sendiri. Hasil build yang diperiksa adalah `.next/BUILD_ID`.

Runtime ini mengikuti build Next.js biasa yang dapat dijalankan dengan `next start`. Jangan mengasumsikan folder standalone atau konfigurasi static export otomatis cocok dengan launcher. Untuk static export, gunakan runtime statis dengan hasil export yang sudah diuji.

### 9.3 Hal yang sering membuat gagal

- Build mencoba membaca database dengan secret runtime yang belum tersedia: ubah strategi render/build bersama pengembang.
- Setelah mengubah `NEXT_PUBLIC_*`, hanya melakukan restart: lakukan build/deploy ulang.
- Build kehabisan memori: minta administrator memeriksa batas builder dan kapasitas server.
- Halaman health path tidak tersedia: perbaiki health path di Pengaturan.

## 10. Hosting Node.js/Express/API

### 10.1 Persiapan proyek

Aplikasi harus membaca `process.env.PORT` dan mendengarkan di `127.0.0.1`. Berikut contoh lengkap entry Express untuk proyek dengan `"type": "module"` dan dependency `express` yang sudah terpasang:

```js
import express from "express";

const app = express();
app.use(express.json());
app.get("/health", (_req, res) => {
  res.status(200).json({ status: "ok" });
});

const port = Number(process.env.PORT);
if (!Number.isInteger(port) || port < 1) {
  throw new Error("PORT belum diatur");
}
app.listen(port, "127.0.0.1");
```

Untuk percobaan lokal, atur `PORT` di terminal lokal; jangan menambahkannya ke Environment dashboard karena platform sudah mengaturnya.

### 10.2 Tentukan entry dan build

| Jenis proyek | File entry di dashboard | Build |
| --- | --- | --- |
| JavaScript langsung | `server.js` atau entry sebenarnya | Opsional |
| TypeScript | `dist/server.js` atau hasil kompilasi sebenarnya | Wajib menghasilkan JavaScript |

Launcher menjalankan **`node <file-entry>`**, bukan script `npm start`. Menulis script start saja belum menentukan entry hosting. Isi File entry secara eksplisit agar mudah diperiksa.

Dependency yang diperlukan saat aplikasi berjalan harus berada pada `dependencies`. Builder menghapus `devDependencies` setelah build. Contohnya, driver database yang dibutuhkan runtime tidak boleh hanya ada di `devDependencies`.

### 10.3 Deploy

1. Uji install dan build lokal jika ada build script.
2. Buat aplikasi runtime **Node.js / Express / API**.
3. Isi **File entry**, misalnya `dist/server.js`.
4. Isi **Health path** menjadi `/health` jika menggunakan contoh di atas.
5. Simpan environment aplikasi dan koneksi Database jika diperlukan.
6. Upload source tanpa `node_modules`, lalu deploy.
7. Builder memasang dependency, menjalankan build jika tersedia, kemudian memangkas dependency development.
8. Buka `https://api.example.com/health`. Hasil contoh adalah `{"status":"ok"}`.
9. Uji satu endpoint bisnis, bukan hanya endpoint health.

Untuk frontend dan API berbeda domain, pengembang harus menerapkan CORS pada backend. Menambah variabel `FRONTEND_URL` saja tidak mengaktifkan CORS jika kode tidak membacanya.

### 10.4 Migrasi dan file pengguna

Dashboard belum menyediakan tombol migrasi umum untuk Prisma, Sequelize, atau ORM Node lain. Minta pengembang/administrator menentukan prosedur migrasi sesuai proyek sebelum aplikasi digunakan. Jangan mengasumsikan build dapat terhubung ke database lokal production.

File pengguna harus ditulis ke state persisten, misalnya subfolder `uploads` di lokasi `process.env.STATE_DIRECTORY`. Kode aplikasi harus membuat subfolder itu dan memakai lokasinya. Jangan menulis ke folder source rilis karena read-only dan berganti pada deploy berikutnya.

## 11. Hosting Laravel

### 11.1 Siapkan source

Pastikan ZIP berisi `artisan`, `composer.json`, `composer.lock`, `public/index.php`, serta source dan konfigurasi proyek. Jika memakai Vite, sertakan `package.json`, lockfile, resource frontend, dan konfigurasi Vite.

Jangan sertakan `vendor`, `node_modules`, `.env`, `public/hot`, cache konfigurasi lokal, dan log lama. Jangan memakai folder storage dari laptop sebagai cara memindahkan data pengguna production.

Di komputer pengembang, uji sesuai kebutuhan proyek:

```bash
composer install
npm ci
npm run build
```

Perintah npm hanya diperlukan jika proyek memiliki frontend/build npm. Versi PHP server harus cocok dengan dependency pada `composer.lock`. Server menjalankan `composer install --no-dev`, sehingga paket production tidak boleh bergantung pada paket development.

### 11.2 Buat aplikasi dan isi Environment

1. Buat aplikasi runtime **Laravel**, misalnya ID `wawancara`.
2. Jangan deploy dulu jika database/environment belum siap.
3. Buka **Environment** dan periksa nilai berikut:

| Key | Nilai contoh | Secret? |
| --- | --- | --- |
| `APP_NAME` | `Aplikasi Wawancara` | Tidak |
| `APP_ENV` | `production` | Tidak |
| `APP_DEBUG` | `false` | Tidak |
| `APP_URL` | `https://wawancara.example.com` | Tidak |
| `LOG_CHANNEL` | `stderr` | Tidak |
| `APP_KEY` | Sudah dibuat otomatis dashboard | Ya |

Pertahankan `APP_KEY` yang sudah ada. Mengganti key pada aplikasi yang telah menyimpan data terenkripsi dapat membuat data tersebut tidak bisa dibaca. Jika memindahkan aplikasi lama, pengembang perlu menentukan apakah key lama harus dipertahankan sebelum deploy pertama.

Tambahkan konfigurasi dari `.env.example` yang benar-benar dipakai aplikasi, seperti SMTP, session, cache, dan queue. Nama variabel mengikuti versi dan konfigurasi proyek; dashboard tidak otomatis mengisi semua kebutuhan Laravel.

Untuk aplikasi sederhana tanpa worker terpisah, pengembang dapat memilih `QUEUE_CONNECTION=sync` bila perilaku sinkron cocok. Jika aplikasi memerlukan antrean background, worker harus disiapkan terpisah. Jangan sekadar memilih driver database tanpa menyiapkan worker dan tabel yang diperlukan.

### 11.3 Siapkan database sebelum deploy

1. Ikuti bagian 13 untuk membuat database terkelola atau menyiapkan koneksi manual.
2. Untuk manual, pastikan user benar-benar dibuat di MySQL; mengisi form koneksi saja tidak membuat akun.
3. Tes login database dari server dengan kredensial aplikasi.
4. Simpan password pada tab Database, bukan dalam ZIP.
5. Hapus konfigurasi koneksi duplikat di Environment yang menimpa tab Database.
6. Untuk database yang sudah berisi data, buat backup sebelum migrasi.
7. Aktifkan **Jalankan migrasi otomatis sebelum setiap deploy** jika migrasi memang ingin dijalankan.

### 11.4 Deploy dan periksa hasil

1. Upload ZIP source atau picu deploy GitHub.
2. Tunggu `composer install` selesai.
3. Jika ada script build frontend, tunggu `npm ci` dan `npm run build` selesai.
4. Jika migrasi otomatis aktif, dashboard menjalankan `php artisan migrate --force --no-interaction` sebelum aktivasi.
5. Tunggu status deployment berhasil dan health check lolos.
6. Buka domain, lalu uji login, baca/tulis database, aset CSS/JS, dan upload jika ada.

Document root Laravel adalah `public`. Dashboard menjalankan PHP melalui `/usr/bin/php`, sehingga mengganti PHP-FPM saja tidak mengganti PHP aplikasi ini.

Laravel storage diarahkan ke penyimpanan persisten aplikasi. Jika aplikasi perlu menampilkan file upload melalui `public/storage`, pastikan mekanisme publikasi/serving file tersebut disiapkan pengembang dan administrator. Jangan mengasumsikan `storage:link` otomatis dijalankan; source dengan symlink juga ditolak oleh pemeriksaan deployment.

### 11.5 Mengapa `.env` di ZIP tidak berlaku?

Dashboard melewati file `.env` saat upload dan memasok konfigurasi sebagai environment proses. Gunakan tab **Environment** dan **Database**. Laravel dapat membaca environment tersebut tanpa file `.env` production di folder rilis.

Jika aplikasi sukses build tetapi gagal migrasi, jangan mengulang upload terus-menerus. Baca error migrasi melalui bagian 17. Build, migrasi, dan aktivasi adalah tahap yang berbeda.

## 12. Hosting PHP biasa

### 12.1 Siapkan proyek

Jika semua file publik ada di root:

```text
proyek-php/
  index.php
  assets/style.css
```

Gunakan **Document root** `.` (satu titik). Jika proyek memisahkan folder publik:

```text
proyek-php/
  public/index.php
  public/assets/style.css
  src/
  composer.json
  composer.lock
```

Gunakan Document root `public`. Folder tersebut harus memiliki `index.php` atau `index.html` sesuai pemeriksaan runtime. Gunakan folder publik khusus jika proyek memiliki file internal.

### 12.2 Konfigurasi dan deploy

1. Buat aplikasi dengan runtime **PHP**.
2. Isi Document root sesuai struktur proyek.
3. Masukkan environment dan database jika digunakan.
4. Pastikan kode membaca environment, misalnya melalui `getenv('DB_HOST')`, bukan hanya mengandalkan file `.env` lokal.
5. Jika ada `composer.json`, sertakan manifest dan lockfile tanpa `vendor`. Server akan menjalankan Composer.
6. Upload ZIP source dan tunggu deploy berhasil.
7. Buka domain, periksa halaman, form, session, dan koneksi database.

Runtime PHP biasa tidak otomatis menjalankan npm build. Jika proyek PHP menggunakan aset frontend yang harus dibuild, bangun asetnya di laptop dan sertakan hasilnya, atau minta pengembang menyiapkan alur yang sesuai.

Runtime ini memakai server bawaan PHP, bukan Apache. Aturan `.htaccess` tidak diterapkan. Router platform melayani file publik yang ada dan meneruskan request lain ke `index.php`; proyek yang bergantung pada modul/aturan Apache khusus perlu disesuaikan.

Untuk upload yang persisten, kode PHP dapat membaca `getenv('STATE_DIRECTORY')` lalu memakai subfolder di dalamnya. Jangan menulis data penting ke folder rilis.

## 13. Menyiapkan database

### 13.1 Pilih jenis database

| Pilihan | Digunakan ketika | Yang perlu disiapkan |
| --- | --- | --- |
| Tidak ada | Situs tidak menyimpan data sendiri | Tidak perlu akun database |
| SQLite | Proyek mendukung database file | Driver, path persisten, dan schema |
| MySQL/MariaDB manual | Server dan akun dikelola administrator | Database, user, password, izin |
| MySQL terkelola dashboard | Fitur provisioning sudah disiapkan administrator | Klik pembuatan dari dashboard |
| PostgreSQL manual | Proyek memang menggunakan PostgreSQL | Server, database, role, password, izin |

Jangan mengganti database proyek hanya karena pilihan lain terlihat lebih mudah. Sesuaikan dengan kode dan migrasinya.

### 13.2 MySQL terkelola dashboard

1. Buka tab **Database**.
2. Isi **Nama database baru**, misalnya `tokoweb`.
3. Klik **Buat database MySQL**.
4. Tunggu berhasil. Dashboard membuat database, user aplikasi, dan password acak, lalu menyimpan koneksinya.
5. Gunakan konfigurasi yang ditampilkan; jangan mengarang user sendiri setelah provisioning.
6. Jalankan migrasi Laravel melalui deploy atau tombol migrasi jika ada rilis aktif.

Fitur ini membutuhkan konfigurasi admin MySQL pada server. Jika pembuatan ditolak, minta administrator memeriksa izin untuk nama database yang dipilih. Detail penyiapan admin ada pada `deploy/hosting/README.md`. Jangan memberi akun aplikasi akses root/global untuk mengatasi kegagalan provisioning.

Reset password database terkelola dilakukan lewat fitur **Reset password** agar kredensial yang disimpan dashboard ikut diperbarui. Setelah itu restart aplikasi. Penghapusan database adalah tindakan terpisah dari deploy dan dapat menghilangkan data.

### 13.3 MySQL manual: contoh untuk aplikasi baru

Bagian ini dikerjakan administrator di terminal server. Contoh memakai database `antrianwawancara`, user `appwawancara`, dan host lokal. Untuk akun/database yang sudah ada, periksa dulu; jangan membuat ulang atau mereset sembarangan.

Masuk sebagai administrator MySQL:

```bash
sudo env MYSQL_HISTFILE=/dev/null mysql
```

Jalankan SQL berikut dengan password baru yang kuat. Ganti placeholder; jangan memakai tulisan contoh sebagai password sebenarnya:

```sql
CREATE DATABASE antrianwawancara;
CREATE USER 'appwawancara'@'localhost'
IDENTIFIED BY 'GANTI_DENGAN_PASSWORD_BARU';
GRANT ALL PRIVILEGES ON antrianwawancara.*
TO 'appwawancara'@'localhost';
EXIT;
```

Hak tersebut hanya untuk database aplikasi ini. `FLUSH PRIVILEGES` tidak diperlukan setelah perintah manajemen akun tersebut.

Tes login melalui TCP sesuai koneksi aplikasi:

```bash
mysql --protocol=TCP -h 127.0.0.1 -P 3306 \
  -u appwawancara -p \
  -D antrianwawancara -e "SELECT CURRENT_USER(), DATABASE();"
```

Masukkan password saat diminta. Jika hasil menampilkan user dan database, isi tab Database dashboard:

| Kolom | Nilai contoh |
| --- | --- |
| Jenis | MySQL |
| Host | `127.0.0.1` |
| Port | `3306` |
| Nama database | `antrianwawancara` |
| User | `appwawancara` |
| Password | Password yang baru dibuat |

Klik **Simpan**. Menyimpan koneksi manual tidak membuat akun atau tabel. Akun dibuat oleh SQL/admin; tabel dibuat oleh migrasi atau impor data.

Jika login gagal, administrator dapat memeriksa tanpa menampilkan password/hash:

```bash
sudo mysql -e "SELECT User, Host, plugin FROM mysql.user WHERE User = 'appwawancara';"
```

Hasil kosong berarti akun tersebut tidak ditemukan. Jika akun ada, periksa host dan metode autentikasi sebelum mengganti password.

### 13.4 PostgreSQL manual

1. Administrator menyiapkan server PostgreSQL lokal, database, role login, password, serta izin schema sesuai proyek.
2. Tes koneksi dari terminal server menggunakan `psql` dan kredensial aplikasi.
3. Pilih PostgreSQL di tab Database, lalu isi host lokal, port biasanya `5432`, nama database, user, dan password yang sudah diuji.
4. Pastikan extension PHP atau driver Node sesuai PostgreSQL tersedia.
5. Jalankan migrasi sesuai framework.

Tombol **Buat database MySQL** tidak membuat database PostgreSQL. Konfigurasi role/schema berbeda menurut server, sehingga administrator perlu mengikuti instalasi PostgreSQL yang digunakan.

### 13.5 SQLite

Dashboard menyiapkan konfigurasi path persisten `/var/lib/nifhost/<id>/database.sqlite`. Proyek tetap memerlukan driver dan proses pembuatan file/schema dengan izin yang tepat. Memilih SQLite saja belum membuktikan file atau tabel sudah tersedia. Minta administrator memeriksa jika migrasi melaporkan file tidak ditemukan atau read-only.

### 13.6 Pemakaian database oleh kode

Dashboard memasok `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` bila terisi, serta `DATABASE_URL` sesuai konfigurasi. Pastikan kode/ORM membaca nama yang benar. Variabel seperti `MYSQL_USER` tidak otomatis menjadi alias `DB_USERNAME`.

Untuk aplikasi yang memakai URL koneksi lain seperti `DB_URL`, periksa konfigurasi proyek dan hindari URL lama berisi kredensial berbeda. Jangan pernah mengirim password atau URL berkredensial ke chat/log publik.

## 14. Menghubungkan domain dan HTTPS

Menambahkan domain di dashboard belum otomatis menjamin alamat publik berfungsi. Ada tiga hal yang harus cocok: DNS, jalur tunnel/proxy, dan domain yang terdaftar pada aplikasi.

### 14.1 Langkah pengguna dashboard

1. Tentukan hostname, misalnya `toko.example.com`.
2. Buka tab **Domain** aplikasi dan tambahkan hostname tersebut.
3. Baca status DNS dan tunnel/proxy yang ditampilkan.
4. Jika integrasi Cloudflare sudah disiapkan, gunakan fitur sinkronisasi yang tersedia.
5. Jika dikelola manual, minta administrator memasang routing domain sesuai petunjuk tab Domain.
6. Setelah siap, buka `https://toko.example.com`.

### 14.2 Langkah administrator

- **Cloudflare Tunnel:** hostname harus memiliki DNS dan ingress ke gateway hosting `http://127.0.0.1:8090`. Rule hostname harus diletakkan sebelum fallback `http_status:404`.
- **Caddy/reverse proxy:** DNS harus menuju alamat yang benar; proxy harus meneruskan request ke gateway dan mempertahankan header `Host`.
- Gateway bind ke loopback. Jangan menganggap port 8090 otomatis dapat dibuka dari internet.
- Jangan menimpa rule domain dashboard atau layanan server lain saat menambahkan hostname aplikasi.

Tes jalur lokal dari server, ganti domain contoh:

```bash
curl -i -H 'Host: toko.example.com' http://127.0.0.1:8090/
```

Jika tes lokal berhasil tetapi domain publik gagal, periksa DNS, tunnel/proxy, dan HTTPS. Jika tes lokal juga gagal, periksa rilis aktif, pemetaan domain, dan proses aplikasi terlebih dahulu.

## 15. Deploy melalui GitHub

1. Pastikan root repository berisi manifest dan source untuk aplikasi yang dipilih. Untuk monorepo, siapkan sumber deploy khusus sesuai bagian 4.
2. Buat aplikasi dengan sumber **GitHub**.
3. Isi URL HTTPS repository, misalnya `https://github.com/organisasi/proyek.git`.
4. Isi branch yang benar, misalnya `main`; jangan mengasumsikan semua repository memakai nama branch itu.
5. Untuk repository privat, siapkan token baca repository dan simpan di **Pengaturan → Token deploy GitHub**.
6. Isi environment, database, output/entry, dan health path sebelum deploy.
7. Picu deployment dari dashboard dan baca log sampai status berhasil.

Gunakan token dengan akses hanya ke repository yang diperlukan dan izin baca isi repository. Jangan menaruh token di URL atau source. Repository harus berada pada host yang diizinkan oleh konfigurasi server.

Saat kode berubah, push ke branch yang dikonfigurasi lalu deploy lagi dari dashboard. Auto-deploy webhook belum diimplementasikan pada kode saat panduan ini dibuat.

## 16. Update, restart, dan rollback

### 16.1 Memperbarui aplikasi

1. Uji perubahan di komputer pengembang.
2. Jika ada perubahan database/data, siapkan backup dan rencana migrasi.
3. Upload ZIP baru atau push ke GitHub lalu picu deploy.
4. Tunggu semua tahap selesai, termasuk migrasi dan health check.
5. Uji fitur utama dari domain publik.

Setiap deployment membuat rilis baru. Build gagal tidak mengganti rilis aktif. Jika aktivasi gagal health check, dashboard mencoba memulihkan rilis sebelumnya bila tersedia.

### 16.2 Kapan memakai Restart?

Gunakan **Restart** untuk aplikasi proses setelah perubahan environment runtime atau password database. Restart tidak mengambil kode baru dari GitHub dan tidak membuild ulang frontend. Untuk kode baru atau environment yang masuk bundle browser, lakukan deploy ulang.

### 16.3 Kapan memakai Rollback?

Jika rilis baru bermasalah, buka **Deployment**, pilih rilis sebelumnya yang masih tersedia, lalu gunakan tindakan rollback. Periksa kembali fitur setelah selesai.

Rollback mengembalikan kode, **bukan data atau schema database dan bukan otomatis mengembalikan environment**. Migrasi yang sudah dijalankan dapat tetap berlaku walaupun deployment gagal. Karena itu backup database dan migrasi yang kompatibel tetap diperlukan.

## 17. Mencari penyebab error

### 17.1 Baca tahap terakhir yang berhasil

| Tahap gagal | Yang diperiksa |
| --- | --- |
| Upload/ekstrak | ZIP, batas ukuran/jumlah file, symlink, struktur folder |
| Install Composer | Versi PHP, extension, lockfile, akses paket, permission |
| Install npm | Lockfile, registry, versi Node, resource |
| Build | Error source, environment build, lokasi output |
| Migrasi Laravel | Unit migrasi, koneksi database, schema/migrasi |
| Aktivasi/health check | Entry, port, startup, health path, dependensi runtime |
| Domain publik | DNS, tunnel/proxy, domain terdaftar, HTTPS |

Cari pesan error pertama yang relevan sebelum stack trace panjang. Pesan `warning` atau `Deprecation Notice` tidak selalu menghentikan proses. Contohnya, jika Composer dan Vite berakhir berhasil lalu migrasi gagal, fokuslah pada migrasi.

### 17.2 Membaca log server

Ganti `web-toko` dengan ID aplikasi sebenarnya. Jalankan di terminal server:

```bash
sudo journalctl -u nifbuild@web-toko.service -n 150 --no-pager
sudo journalctl -u nifapp@web-toko.service -n 150 --no-pager
sudo journalctl -u nifmigrate@web-toko.service -n 150 --no-pager
```

Gunakan unit yang sesuai tahap gagal. Unit statis/Vite tidak menjalankan proses `nifapp` sendiri. Untuk log mulai deployment tertentu, tambahkan waktu server yang sesuai, misalnya `--since '2026-11-05 05:00:00'`. Jangan mengirim seluruh file secret/runtime.env untuk meminta bantuan.

### 17.3 Error PHP tidak sesuai dependency

Contoh: dependency meminta PHP `>=8.4.1`, server masih 8.3.

Periksa `/usr/bin/php -v`. Administrator perlu memasang versi PHP CLI dan extension yang sesuai, atau pengembang menyesuaikan dependency/lockfile untuk versi target lalu mengujinya. Jangan menggunakan `--ignore-platform-reqs` untuk melewati ketidakcocokan runtime. Jangan langsung menjalankan `composer update` tanpa rencana pada server production.

### 17.4 `touch(): Utime failed` atau permission pada vendor

Periksa apakah `vendor` ikut dalam ZIP. Buat ulang ZIP tanpa `vendor` dan deploy ulang agar dependency dibuat oleh user builder. Jika Composer fallback dari unzip lalu instalasi selesai, peringatan unzip itu sendiri belum tentu penyebab kegagalan akhir. Jangan memperbaiki dengan `chmod -R 777`.

### 17.5 Migrasi gagal, tetapi `journalctl` menunjukkan `No entries`

Periksa apakah unit dan launcher tersedia:

```bash
sudo systemctl cat nifmigrate@.service
sudo ls -l /usr/local/lib/nifhost/nifmigrate-run
```

Jika belum tersedia, administrator menjalankan ulang installer hosting sesuai bagian 3, lalu restart backend dan deploy ulang. `No entries` saja tidak membuktikan penyebab database.

### 17.6 `Failed to spawn 'start' task: Invalid argument`

Salah satu penyebab pada konfigurasi ini adalah nama user dinamis terlalu panjang. `User=nifapp-%i` menambah tujuh karakter pada ID. Untuk aplikasi baru, gunakan ID maksimum 24 karakter.

Untuk aplikasi lama dengan ID panjang, administrator dapat membuat override **khusus kedua unit aplikasi tersebut**. Contoh untuk ID `portal-inventaris-cabang-barat`:

```bash
for unit in nifapp nifmigrate; do
  sudo mkdir -p "/etc/systemd/system/${unit}@portal-inventaris-cabang-barat.service.d"
  printf '[Service]\nUser=nifapp-inventaris-barat\n' |
    sudo tee "/etc/systemd/system/${unit}@portal-inventaris-cabang-barat.service.d/user.conf" >/dev/null
done
sudo systemctl daemon-reload
sudo systemctl reset-failed nifmigrate@portal-inventaris-cabang-barat.service
```

Contoh ini hanya untuk ID tersebut. Untuk aplikasi lain, pilih nama user pendek yang unik per aplikasi dan gunakan nama yang sama untuk `nifapp` serta `nifmigrate`. Jangan memakai satu user bersama untuk semua aplikasi.

### 17.7 MySQL `Access denied ... using password: NO`

Password tidak dikirim pada koneksi tersebut. Isi password pada tab Database, simpan, dan periksa Environment agar tidak ada `DB_PASSWORD` kosong atau URL lama yang menimpa konfigurasi. Deploy ulang setelah diperbaiki.

### 17.8 MySQL `Access denied ... using password: YES`

Password dikirim, tetapi autentikasi ditolak. Jalankan tes login TCP pada bagian 13 dengan user dan database yang sama.

- Jika tes langsung juga gagal, periksa keberadaan user, host akun, password, dan plugin autentikasi di MySQL. Hasil query user kosong berarti akun belum ada.
- Jika tes langsung berhasil, periksa kredensial yang disimpan dashboard dan konfigurasi `DB_PASSWORD`, `DATABASE_URL`, atau `DB_URL` yang menimpanya.
- Membuat password di dashboard belum tentu membuat akun MySQL. Koneksi manual dan pembuatan database terkelola adalah dua tindakan berbeda.

Jangan melakukan reset root MySQL untuk menyelesaikan password akun aplikasi.

### 17.9 Build berhasil tetapi health check gagal

Untuk Node, pastikan entry benar, dependency runtime masih tersedia setelah prune, aplikasi membaca `PORT`, dan bind ke `127.0.0.1`. Untuk framework lain, baca log startup aplikasi. Health path harus mengarah ke endpoint yang ada; jangan menggunakan `/health` jika proyek tidak membuatnya.

Respons 2xx/3xx serta 401/403 diterima oleh health check saat ini; 404/5xx gagal. Sebaiknya sediakan endpoint 200 yang menunjukkan aplikasi siap. Jangan sekadar mengganti path untuk menyembunyikan kegagalan database yang diperlukan aplikasi.

### 17.10 CSS, gambar, API, atau refresh halaman rusak

Periksa nama/path aset, hasil build, URL API, CORS, dan URL publik aplikasi. Untuk Laravel pastikan `public/hot` lokal tidak ikut, `APP_URL` benar, dan manifest/aset build tersedia. Untuk frontend, buka alat pengembang browser → Network/Console dan catat request yang gagal.

### 17.11 Data atau upload hilang setelah deploy

Periksa apakah aplikasi menulis ke source rilis. Pindahkan lokasi data ke state persisten dengan bantuan pengembang. Jangan menyimpan database SQLite atau upload pengguna hanya di dalam ZIP source.

## 18. Daftar pemeriksaan sebelum dibagikan

### Sebelum deploy

- [ ] Runtime sudah sesuai proyek.
- [ ] ID singkat dan tidak bertabrakan dengan aplikasi lain.
- [ ] Source/hasil build yang dikirim sesuai runtime.
- [ ] Manifest dan lockfile tersedia jika diperlukan.
- [ ] ZIP tidak memuat secret, `vendor`, atau dependency lokal yang tidak diperlukan.
- [ ] Versi PHP/Node dan extension sesuai kebutuhan proyek.
- [ ] Environment sudah disimpan sebelum build/deploy.
- [ ] Database benar-benar ada, user bisa login, dan izin sesuai.
- [ ] Backup tersedia untuk database/data yang sudah dipakai.
- [ ] Output/entry/document root dan health path sudah benar.

### Setelah deploy

- [ ] Status deployment akhir berhasil; bukan hanya build selesai.
- [ ] Domain dapat dibuka dengan HTTPS.
- [ ] Halaman utama dan halaman dalam bisa dibuka serta di-refresh.
- [ ] CSS, gambar, font, dan JavaScript tampil.
- [ ] Login/logout dan operasi baca/tulis database berjalan.
- [ ] API tidak lagi menunjuk ke localhost pada browser pengguna.
- [ ] Upload/file pengguna tetap tersedia setelah restart atau deploy percobaan yang aman.
- [ ] Queue/scheduler yang diperlukan sudah ditangani administrator.
- [ ] Lokasi backup dan langkah pemulihan diketahui.

## Referensi proyek

Dokumen ini disusun dari kontrak runtime dan fitur yang tersedia pada repository, terutama:

- `DASHBOARD_GUIDE.md` — kontrak platform untuk pengembang proyek lain.
- `deploy/hosting/README.md` — instalasi, domain, database terkelola, dan batas platform.
- `backend/src/hosting/runtimes.ts` — pilihan runtime, validasi source, dan output.
- `backend/runtime/builder.mjs` — perintah install/build yang benar-benar dijalankan.
- `backend/runtime/nifapp-run` dan `nifmigrate-run` — proses runtime dan migrasi.
- `backend/src/hosting/secrets.ts` — environment, database, dan urutan penimpaan konfigurasi.
- `deploy/hosting/*.service` — isolasi dan konfigurasi proses pada server.

Contoh pada dokumen ini tidak menyatakan server atau aplikasi sudah diuji online. Gunakan log deployment, tes koneksi, dan pengujian domain publik untuk memastikan hasil instalasi aktual.
