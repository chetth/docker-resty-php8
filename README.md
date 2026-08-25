# docker-resty-php8

Docker image สำหรับรันเว็บแอปพลิเคชัน PHP ที่รวม **OpenResty (Nginx + LuaJIT)** และ **PHP-FPM 8.4** ไว้ใน container เดียว บนพื้นฐาน **Alpine Linux 3.22** พร้อม PHP extensions ที่จำเป็นสำหรับงาน production ครบถ้วน

## สถาปัตยกรรม

```
Client ──▶ :80 OpenResty (Nginx + LuaJIT)
                    │
                    ▼  fastcgi_pass 127.0.0.1:9000
              PHP-FPM 8.4  ──▶  /var/www/html
```

- **OpenResty** ทำหน้าที่เป็น web server รับ request ที่พอร์ต `80`
- ไฟล์ `.php` ถูกส่งต่อไปยัง **PHP-FPM** ผ่าน FastCGI ที่ `127.0.0.1:9000` (ภายใน container เดียวกัน)
- [start.sh](start.sh) เป็น entrypoint — สตาร์ท nginx เป็น daemon แล้ว `exec php-fpm` เป็น process หลัก

## ส่วนประกอบหลัก

| ส่วนประกอบ | เวอร์ชัน |
|---|---|
| PHP-FPM | 8.4 (base image `php:8.4-fpm-alpine3.22`) |
| OpenResty | 1.31.1.1 (คอมไพล์จาก source) |
| Alpine Linux | 3.22 |
| Composer | ล่าสุด (ติดตั้งจาก getcomposer.org) |
| ngx_cache_purge | 2.3 (โมดูลเสริมของ nginx) |

### PHP Extensions ที่ติดตั้ง

**จาก docker-php-ext-install:**
`pdo_mysql`, `mysqli`, `opcache`, `exif`, `gd` (รองรับ freetype + jpeg), `sockets`, `calendar`, `intl`, `zip`

**จาก PECL:**
`redis`, `mongodb`, `memcached`, `imagick`

> มีไฟล์ [Dockerfile.no-mongodb](Dockerfile.no-mongodb) สำหรับกรณีไม่ต้องการ extension `mongodb` (เนื้อหาเหมือน [Dockerfile](Dockerfile) ทุกอย่าง ยกเว้นไม่ติดตั้ง mongodb)

### โมดูล OpenResty ที่เปิดใช้

- LuaJIT (`--with-luajit`) พร้อม PCRE JIT
- `http_ssl_module`, `http_v2_module`
- `http_stub_status_module`
- `http_flv_module`, `http_mp4_module`, `http_sub_module`
- `ngx_cache_purge` (add-on)
- ปิด `http_ssi_module`, `http_uwsgi_module`, `http_scgi_module`

### อื่น ๆ

- **Timezone:** `Asia/Bangkok` (ตั้งทั้งระดับ OS และ PHP ผ่าน `date.timezone`)
- **ImageMagick + Ghostscript** ติดตั้งไว้ในระบบ (ใช้ร่วมกับ extension `imagick`)
- **curl** สำหรับ health check / debug

## โครงสร้างไฟล์

| ไฟล์ | หน้าที่ |
|---|---|
| [Dockerfile](Dockerfile) | Image หลัก (มี mongodb extension) |
| [Dockerfile.no-mongodb](Dockerfile.no-mongodb) | Image แบบไม่มี mongodb extension |
| [docker-compose.yml](docker-compose.yml) | ตัวอย่างการรันด้วย Docker Compose (map พอร์ต 8888 → 80) |
| [nginx.conf](nginx.conf) | คอนฟิก nginx หลัก (คัดลอกเข้า image ตอน build) |
| [start.sh](start.sh) | Entrypoint — สตาร์ท nginx แล้วรัน php-fpm |

## วิธีใช้งาน

### รันด้วย Docker Compose (ง่ายที่สุด)

```bash
docker compose up -d --build
```

จากนั้นเปิด <http://localhost:8888> — หน้าแรกมีลิงก์ไปดู `phpinfo()` (เข้าผ่าน `/?printinfo`)

หากต้องการ mount โค้ดของตัวเอง ให้เปิดคอมเมนต์ `volumes` ใน [docker-compose.yml](docker-compose.yml):

```yaml
services:
  web:
    build: .
    restart: always
    ports:
      - 8888:80
    volumes:
      - ./html:/var/www/html
```

### Build และรันด้วย Docker โดยตรง

