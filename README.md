# Dagger Tunnel

نصب و راه‌اندازی سریع **Dagger Tunnel** روی سرورهای لینوکس (`x86_64` / `amd64`) با یک دستور `bash`.

## نصب سریع روی سرور (One-line Install)

با دسترسی `root` یکی از دستورات زیر را اجرا کنید:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/xemadx/Dagger-Tunnel/main/setup.sh)
```

یا اگر با `sudo` اجرا می‌کنید:

```bash
curl -fsSL https://raw.githubusercontent.com/xemadx/Dagger-Tunnel/main/setup.sh | sudo bash
```

اسکریپت `setup.sh` فایل‌های بسته را در مسیر `/opt/DaggerConnect-5.0.0` دانلود کرده، صحت‌سنجی `SHA256SUMS` را انجام می‌دهد، دستور `dagger` را در `/usr/local/bin/dagger` می‌سازد و منوی نصب `install.sh` را اجرا می‌کند.

برای باز کردن دوباره منوی مدیریت در آینده کافی است بزنید:

```bash
dagger
```

## ساختار مخزن

- `setup.sh`: اسکریپت دانلود، بررسی چک‌سام و اجرای نصب روی سرور
- `DaggerConnect-5.0.0/`: فایل‌های اصلی بسته
  - `install.sh`
  - `tester.py`
  - `DaggerConnect`
  - `quantom-paqet-x` (آخرین نسخه کامپایل استاتیک از `hanselime/paqet`)
  - `runtime.tar.gz`
  - `runtime-manifest.json`
  - `SHA256SUMS`

- `wattunnel-src/`: سورس کامل **Go** ابزار **WatTunnel v5.0.2** (لایسنس MIT، منبع اصلی: [JohnWatsoon/WatTunnel](https://github.com/JohnWatsoon/WatTunnel))
- `.github/workflows/build-wattun.yml`: ورک‌فلوی GitHub Actions برای کامپایل استاتیک `wattun-linux-amd64` و `wattun-wprobe-linux-amd64` و انتشار خودکار در Releases همین مخزن (`wattun-v5.0.2`)

### پشتیبانی کامل از WatTunnel v5.0.2 (گزینه `15` + اسکنر `36 پروتکل`)

گزینه **`15) wattun`** به منوی انتخاب ترنسپورت اضافه شده است و به‌صورت پیش‌فرض باینری کامپایل‌شده از همین مخزن (`releases/download/wattun-v5.0.2/wattun-linux-amd64`) را با بررسی چک‌سام `SHA-256` دانلود و اجرا می‌کند:
- دانلود خودکار و ایمن باینری `wattun-linux-amd64` در `/usr/local/bin/wattun` (در صورت نبودن فایل لوکال)
- پشتیبانی از حامل‌های لایه ۳ (`ipip`، `gre`، `sit`، `xfrm-ipsec`، `icmp`) و حامل‌های پورت‌دار (`srtp-direct`، `tcp`، `wss`، `tls` و bonding دلخواه مثل `icmp+ipip`)
- پشتیبانی از `fec: auto|off`، hot-reload لیست `ports:` و جفت‌سازی یک‌دستوره با لینک `dc-pair://`
- نمایش وضعیت `WatTun` در بنر پنل و تشخیص کامل سرویس‌های `wattun/<carrier>` در لیست سرویس‌ها
- **ادغام در اسکنر (`[11] Tunnel Tester`):** بنچمارک مستقیم 36 پروتکل (DaggerConnect، WatTunnel و GOST) با امکان استقرار فوری برنده و تولید لینک `dc-pair://`
- **قابلیت‌های پیشرفته کامل:** `reverse`، `bonding` (`+`) و `bond-mode` (`balanced`/`active-backup`/`replicate`/`adaptive`)، `mtu`، `batch`، `ping-every`، `metrics`، `hdr-mask`، `tcp-mimic`، `fake-sni` + `fake-mode`، `udp-hop`، `udp-dns`، `sessions`، `conns`، `state-dir` و `limits:`
- **قابلیت میزبانی اختصاصی:** تغییر منبع دانلود با متغیر `DAGGER_WATTUN_URL` (و لایسنس MIT)

### پشتیبانی از GOST v3 (گزینه `16` ترنسپورت)

