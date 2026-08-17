# Magento 2 Docker — Multi Host / Multi PHP / ES + OpenSearch song song

## Kiến trúc

```
Browser (project1.test, project2.test, ...)
        │
     nginx:80  ── route theo server_name ──► php74 / php81 / php82 / php83 (FPM)
        │
        ├── mysql57 (host port 3357)   ├── elasticsearch7 (host port 9200)
        ├── mysql80 (host port 3380)   ├── opensearch2   (host port 9201)
        ├── redis   (6379)             ├── mailpit UI :8025, SMTP :1025
        └── phpmyadmin :8081, adminer :8082
```

- Tất cả project nằm trong `www/<tên-project>`, mount vào **cùng path** `/var/www/html/<tên-project>` ở mọi container PHP và nginx.
- Mỗi project = 1 file nginx conf trong `nginx/conf.d/`, chỉ cần set 2 biến: `$MAGE_ROOT` và `$FPM_BACKEND`.
- ES7 và OpenSearch2 chạy **đồng thời**: trong Docker network chúng là `elasticsearch7:9200` và `opensearch2:9200`; từ host là `localhost:9200` và `localhost:9201`.

## Cài đặt lần đầu

```bash
cp env.example .env
docker compose build          # build 4 image PHP (khá lâu lần đầu)
docker compose up -d
```

Thêm hostname vào `/etc/hosts` (với OrbStack thì domain `*.test` có thể trỏ 127.0.0.1 thủ công, hoặc dùng tính năng custom domain của OrbStack):

```
127.0.0.1 project1.test project2.test
```

## Thêm project mới

### Cách 1: source nằm trong `www/`

1. Copy source vào `www/project3` (hoặc `composer create-project` từ trong container).
2. Tạo `nginx/conf.d/project3.conf` — copy từ project1.conf, đổi `server_name`, `$MAGE_ROOT`, và chọn `$FPM_BACKEND` đúng version PHP (`php74:9000`, `php81:9000`, `php82:9000`, `php83:9000`).
3. Thêm hostname vào `/etc/hosts`.
4. `docker compose exec nginx nginx -s reload`

### Cách 2: source nằm ngoài repo (ví dụ `/Users/you/Projects/<project>`)

Dùng khi code đã tồn tại sẵn ở chỗ khác trên máy (VD `hotmobile`, `stihl`) và không muốn copy/di chuyển vào `www/`. Cần mount thêm path đó vào **đúng cùng vị trí** `/var/www/html/<tên-project>` ở cả container `nginx` và container PHP tương ứng version.

1. Trong `docker-compose.yml`, thêm 1 dòng volume trỏ tới source, ở **2 chỗ**:
   - Service `nginx` (mục `volumes:`):
     ```yaml
     - /Users/you/Projects/<project>:/var/www/html/<project>:cached
     ```
   - Service PHP đúng version của project (VD `php81`) — cần override lại `volumes:` đầy đủ của service đó (vì `<<: *php-common` chỉ merge, không tự cộng dồn):
     ```yaml
     php81:
       <<: *php-common
       build:
         context: ./php
         args: { PHP_VERSION: "8.1" }
       volumes:
         - ./www:/var/www/html:cached
         - ./php/php.ini:/usr/local/etc/php/conf.d/zz-custom.ini:ro
         - /Users/you/Projects/<project>:/var/www/html/<project>:cached
     ```
2. Tạo `nginx/conf.d/<project>.conf` (copy từ `hotmobile.conf`):
   ```nginx
   server {
       listen 80;
       server_name <project>.test;

       set $MAGE_ROOT /var/www/html/<project>;
       set $FPM_BACKEND php81:9000;   # đổi đúng version PHP

       include /etc/nginx/includes/magento2.conf;

       access_log /var/log/nginx/<project>-access.log;
       error_log  /var/log/nginx/<project>-error.log;
   }
   ```
3. Thêm hostname vào `/etc/hosts`:
   ```
   127.0.0.1 <project>.test
   ```
4. Recreate 2 container vừa đổi volume rồi reload nginx:
   ```bash
   docker compose up -d nginx php81
   docker compose exec nginx nginx -s reload
   ```
5. Chạy CLI đúng version PHP, `cd` vào thư mục project bên trong container:
   ```bash
   docker compose exec php81 bash -c "cd <project> && bin/magento cache:flush"
   ```

Mẹo chọn `$FPM_BACKEND`/PHP version theo Magento version: xem bảng "PHP version mapping tham khảo" ở cuối file.

## Chạy lệnh CLI đúng version PHP

```bash
# Project dùng PHP 8.3
docker compose exec php83 bash
cd project1 && bin/magento cache:flush

# Project dùng PHP 7.4
docker compose exec php74 bash -c "cd project2 && bin/magento setup:upgrade"
```

