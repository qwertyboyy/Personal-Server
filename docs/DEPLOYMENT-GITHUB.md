# Deploy NIFSERVER Dashboard dari GitHub

Panduan ini memakai branch **`main`** dan akses baca untuk repository privat di GitHub. Server menarik kode
dengan **deploy key read-only** (tidak ada token pribadi di server, server tidak bisa push).

> Panduan ini untuk dashboard NIFSERVER sendiri. Untuk aplikasi yang di-host lewat menu Hosting, lihat
> [deploy/hosting/README.md](../deploy/hosting/README.md).

Asumsi: kode di `/opt/nifserver`, dijalankan user `USER_DEPLOY` (ganti bila berbeda — unit di `deploy/*.service`
memakai `User=nifserver`; sesuaikan `User=`/`Group=` dengan user Anda), secret di `/etc/nifserver/nifserver.env`.

## 1. Periksa berkas sebelum push

Gunakan clone dari `https://github.com/qwertyboyy/Personal-Server.git`. Periksa tujuan remote dan riwayat commit sebelum push. File yang pernah dilacak tetap ada di riwayat walau sudah masuk `.gitignore`.

Jangan sertakan file environment (termasuk `.env.example`), kunci, konfigurasi MySQL aktif, `config/applications.json`, database atau data hosting. Periksa nama file tanpa menampilkan isinya.

```bash
git status --short
git diff --cached --name-only
git ls-files -- ".env*" "*/.env*" "*.env" "*.pem" "*.key" "*/secrets/*" "config/applications.json"
```

Perintah terakhir seharusnya tidak menampilkan file. Periksa juga isi setiap perubahan secara privat.

## 2. Deploy key di server (sekali)

```bash
sudo -u USER_DEPLOY ssh-keygen -t ed25519 -N '' -C 'nifserver-deploy' -f /home/USER_DEPLOY/.ssh/nifserver_deploy
sudo -u USER_DEPLOY cat /home/USER_DEPLOY/.ssh/nifserver_deploy.pub
```

GitHub → repo → *Settings → Deploy keys → Add deploy key* → tempel public key, **jangan** centang *Allow write access*.

```bash
sudo -u USER_DEPLOY tee -a /home/USER_DEPLOY/.ssh/config >/dev/null <<'EOF'
Host github-nifserver
  HostName github.com
  User git
  IdentityFile ~/.ssh/nifserver_deploy
  IdentitiesOnly yes
EOF
sudo -u USER_DEPLOY ssh -T github-nifserver     # "Hi qwertyboyy/Personal-Server! You've successfully authenticated..."
```

## 3. Clone pertama kali

```bash
# Audit dulu (tidak mengubah apa pun)
node -v && npm -v && git --version
ss -ltnp | grep -E ':(3000|3001|8088|8090)\b'
systemctl is-active netdata apache2 cloudflared smbd ssh

# Jika /opt/nifserver sudah ada dari instalasi tarball: backup dulu
sudo mv /opt/nifserver /opt/nifserver.pre-git-$(date +%F)

sudo install -d -o USER_DEPLOY -g USER_DEPLOY /opt/nifserver
sudo -u USER_DEPLOY git clone --branch main git@github-nifserver:qwertyboyy/Personal-Server.git /opt/nifserver

# kembalikan config/applications.json dari backup bila ada:
# sudo -u USER_DEPLOY cp /opt/nifserver.pre-git-*/config/applications.json /opt/nifserver/config/

# Build + test pertama
cd /opt/nifserver/backend  && sudo -u USER_DEPLOY npm ci && sudo -u USER_DEPLOY npm test && sudo -u USER_DEPLOY npm run build && sudo -u USER_DEPLOY npm prune --omit=dev
cd /opt/nifserver/frontend && sudo -u USER_DEPLOY npm ci && sudo -u USER_DEPLOY npm run build
```

