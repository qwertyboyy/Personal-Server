# Operasional NIFSERVER

Gunakan bersama [inventaris infrastruktur](INFRASTRUKTUR.md) dan
[aturan proyek](../AGENTS.md). Perintah berikut untuk Ubuntu server;
workspace Windows digunakan untuk pengembangan, bukan lokasi service production.

## Pemeriksaan awal tanpa mengubah konfigurasi

```bash
hostname
ip -br -4 address show
ip -4 route show default
sudo ss -ltnp
systemctl show nifserver-backend nifserver-frontend -p User -p Group -p WorkingDirectory
systemctl is-active nifserver-backend nifserver-frontend nifhost-gateway apache2 nginx cloudflared
git -C /opt/nifserver status --short
git -C /opt/nifserver log -1 --oneline
```

Service opsional yang belum dipasang dapat menghasilkan status nonaktif/tidak
ditemukan. Periksa listener port 8088 untuk mengetahui proxy yang benar-benar
aktif. Jangan mencetak isi environment atau kredensial untuk pemeriksaan ini.

## Update dashboard

Untuk instalasi yang sudah berupa clone Git, dengan port health check default
3000/3001 dan konfigurasi yang sesuai:

```bash
cd /
cd /opt/nifserver
sudo bash deploy/update-nifserver.sh
```

Updater mengambil `origin/main`, menyiapkan staging, menjalankan typecheck,
test/build backend serta lint/build frontend. Setelah lolos, updater menukar
direktori dan me-restart dua service dashboard. Jika pemeriksaan HTTP setelah
start gagal, skrip mencoba mengembalikan direktori versi sebelumnya.
Periksa output dan log; kegagalan perintah lain tetap perlu penanganan operator.

`RUN_USER` default diambil dari pemilik folder aplikasi. Cocokkan dengan akun
yang benar; jangan memakai root. Jika `API_PORT` atau port frontend diubah,
sesuaikan URL health check pada skrip sebelum memakainya.

Updater menolak perubahan tracked yang belum di-commit. Jangan menjalankan
`git reset --hard` untuk melewati penolakan; periksa perubahan terlebih dahulu.
Updater membawa `config/applications.json`; perubahan lokal lain tidak otomatis
ikut ke staging. Backup dan evaluasi konfigurasi lokal sebelum update.

Jika runtime/unit hosting berubah, installer hosting perlu dijalankan ulang
setelah meninjau perubahannya, menggunakan user backend yang sudah diverifikasi:

```bash
sudo bash /opt/nifserver/deploy/hosting/install.sh USER_BACKEND
sudo systemctl restart nifserver-backend nifhost-gateway
```

Ganti `USER_BACKEND` sebelum menjalankan. Jangan memasang ulang seluruh service
atau proxy pada setiap update kode. Installer Apache/phpMyAdmin dan alternatif
Nginx mempunyai panduan tersendiri; gunakan jalur yang cocok dengan server aktif.

## Verifikasi setelah perubahan

```bash
systemctl is-active nifserver-backend nifserver-frontend
curl -fsS http://127.0.0.1:3001/api/v1/health
curl -I http://127.0.0.1:3000/login
curl -fsS http://127.0.0.1:8088/api/v1/health
curl -I http://127.0.0.1:8088/login
```

API harus melaporkan `data.status = ok` dan `mock = false` pada production.
Untuk Hosting Manager, periksa juga:

```bash
systemctl is-active nifhost-gateway
curl -fsS http://127.0.0.1:8090/__nifhost/healthz
```

Di browser, uji login domain panel, monitoring, satu situs hosting, dan
phpMyAdmin bila dipasang. Respons 401 untuk phpMyAdmin tanpa sesi adalah proteksi
yang diharapkan; tetap uji masuk melalui dashboard. Pastikan WebDAV drive,
Samba, dan SSH yang sebelumnya tersedia tetap berfungsi.

## Log dan restart terarah

```bash
journalctl -u nifserver-backend -u nifserver-frontend -n 100 --no-pager
journalctl -u nifhost-gateway -n 100 --no-pager
# Ganti ID_APLIKASI dengan ID hosting yang valid:
journalctl -u nifbuild@ID_APLIKASI -u nifapp@ID_APLIKASI -u nifmigrate@ID_APLIKASI -n 100 --no-pager
```