## Cấu hình env.php trong container

Database (chọn mysql57 hoặc mysql80 tùy version Magento):

```php
'db' => ['connection' => ['default' => [
    'host' => 'mysql80',        // hoặc 'mysql57'
    'username' => 'root',
    'password' => 'root',
    'dbname' => 'project1',
]]],
```

Redis:

```php
'session' => ['save' => 'redis', 'redis' => ['host' => 'redis', 'database' => '2']],
'cache' => ['frontend' => ['default' => [
    'backend' => 'Cm_Cache_Backend_Redis',
    'backend_options' => ['server' => 'redis', 'database' => '0'],
]]],
```

Search engine — set qua CLI:

```bash
# Dùng Elasticsearch 7 (Magento 2.3.x – 2.4.3)
bin/magento config:set catalog/search/engine elasticsearch7
bin/magento config:set catalog/search/elasticsearch7_server_hostname elasticsearch7
bin/magento config:set catalog/search/elasticsearch7_server_port 9200

# Dùng OpenSearch (Magento 2.4.4+)
bin/magento config:set catalog/search/engine opensearch
bin/magento config:set catalog/search/opensearch_server_hostname opensearch2
bin/magento config:set catalog/search/opensearch_server_port 9200
```

Lưu ý: port **trong network luôn là 9200** cho cả hai; 9201 chỉ dùng khi truy cập OpenSearch từ máy host (curl, Kibana/Dashboards...).

## Tạo database

```bash
docker compose exec mysql80 mysql -uroot -proot -e "CREATE DATABASE project1;"
# Import dump
docker compose exec -T mysql80 mysql -uroot -proot project1 < dump.sql
```

## Xdebug + PhpStorm

```bash
XDEBUG_MODE=debug docker compose up -d php83   # bật cho container cần debug (đổi php83 thành đúng version của project)
```

Lưu ý: Xdebug toggle theo **container PHP-FPM**, không theo từng project — bật debug cho `php74` là bật cho mọi project đang chạy trên `php74` (kể cả project trong `www/` lẫn project mount ngoài).

`php/php.ini` hiện set `xdebug.start_with_request = yes` (luôn cố kết nối debugger mỗi request, không cần cookie/param `XDEBUG_TRIGGER` hay browser extension) và `xdebug.log = /tmp/xdebug.log` để debug khi cần (`docker compose exec <php-service> cat /tmp/xdebug.log`).

PhpStorm — Settings → PHP → Servers:
- Tạo server tên đúng **`docker`** (case-sensitive, bắt buộc khớp với `PHP_IDE_CONFIG: serverName=docker` set trong docker-compose.yml — sai tên là Xdebug connect được nhưng PhpStorm sẽ báo lỗi "Cannot bind file ... to the web server project" và không bao giờ dừng ở breakpoint).
- Host = hostname project (VD `project1.test`), tick **"Use path mappings"**.
- Path mapping:
  - Project trong `www/`: map `www` (local) → `/var/www/html` (server).
  - Project mount ngoài (VD `hotmobile`, `stihl`): map thẳng path thật trên máy, VD `/Users/you/Projects/hotmobile` (local) → `/var/www/html/hotmobile` (server). Project này nên **mở riêng 1 project PhpStorm** trỏ đúng thư mục đó để PhpStorm nhận diện được file.
- Chỉ nên có **1 cửa sổ PhpStorm** đang bật "Start Listening for PHP Debug Connections" tại một thời điểm — cổng 9003 chỉ 1 process bind được, listen ở 2 cửa sổ cùng lúc sẽ khiến connection luôn rơi vào cửa sổ sai (và lỗi bind y như trên) mà không rõ nguyên nhân.

## Mail

Mọi mail gửi từ PHP sẽ vào Mailpit: http://localhost:8025

## Tips

- **RAM**: ES7 + OS2 mỗi con 512MB heap. Nếu máy yếu, có thể `docker compose stop opensearch2` khi không dùng và ngược lại — không bắt buộc chạy cả hai liên tục.
- **Composer 1**: Magento 2.3.x cũ có thể cần composer 1: `composer self-update --1` trong container php74 (hoặc dùng `composer1` riêng).
- **Cron**: chạy thủ công `bin/magento cron:run` hoặc setup crontab trong container PHP tương ứng.
- **PHP version mapping tham khảo**:
  - Magento 2.3.x → PHP 7.2–7.4 + MySQL 5.7 + ES 6/7
  - Magento 2.4.0–2.4.3 → PHP 7.4 + MySQL 8.0 + ES 7
  - Magento 2.4.4–2.4.6 → PHP 8.1/8.2 + MySQL 8.0 + ES 7 hoặc OpenSearch
  - Magento 2.4.7+ → PHP 8.2/8.3 + MySQL 8.0 + OpenSearch 2