Buat konfigurasi produksi dan pasang service sesuai [panduan instalasi, bagian 2.2 dan 2.3](../doc.md#22-environment-password-dan-build). Jika build sudah selesai, lewati langkah build yang berulang. Pilih [proxy panel](../README.md#deployment-di-ubuntu) sesuai instalasi.

## 4. Update (setiap rilis)

Satu perintah — backup, build + test di staging, swap, health check, rollback otomatis:

```bash
sudo RUN_USER=USER_DEPLOY bash /opt/nifserver/deploy/update-nifserver.sh
```

Yang dilakukan [deploy/update-nifserver.sh](../deploy/update-nifserver.sh):

1. Menolak jalan bila ada perubahan lokal yang belum di-commit di `/opt/nifserver`.
2. `git fetch origin main`; berhenti jika tidak ada commit baru. Menampilkan daftar commit yang masuk.
3. **Backup** ke `/var/backups/nifserver/<tanggal>/`: commit lama, `nifserver.env`, `config/`, `registry.json`
   hosting, salinan unit systemd.
4. Clone ke `/opt/nifserver.staging`, checkout `origin/main`, salin `config/applications.json`, lalu
   **backend**: `npm ci` → `typecheck` → `npm test` → `build` → `prune`; **frontend**: `npm ci` → `lint` → `build`.
   Semua dijalankan sebagai `RUN_USER`, bukan root. Gagal di sini → versi berjalan tidak tersentuh sama sekali.
5. Stop `nifserver-backend` & `nifserver-frontend`, `/opt/nifserver` → `/opt/nifserver.prev`, staging →
   `/opt/nifserver`, start.
6. **Health check** 60 dtk: `GET /api/v1/health` = `ok` dan halaman `/login` frontend = 200.
7. Gagal → stop, kembalikan `/opt/nifserver.prev`, start lagi, tampilkan 30 baris log backend.

Hanya dua service dashboard yang di-restart. SSH, firewall, Apache/WebDAV, Samba, Netdata, cloudflared, dan aplikasi
yang di-host (`nifapp@*`) tidak disentuh. Jika skrip runtime hosting berubah, skrip mencetak pengingat untuk menjalankan
`deploy/hosting/install.sh` lagi.

### Langkah manual (setara, bila tidak memakai skrip)

```bash
cd /opt/nifserver
sudo -u USER_DEPLOY git status --short                     # harus bersih
PREV=$(sudo -u USER_DEPLOY git rev-parse HEAD)
sudo install -d -m 700 /var/backups/nifserver/$(date +%F) && sudo cp -a /etc/nifserver/nifserver.env config /var/backups/nifserver/$(date +%F)/
sudo -u USER_DEPLOY git pull --ff-only origin main
cd backend  && sudo -u USER_DEPLOY npm ci && sudo -u USER_DEPLOY npm test && sudo -u USER_DEPLOY npm run build && sudo -u USER_DEPLOY npm prune --omit=dev
cd ../frontend && sudo -u USER_DEPLOY npm ci && sudo -u USER_DEPLOY npm run build
sudo systemctl restart nifserver-backend nifserver-frontend
curl -s http://127.0.0.1:3001/api/v1/health && curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/login
```

Catatan: pada cara manual, build berjalan di folder yang sedang dipakai; jika build gagal di tengah, frontend bisa
rusak sampai di-rollback. Skrip staging menghindari risiko ini.

## 5. Rollback

- Otomatis: dilakukan skrip jika health check gagal.
- Manual ke versi sebelumnya (setelah update yang "berhasil" tetapi ternyata bermasalah):

```bash
sudo systemctl stop nifserver-backend nifserver-frontend
sudo mv /opt/nifserver /opt/nifserver.bad-$(date +%F-%H%M) && sudo mv /opt/nifserver.prev /opt/nifserver
sudo systemctl start nifserver-backend nifserver-frontend
curl -s http://127.0.0.1:3001/api/v1/health
```

- Ke commit tertentu: `git -C /opt/nifserver checkout -B main <commit>` lalu build seperti langkah manual
  (atau push revert ke `main` dan jalankan skrip update — cara yang disarankan).
- Konfigurasi: salin balik dari `/var/backups/nifserver/<tanggal>/`.

## 6. CI (opsional)

Jalankan tes yang sama di GitHub Actions sebelum merge ke `main`, contoh `.github/workflows/ci.yml`:

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm ci && npm run typecheck && npm test && npm run build
        working-directory: backend
      - run: npm ci && npm run lint && npm run build
        working-directory: frontend
```

Auto-deploy dari GitHub ke server (webhook) sengaja **tidak** disediakan: endpoint publik seperti itu butuh
verifikasi signature HMAC, perlindungan replay, dan rahasia webhook yang dikelola. Update tetap dipicu manual via SSH.