Restart komponen yang memang berubah. Jangan me-restart seluruh server untuk
masalah satu aplikasi. Untuk perubahan proxy, jalankan `sudo apache2ctl configtest`
atau `sudo nginx -t` sesuai proxy aktif sebelum reload. Periksa kembali log
sebelum dibagikan agar tidak memuat secret atau informasi sesi.

## Backup dan pemulihan

Backup updater **bukan backup lengkap server**. Skrip menyimpan commit asal,
environment bila tersedia, folder config, registry hosting bila tersedia di
path default, dan salinan definisi dua unit dashboard. Skrip tidak mencadangkan
seluruh rilis, secret aplikasi, state aplikasi, database, atau konfigurasi tunnel.

Backup lengkap perlu mencakup:

- `/etc/nifserver`, konfigurasi proxy/tunnel aktif, unit dan drop-in lokal.
- `/srv/nifhost`, termasuk secret, registry, routes, dan rilis yang diperlukan.
- State persisten `/var/lib/nifhost` beserta backing directory DynamicUser yang
  relevan di `/var/lib/private/nifhost`; periksa symlink dan izin aktual.
- Dump konsisten database MySQL/PostgreSQL dan backup SQLite dengan metode yang
  sesuai. Salinan file database saat aktif belum tentu konsisten.

Simpan backup privat dengan izin terbatas dan salinan terpisah dari disk server.
Sebelum menyatakan backup siap, uji pemulihan pada lokasi terpisah dan periksa
kecocokan registry, rilis, secret, state, serta database.

Jika update gagal health check, periksa apakah rollback otomatis berhasil
sebelum melakukan pemulihan manual. Gunakan prosedur
[rollback dashboard](DEPLOYMENT-GITHUB.md) setelah memastikan direktori sumber,
versi commit, konfigurasi, dan backup yang tersedia. Folder `.prev` hanya satu
versi dan diganti oleh update berikutnya.

Rollback aplikasi hosting dilakukan melalui menu Hosting dan rilis tersimpan.
Rollback kode tidak membatalkan migrasi schema atau mengembalikan data database.
Jangan menghapus aplikasi/database/rilis untuk memperbaiki deploy tanpa
memastikan dampak dan backup data.

## Diagnosis singkat

| Gejala | Pemeriksaan awal |
| --- | --- |
| IP Wi-Fi berubah / SSH tidak tersambung | Cek IP di konsol server dan DHCP router; jangan pakai IP lama sebagai fakta |
| Panel tidak bisa dibuka dari perangkat Wi-Fi lain | Cek binding 8088; Apache default hanya loopback, gunakan domain tunnel |
| Domain panel gagal tetapi curl lokal berhasil | Periksa service tunnel, target origin, DNS, dan policy Access aktif |
| Proxy gagal start | Cek pemilik port 8088; pastikan Apache/Nginx tidak berebut socket |
| Login berulang di HTTP lokal | Periksa `COOKIE_SECURE` dan header forwarded proto; lihat [skema konfigurasi](../backend/src/config/env.ts) |
| Domain aplikasi 404 | Cek domain terdaftar dan route gateway menggunakan header `Host` yang sesuai |
| Build hosting gagal | Cek log `nifbuild@<id>`, prasyarat runtime, dan batas memori |

## Peta dokumentasi

- [README](../README.md): gambaran aplikasi dan [referensi API](API.md).
- [Inventaris](INFRASTRUKTUR.md): Wi-Fi/IP, port, domain, folder, akun, dan service.
- [Aturan kerja](../AGENTS.md): batas perubahan, secret, dan validasi.
- [Instalasi Apache panel](../doc.md): pemasangan dashboard dan phpMyAdmin.
- [Deployment GitHub](DEPLOYMENT-GITHUB.md): clone privat, update, rollback.
- [Hosting Manager](../deploy/hosting/README.md): deploy aplikasi lain dan database.
- [phpMyAdmin Apache](../deploy/phpmyadmin/README.md) dan [alternatif Nginx](../deploy/phpmyadmin/README-nginx.md).
- [Panduan fitur dashboard](../DASHBOARD_GUIDE.md).
