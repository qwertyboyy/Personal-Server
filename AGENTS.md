# Aturan kerja proyek NIFSERVER

Berlaku untuk seluruh repository. Ikuti juga aturan tambahan di direktori yang
diubah, termasuk `frontend/AGENTS.md` untuk pekerjaan frontend.

## Rujukan dan fakta infrastruktur

- Baca [inventaris infrastruktur](docs/INFRASTRUKTUR.md) sebelum mengubah
  alamat, port, path, service, proxy, atau deployment.
- Baca [panduan operasional](docs/OPERASIONAL.md) untuk update, verifikasi,
  backup, dan pemulihan. Instalasi Apache panel dijelaskan di `doc.md`.
- Server memakai Wi-Fi. IP lokal Wi-Fi, subnet, IP publik, dan akun Linux
  aktif belum diverifikasi dari server; jangan mengarang nilainya atau
  mengambil IP komputer pengembangan sebagai IP server.
- File dalam `deploy/` adalah template/installer, bukan bukti konfigurasi
  yang sedang aktif. Verifikasi service dan listener sebelum perubahan server.
- Apache dan Nginx adalah pilihan proxy berbeda untuk port 8088. Jangan
  memasang keduanya pada alamat dan port yang sama.

## Batas perubahan

- Kerjakan perubahan sesuai permintaan; pertahankan perubahan lokal pengguna.
- Monitoring sistem tetap read-only. Aksi hosting hanya untuk unit aplikasi
  terkelola melalui validasi ID, argumen tetap, dan polkit yang dibatasi.
- Jangan menambah terminal web, eksekusi shell bebas, sudo untuk backend,
  atau menjalankan build/aplikasi sebagai root.
- Pertahankan binding loopback frontend, API, gateway, dan aplikasi hosting.
  Jangan membuka port router/firewall atau mengganti jaringan Wi-Fi tanpa
  instruksi yang mencakup perubahan tersebut.
- Jangan mengubah layanan SSH, WebDAV/Apache, Samba, Netdata, atau tunnel
  `drive.nifserver.cloud` sebagai efek samping perubahan dashboard.
- Hindari perubahan destruktif dan penimpaan konfigurasi aktif. Backup file
  terkait sebelum perubahan server yang memang diminta.

## Kode, data, dan secret

- Kode dashboard deploy: `/opt/nifserver`; secret dashboard:
  `/etc/nifserver`; data hosting: `/srv/nifhost`; state aplikasi:
  `/var/lib/nifhost/<id>`. Jangan mencampur fungsi direktori tersebut.
- Jangan memakai `/srv/shared` untuk kode deploy, secret, atau backup privat.
- Jangan commit `.env`, konfigurasi koneksi MySQL aktif, token, cookie,
  private key, database, atau isi `apps/<id>/secrets/`.
- Jangan mencetak nilai secret saat audit/debug. Dokumentasikan nama variabel,
  lokasi, dan izin file saja; gunakan placeholder pada contoh.
- Pertahankan validasi input, sanitasi log, pembatasan upload, anti-SSRF,
  autentikasi, dan sandbox hosting saat mengubah fitur terkait.
- Gunakan npm dan pertahankan lockfile. Jangan mengedit hasil build,
  `node_modules`, registry/routing hosting, atau rilis aktif secara manual.

## Validasi dan dokumentasi

- Backend: jalankan `npm run typecheck`, `npm test`, dan `npm run build`
  dari `backend/` untuk perubahan backend yang relevan.
- Frontend: jalankan `npm run lint` dan `npm run build` dari `frontend/`
  untuk perubahan frontend yang relevan; baca panduan Next.js lokal sesuai
  `frontend/AGENTS.md` sebelum menulis kode frontend.
- Perubahan dokumentasi saja cukup diperiksa tautan, konsistensi dengan
  konfigurasi sumber, dan `git diff --check`.
- Jangan mengklaim deployment, test Ubuntu, atau akses domain berhasil
  hanya berdasarkan pemeriksaan lokal. Sebutkan pemeriksaan yang belum dilakukan.
- Bila port/path/domain/env berubah, perbarui dokumentasi dan template terkait
  bersama perubahan kode. Jangan menyimpan konfigurasi aktif berisi secret.
- Laporan akhir mencantumkan file yang berubah, hasil verifikasi, asumsi yang
  tersisa, dan perintah `sudo` yang perlu dijalankan bila ada.
