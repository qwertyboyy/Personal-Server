# Inventaris infrastruktur NIFSERVER

Dokumen ini mencatat konfigurasi yang tersedia di repository dan informasi dari
pemilik proyek. Nilai template belum membuktikan keadaan server yang aktif.
Terakhir disusun: 6 November 2026.

## Jaringan dan alamat

| Item | Nilai / status | Sumber |
| --- | --- | --- |
| Koneksi server ke router | Wi-Fi | Keterangan pemilik proyek |
| IP lokal Wi-Fi Ubuntu | **Belum diverifikasi** | Perlu diperiksa di server |
| Interface Wi-Fi, subnet, gateway | **Belum diverifikasi** | Perlu diperiksa di server |
| IP publik dan reservasi DHCP | **Belum diverifikasi** | Tidak tercatat di repository |
| Loopback server | `127.0.0.1` | Template service dan environment |
| Domain dashboard | `panel.nifserver.cloud` | Konfigurasi proxy/tunnel |
| Domain WebDAV yang dipertahankan | `drive.nifserver.cloud` | Konfigurasi dan panduan proyek |
| Base domain hosting | Opsional, sesuai domain milik Anda | `HOSTING_BASE_DOMAIN` |

Wi-Fi tetap menggunakan IP lokal dari router. Istilah LAN pada panduan lama
mencakup jaringan lokal melalui Wi-Fi. `127.0.0.1` menunjuk perangkat tempat
perintah dijalankan; alamat itu bukan IP Wi-Fi server dan tidak bisa dipakai
untuk mengakses server dari laptop/ponsel lain.

Jalankan di **Ubuntu server**, melalui terminal atau sesi SSH yang sudah tersedia:

```bash
hostname
ip -br -4 address show
ip -4 route show default
```

Catat alamat pada interface Wi-Fi yang aktif; jangan menyalin alamat loopback
atau interface virtual. IP Wi-Fi dapat berubah bila memakai DHCP. Reservasi
DHCP di router dapat dipertimbangkan agar stabil; perubahan router dilakukan
terpisah setelah alamat/interface dipastikan.

## Port dan akses

| Komponen | Alamat / port konfigurasi | Keterangan |
| --- | --- | --- |
| Frontend Next.js | `127.0.0.1:3000` | Unit production `nifserver-frontend` |
| Backend Express | `127.0.0.1:3001` | `API_HOST`, `API_PORT`; API `/api/v1` |
| Panel Apache | `127.0.0.1:8088` | Pilihan dari installer phpMyAdmin default |
| Panel Nginx | `listen 8088` | Pilihan alternatif; template menerima jaringan lokal |
| Gateway hosting | `127.0.0.1:8090` | Routing berdasarkan header `Host` |
| Aplikasi hosting proses | `127.0.0.1:4100–4199` | Alokasi `HOSTING_PORT_MIN/MAX` |
| Netdata | `127.0.0.1:19999` | URL yang dibaca backend; binding aktual perlu dicek |
| MySQL | `127.0.0.1:3306` | Target koneksi database hosting |
| WebDAV Apache | `127.0.0.1:8080` | Susunan yang dijelaskan `doc.md`; cek server |
| SSH, Samba, layanan lain | Belum diverifikasi | Jangan mengasumsikan port aktif dari nama service |

Jangan menjalankan Apache panel dan Nginx panel pada socket 8088 yang sama.
Gunakan `sudo ss -ltnp` untuk memeriksa pemilik listener. Pada susunan Apache
loopback, akses panel dari perangkat lain melalui domain Cloudflare. Akses
`http://<IP_WIFI_SERVER>:8088` hanya berlaku bila proxy memang mendengarkan
interface jaringan dan kebijakan firewall mengizinkannya.

Jangan forward port internal 3000, 3001, 8090, 4100–4199, atau 19999 di router.
Jangan mengganti binding menjadi `0.0.0.0` sekadar untuk mengatasi masalah akses.

## Alur akses

```text
Browser -> HTTPS panel.nifserver.cloud -> Cloudflare Access (bila dipasang)
        -> Cloudflare Tunnel -> proxy panel :8088
                                /api/        -> 127.0.0.1:3001
                                halaman      -> 127.0.0.1:3000
                                /phpmyadmin/ -> PHP-FPM + pemeriksaan sesi

Domain aplikasi -> Cloudflare Tunnel / proxy yang dipilih
                -> 127.0.0.1:8090 -> file statis atau aplikasi :4100–4199
```

Domain dan template tidak membuktikan DNS/tunnel/Access sudah aktif. Target
tunnel panel yang dituju panduan Apache adalah `http://127.0.0.1:8088`.
Periksa konfigurasi tunnel aktif sebelum mengganti target; pertahankan rule drive.