```bash
# build image
docker build -t resty-php8 .

# หรือ build แบบไม่มี mongodb
docker build -t resty-php8 -f Dockerfile.no-mongodb .

# run
docker run -d -p 8888:80 -v $(pwd)/html:/var/www/html --name myapp resty-php8
```

### ใช้เป็น Base Image (ONBUILD)

Dockerfile นี้มีคำสั่ง `ONBUILD` เตรียมไว้ — เมื่อโปรเจกต์อื่นใช้ image นี้เป็น base จะ**ลบคอนฟิก nginx เดิมทิ้งและ copy โฟลเดอร์ `nginx/` จากโปรเจกต์ลูกเข้าไปแทนโดยอัตโนมัติ**:

```dockerfile
# Dockerfile ของโปรเจกต์ลูก
FROM resty-php8
# ONBUILD จะรัน: rm -rf conf/* html/*  และ  COPY nginx /opt/openresty/nginx/
COPY ./src /var/www/html
```

โครงสร้างที่โปรเจกต์ลูกต้องมี:

```
your-project/
├── Dockerfile
├── nginx/
│   ├── conf/
│   │   └── nginx.conf      # คอนฟิกของคุณเอง
│   └── html/               # (ถ้ามี)
└── src/                    # โค้ด PHP
```

## รายละเอียดคอนฟิกที่ควรรู้

ค่าสำคัญใน [nginx.conf](nginx.conf) และ PHP ที่ตั้งไว้:

| รายการ | ค่า |
|---|---|
| Document root | `/var/www/html` (index: `index.php`, `index.html`) |
| `upload_max_filesize` / `post_max_size` / `memory_limit` | 512M (ตั้งผ่าน `fastcgi_param PHP_VALUE`) |
| `client_max_body_size` | 0 (ไม่จำกัดขนาด upload ฝั่ง nginx) |
| Timeout (client/fastcgi/keepalive) | 360s (fastcgi read/send 180s) |
| `worker_connections` | 200,000 |
| gzip | เปิดใช้ (text, css, js, รูปภาพ, ฟอนต์) |
| `access_log` | ปิด (เหลือเฉพาะ error log) |
| Header `Server` / `X-Powered-By` | ถูกลบออกด้วย `more_clear_headers` (ซ่อนข้อมูลเซิร์ฟเวอร์) |
| Lua package path | `/opt/openresty/lualib/?.lua` |

ตำแหน่งไฟล์สำคัญใน container:

| Path | ใช้ทำอะไร |
|---|---|
| `/var/www/html` | โค้ดเว็บ (document root) |
| `/opt/openresty` | OpenResty ทั้งหมด (`$OPENRESTY_PREFIX`) |
| `/opt/openresty/nginx/conf/nginx.conf` | คอนฟิก nginx |
| `/opt/openresty/nginx/logs/` | error log ของ nginx |
| `/usr/local/bin/composer` | Composer CLI |
| `/usr/local/bin/nginx`, `resty`, `lua` | symlink ไปยังไบนารีของ OpenResty |

## การปรับแต่ง

- **เปลี่ยนคอนฟิก nginx:** แก้ [nginx.conf](nginx.conf) แล้ว build ใหม่ หรือ mount ทับ:
  ```bash
  docker run -d -p 8888:80 \
    -v $(pwd)/nginx.conf:/opt/openresty/nginx/conf/nginx.conf \
    resty-php8
  ```
- **เปลี่ยน timezone:** แก้ `ENV TIMEZONE` ใน Dockerfile และค่า `date.timezone` ใน `fastcgi_param PHP_VALUE` ของ nginx.conf
- **เปลี่ยนเวอร์ชัน OpenResty:** แก้ `ENV OPENRESTY_VERSION` ใน Dockerfile
- **เพิ่ม PHP extension:** เพิ่มใน layer `docker-php-ext-install` หรือ `pecl install` ตามรูปแบบเดิม

## หมายเหตุด้านความปลอดภัย

- หน้า `index.php` เริ่มต้นเปิดดู `phpinfo()` ได้ผ่าน `/?printinfo` — **ควรลบหรือแทนที่ก่อนใช้งาน production**
- `client_max_body_size 0` คือไม่จำกัดขนาด request body — พิจารณากำหนดเพดานตามการใช้งานจริง
- Container รับเฉพาะ HTTP (พอร์ต 80) — หากต้องการ HTTPS แนะนำให้วาง reverse proxy / load balancer ด้านหน้า หรือเพิ่ม server block พร้อม cert เอง (image คอมไพล์ `http_ssl_module` ไว้ให้แล้ว)
