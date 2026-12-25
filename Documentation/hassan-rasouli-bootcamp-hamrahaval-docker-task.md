# Hassan Rasouli Bootcamp HamrahAval Docker task

# مستندات استقرار AtSea با Docker Swarm

## ۱. هدف پروژه

هدف، استقرار فروشگاه AtSea روی کلاستر سه‌نودی Docker Swarm، مدیریت سرویس‌ها و بررسی دسترسی سایت از طریق IP ماشین Manager است.

## ۲. مشخصات محیط

| نام ماشین       | نقش     | IP                |
| --------------- | ------- | ----------------- |
| `swarm-manager` | Manager | `192.168.108.131` |
| `swarm-worker1` | Worker  | `192.168.108.130` |
| `swarm-worker2` | Worker  | `192.168.108.132` |

سیستم‌عامل ماشین‌ها Ubuntu و نسخه Docker برابر `29.9.0` است.

## ۳. راه‌اندازی کلاستر

ابتدا روی Manager کلاستر Swarm ایجاد شد:

```
sudo docker swarm init --advertise-addr 192.168.108.131
```

سپس دستور Join ارائه‌شده توسط Docker روی هر دو Worker اجرا شد.

برای بررسی وضعیت نودها:

```
sudo docker node ls
```

تصویر ۱: وضعیت نودهای کلاستر (`01-nodes.png`)

## ۴. دریافت پروژه

مخزن GitHub دریافت و وارد پوشه‌ی پروژه شدیم:

```
git clone https://github.com/dockersamples/atsea-sample-shop-app.git
cd atsea-sample-shop-app
```

فایل `docker-stack.yml` برای تعریف سرویس‌ها، شبکه‌ها و محدودیت‌های اجرا استفاده شد.

## ۵. استقرار و بررسی سرویس‌ها

Stack با نام `atsea` شامل سرویس‌های برنامه، پایگاه داده، درگاه پرداخت، Reverse Proxy و Visualizer مستقر شد.

برای مشاهده‌ی وضعیت سرویس‌ها:

```
sudo docker stack services atsea
```

برای مشاهده‌ی Taskها و نود میزبان آن‌ها:

```
sudo docker stack ps atsea
```

سرویس برنامه دارای دو Replica و سایر سرویس‌های اصلی دارای یک Replica هستند. سرویس درگاه پرداخت با برچسب `pcidss=yes` به `swarm-worker1` و Reverse Proxy به `swarm-manager` محدود شد.

تصویر ۲: وضعیت سرویس‌ها (`02-stack-services.png`)

تصویر ۳: وضعیت Taskها (`03-stack-tasks.png`)

## ۶. مدیریت اطلاعات محرمانه

برای مدیریت اطلاعات حساس از Docker Secrets استفاده شد. Secretهای ایجادشده عبارت‌اند از:

- `postgres_password`
- `staging_token`
- `revprox_key`
- `revprox_cert`

برای مشاهده‌ی فهرست Secretها:

```
sudo docker secret ls
```

تصویر ۴: فهرست Secretها (`05-docker-secrets.png`)

مقادیر محرمانه نباید در گزارش نمایش داده شوند.

## ۷. شبکه‌های Docker

شبکه‌های Docker برای برقراری ارتباط بین سرویس‌ها بررسی شدند:

```
sudo docker network ls
```

تصویر ۵: فهرست شبکه‌ها (`04-docker-networks.png`)

## ۸. رفع خطای Nginx

در ابتدا صفحه‌ی پیش‌فرض Nginx نمایش داده می‌شد. برای رفع مشکل، ایمیج سفارشی Reverse Proxy ساخته شد تا تنظیمات پیش‌فرض حذف و فایل `nginx.conf` پروژه استفاده شود:

```
sudo docker build -t atsea-reverse-proxy:local ./reverse_proxy
```

سپس خطای تکراری بودن پورت 443 برطرف شد. علت، وجود هم‌زمان `listen 443;` و `listen 443 ssl;` بود. خط تکراری حذف شد و تنظیم زیر باقی ماند:

```
listen 443 ssl;
```

پس از اصلاح، ایمیج دوباره ساخته و Stack به‌روزرسانی شد:

```
sudo docker build -t atsea-reverse-proxy:local ./reverse_proxy

sudo docker stack deploy --resolve-image never -c docker-stack.yml atsea
```

وضعیت نهایی سرویس‌ها بررسی شد:

```
sudo docker stack services atsea
```

سرویس Reverse Proxy با وضعیت `1/1` اجرا شد.

## ۹. آزمون نهایی

سایت از طریق آدرس زیر در مرورگر باز شد:

`http://192.168.108.131`

تصویر ۶: صفحه‌ی نهایی فروشگاه (`06-atsea-website.png`)

## ۱۰. دستورات بررسی و عیب‌یابی

```
# بررسی نودها
sudo docker node ls

# بررسی سرویس‌ها
sudo docker stack services atsea

# بررسی Taskها
sudo docker stack ps atsea

# مشاهده لاگ Reverse Proxy
sudo docker service logs --tail 25 atsea_reverse_proxy

# بررسی شبکه‌ها
sudo docker network ls

# بررسی Secretها
sudo docker secret ls
```

## ۱۱. نتیجه‌گیری

فروشگاه AtSea با موفقیت روی کلاستر سه‌نودی Docker Swarm مستقر شد. سرویس‌ها اجرا شدند، اطلاعات محرمانه با Docker Secrets مدیریت شد و مشکل تنظیمات Nginx برطرف گردید. در پایان، سایت از طریق IP ماشین Manager در دسترس قرار گرفت.
