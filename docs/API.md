# API (`/api/v1`)

Semua path di bawah memakai awalan `/api/v1`. Lihat [router utama](../backend/src/app.ts) dan [router hosting](../backend/src/hosting/routes.ts) untuk detail.

Format respons umum `{ "data": ..., "timestamp": "...", "error": null }`

| Endpoint | Auth | Isi |
|---|---|---|
| `GET /health` | publik | status backend, flag `mock` |
| `POST /auth/login` · `POST /auth/logout` · `GET /auth/me` | — | sesi administrator |
| `GET /system/summary` | ✔ | uptime, CPU, load, RAM, swap, disk, suhu, jaringan |
| `GET /services` | ✔ | status service dari allowlist |
| `GET /storage` | ✔ | disk `/` dan `SHARED_PATH`, status apache2/smbd, shortcut storage |
| `GET /metrics/{cpu,memory,swap,network,disk}?range=5m\|15m\|1h\|6h` | ✔ | seri waktu dari Netdata |
| `GET /applications` | ✔ | aplikasi dari konfigurasi + health check opsional |
| `GET /events?limit=` | ✔ | event aplikasi yang sudah disaring (memori, maks. 200) |
| `GET /hosting/prerequisites` · `GET /hosting/runtimes` · `GET /hosting/audit` | ✔ | prasyarat server (read-only), runtime yang didukung, audit hosting |
| `GET·POST /hosting/apps` · `GET·PATCH·DELETE /hosting/apps/:id` | ✔ | daftar/buat/ubah/hapus aplikasi (hapus: `{confirm: id}`) |
| `POST /hosting/apps/:id/deploy/upload` (`application/zip`) · `.../deploy/github` | ✔ | deploy (202, berjalan di latar) |
| `POST /hosting/apps/:id/uploads` → `PUT .../uploads/:uploadId/file?path=` (`application/octet-stream`) → `POST .../uploads/:uploadId/commit` · `DELETE .../uploads/:uploadId` | ✔ | upload file/folder Website statis tanpa ZIP; validasi `index.html` sebelum rilis dibuat (commit → 202) |
| `POST /hosting/apps/:id/rollback` · `.../actions` (`start\|stop\|restart`) | ✔ | rollback rilis, aksi service (stop: `{confirm: id}`) |
| `GET /hosting/overview` | ✔ | base domain + status integrasi Cloudflare/Caddy (untuk wizard) |
| `GET /caddy/ask?token=&domain=` | token | hook Caddy on-demand TLS: 200 hanya untuk domain aplikasi terdaftar, selain itu 404 (nonaktif tanpa `CADDY_ASK_TOKEN`) |
| `PUT /hosting/apps/:id/{domains,env,database,git-token}` · `GET .../domains/status` · `POST .../domains/sync` | ✔ | domain (sinkron DNS Cloudflare bila dikonfigurasi), env (secret tidak pernah dikembalikan), database, token deploy |
| `GET /hosting/apps/:id/deployments/:did/log` | ✔ | log deployment yang disanitasi |