گزینه **`16) gost`** امکان ساخت تانل‌های رله با پروتکل‌های `h2`، `mtls`، `tls`، `wss`، `mwss`، `grpc` (و `h2c`/`ws` بدون رمزنگاری همراه با هشدار امنیتی) را در دو حالت **Forward** و **Reverse** فراهم می‌کند:
- دانلود و صحت‌سنجی `SHA-256` باینری رسمی `gost` در `/usr/local/bin/gost`
- نمایش وضعیت `GOST` در بنر و پشتیبانی در اسکنر `[11]` و لینک جفت‌سازی `dc-pair://`
- توجه امنیتی: به دلیل گواهی self-signed پیش‌فرض، مقدار `tls.secure: false` در فایل کانفیگ قرار می‌گیرد؛ در محیط‌های حساس می‌توانید گواهی یا CA را در YAML پین کنید.

### فایلوور هوشمند و واچ‌داگ خودکار (`[17] Auto Failover` / `dagger --failover`)

گزینه **`[17] Auto Failover`** یک پروکسی و واچ‌داگ سبک مبتنی بر Python `asyncio` را مدیریت می‌کند:
- **حالت‌ها:** `smart` (رتبه‌بندی دوره‌ای بر اساس RTT، jitter، packet loss و micro-speed اختیاری)، `ordered` (اولویت‌بندی ثابت با failback) و `lowest_latency`
- **پروب ضد بلک‌هول DPI:** `e2e` (بررسی رفت‌وبرگشت واقعی، با پشتیبانی از `probe_expect` اختیاری)، `echo` و `tcp`
- **مدیریت از CLI:** `dagger --failover [status|list|rank|enable|disable|set-mode|create|remove|setup]`
- **اعلان تلگرام (اختیاری):** با متغیرهای محیطی `DAGGER_TG_TOKEN` و `DAGGER_TG_CHAT` (توصیه‌شده به جای آرگومان CLI)

### بهینه‌سازی سرور (گزینه `13` / `dagger --optimize`)

گزینه **`[13] Optimize Server (BBR/FQ)`** (برگرفته از `optimize` در `BackPack`) تنظیمات کرنل را در `/etc/sysctl.d/zz-dagger-optimize.conf` (پایدار پس از ریبوت و جلوتر از `99-sysctl.conf`) و محدودیت فایل‌ها را در `/etc/security/limits.d/99-dagger.conf` (`1048576`) اعمال می‌کند: `BBR` + `fq`، بافرهای `256MB`، `tcp_notsent_lowat=131072`، `tcp_fastopen=3`، `tcp_mtu_probing=1`، `tcp_slow_start_after_idle=0`، `ip_local_port_range=32768 60999`، رزرو خودکار پورت‌های فعال در `ip_local_reserved_ports` و تشخیص فایل‌های sysctl تداخلی.

### ابزارهای عملیاتی اضافه (برگرفته از امکانات کاربردی BackPack)
- **`[13] Optimize Server` (`dagger --optimize`):** تنظیمات `BBR` + `fq`، بافرهای `256MB`، `tcp_notsent_lowat=131072`، `ip_local_port_range=32768 60999`، رزرو خودکار پورت‌های فعال و بررسی فایل‌های sysctl تداخلی.
- **`[14] Health Check` (`dagger --health`):** داشبورد سلامت کرنل، چک‌سام `SHA256SUMS`، وضعیت تمام سرویس‌ها (restart count، مصرف رم) و اسکن خودکار لاگ برای خطاهای DPI (`NO-REPLY/DPI`، `PORT-BUSY`، `STARTUP-FAIL`).
- **`[15] Backup & Restore` (`dagger --backup` / `dagger --restore <file>`):** بکاپ فشرده و امن (`chmod 600`) در `/root/dagger-backups/` شامل تمام کانفیگ‌ها، سرویس‌ها و تنظیمات بهینه‌سازی، به همراه بازیابی ایمن.
- **`[16] TCP MSS Clamp` (`dagger --mss-clamp on|off|status`):** تنظیم خودکار `TCPMSS --clamp-mss-to-pmtu` برای رفع گیرکردن هندشیک TLS روی تانل‌های لایه ۳ با PMTU پایین‌تر از `1500`.
