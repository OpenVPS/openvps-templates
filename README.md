# openvps-templates

[العربية](#العربية) | [English](#english)

---

## English

Ready-to-use Docker Compose templates for a fresh Linux VPS (any Docker host, including OpenVPS). Each folder is independent.

> Community templates. They do not use the OpenVPS API. They were written carefully but not run on an OpenVPS server by us yet, so test on a throwaway server first. Image tags are major versions (for example `postgres:16-alpine`); pin exact versions for production.

| Folder | What you get | Port |
| --- | --- | --- |
| `wordpress/` | WordPress + MariaDB with volumes | 8080 |
| `node-app/` | Dockerfile + Compose for a Node.js app | 3000 |
| `static-site/` | Nginx serving `./site` read-only | 8081 |
| `postgres/` | PostgreSQL, bound to localhost only | 5432 (local) |

### Requirements

Docker Engine with the Compose plugin. See [openvps-scripts](https://github.com/OpenVPS/openvps-scripts) for `install-docker.sh`.

### Use

```bash
git clone https://github.com/OpenVPS/openvps-templates.git
cd openvps-templates/wordpress
printf 'DB_PASSWORD=%s\nDB_ROOT_PASSWORD=%s\n' "$(openssl rand -hex 16)" "$(openssl rand -hex 16)" > .env
chmod 600 .env
docker compose up -d
```

`.env` files hold passwords. They are never committed here and you should not commit them either.

### Before going public

- Put Nginx or Caddy with HTTPS in front (ports above are plain HTTP).
- Open only the ports you need in your firewall.
- Back up the Docker volumes (see [openvps-backup-agent](https://github.com/OpenVPS/openvps-backup-agent)).

---

## العربية

قوالب Docker Compose جاهزة لسيرفر لينكس جديد (تنفع على أي سيرفر عليه Docker ومنها OpenVPS). كل مجلد مستقل.

> قوالب مجتمعية. مش بتستخدم API بتاع OpenVPS. اتكتبت بعناية بس لسه ما اتجربتش على سيرفر OpenVPS فعلي، فجرّبها على سيرفر تجريبي الأول. الإصدارات بتحدد الرقم الرئيسي بس (مثل `postgres:16-alpine`)، ثبّت إصدار محدد للإنتاج.

| المجلد | الناتج | المنفذ |
| --- | --- | --- |
| `wordpress/` | WordPress مع MariaDB | 8080 |
| `node-app/` | Dockerfile وCompose لتطبيق Node.js | 3000 |
| `static-site/` | Nginx يعرض مجلد `./site` | 8081 |
| `postgres/` | PostgreSQL على localhost بس | 5432 (محلي) |

### المتطلبات

Docker Engine مع إضافة Compose. شوف [openvps-scripts](https://github.com/OpenVPS/openvps-scripts) للسكريبت `install-docker.sh`.

### الاستخدام

```bash
git clone https://github.com/OpenVPS/openvps-templates.git
cd openvps-templates/wordpress
printf 'DB_PASSWORD=%s\nDB_ROOT_PASSWORD=%s\n' "$(openssl rand -hex 16)" "$(openssl rand -hex 16)" > .env
chmod 600 .env
docker compose up -d
```

ملفات `.env` فيها باسوردات. متترفعش على GitHub.

### قبل ما تفتحه للناس

- حط Nginx أو Caddy بـ HTTPS قدامه (المنافذ فوق HTTP عادي).
- افتح في الفايروول المنافذ اللازمة بس.
- خد نسخة احتياطية من الـ volumes (شوف [openvps-backup-agent](https://github.com/OpenVPS/openvps-backup-agent)).

## License

MIT