## Folder proyek dan deployment

| Lokasi | Fungsi / aturan |
| --- | --- |
| `backend/` | Source API TypeScript; build ke `backend/dist/` |
| `frontend/` | Source Next.js; build ke `frontend/.next/` |
| `backend/runtime/` | Source builder, gateway, dan launcher hosting |
| `config/` | Allowlist service dan contoh shortcut aplikasi |
| `deploy/` | Template dan skrip instalasi/update, bukan direktori data aplikasi |
| `/opt/nifserver` | Clone kode dashboard pada Ubuntu; default `APP_DIR` updater |
| `/opt/nifserver.staging` | Build calon versi dashboard; dikelola updater |
| `/opt/nifserver.prev` | Versi dashboard sebelumnya; diganti pada update berikutnya |
| `/opt/nifserver.failed-<timestamp>` | Versi gagal health check untuk pemeriksaan |
| `/etc/nifserver/nifserver.env` | Environment production dan secret dashboard |
| `/etc/nifserver/mysql-admin.cnf` | Kredensial provisioning MySQL opsional |
| `/srv/nifhost` | Registry, routes, audit, rilis, log, dan secret Hosting Manager |
| `/srv/nifhost/apps/<id>/releases/<rid>/` | Rilis aplikasi hosting; jangan edit rilis aktif |
| `/srv/nifhost/apps/<id>/secrets/` | Secret per aplikasi; tidak masuk Git/backup publik |
| `/var/lib/nifhost/<id>` | State persisten aplikasi, termasuk SQLite bila digunakan |
| `/var/lib/private/nifhost/` | Lokasi privat state systemd DynamicUser; periksa saat backup |
| `/usr/local/lib/nifhost` | Runtime terpasang, root-owned; diperbarui melalui installer hosting |
| `/etc/systemd/system/` | Unit service dan drop-in aktif |
| `/etc/apache2/conf-available/nifserver-panel.conf` | Panel Apache dari installer phpMyAdmin |
| `/etc/nginx/sites-available/nifserver-panel` | Site alternatif Nginx; aktif lewat `sites-enabled/` |
| `/etc/cloudflared/config.yml` | Config tunnel lokal bila memakai mode locally-managed |
| `/var/backups/nifserver/<timestamp>` | Backup terbatas yang dibuat updater dashboard |
| `/var/backups/nifserver-phpmyadmin/` | Backup konfigurasi oleh installer phpMyAdmin |
| `/srv/shared` | Data sharing/WebDAV; bukan lokasi kode atau secret |
| `.hosting-dev/` | Data simulasi hosting lokal yang diabaikan Git |

Path di atas adalah default/template. `HOSTING_ROOT` khusus harus selaras dengan
unit systemd, installer, dan kebijakan sandbox; mengganti env backend saja tidak
cukup. Demikian juga perubahan `APP_DIR` harus diikuti penyesuaian unit service.

## Service dan akun

| Unit | Tanggung jawab |
| --- | --- |
| `nifserver-backend` | API, sesi admin, monitoring, pengelolaan hosting |
| `nifserver-frontend` | UI Next.js |
| `nifhost-gateway` | Melayani situs statis dan meneruskan aplikasi proses |
| `nifbuild@<id>` | Build aplikasi dalam sandbox |
| `nifapp@<id>` | Runtime aplikasi proses |
| `nifmigrate@<id>` | Migrasi database Laravel |

Template dashboard memakai user/grup `nifserver`. **Akun aktif belum diverifikasi.** Pastikan user unit, kepemilikan
clone, grup pembaca environment, dan argumen installer hosting sesuai.
User build `nifbuild`, gateway `nifgw`, dan grup `nifhost` dikelola installer;
aplikasi menggunakan DynamicUser. Jangan menjalankan dashboard sebagai root.

## Sumber konfigurasi

- [Skema konfigurasi](../backend/src/config/env.ts) untuk nama variabel dan nilai bawaan.
- [Unit dashboard](../deploy/nifserver-backend.service) dan [frontend](../deploy/nifserver-frontend.service).
- [Apache panel](../deploy/phpmyadmin/apache-panel.conf) dan [alternatif Nginx](../deploy/nginx-nifserver.conf).
- [Hosting Manager](../deploy/hosting/README.md): model data, sandbox, domain, database.
- [Panduan instalasi Apache](../doc.md) dan [update GitHub](DEPLOYMENT-GITHUB.md).

Saat inventaris diperbarui dari server, catat tanggal, metode pemeriksaan, IP
Wi-Fi, proxy aktif, akun service, dan perubahan path/port. Jangan sertakan secret.
