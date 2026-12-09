<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/evida-bot-icon-dark.svg">
    <img src="./assets/evida-bot-icon-light.svg" alt="Evida BOT" width="120">
  </picture>
</p>

<div dir="rtl">

# Evida BOT

> فعلاً این مخزن فقط مستندات Evida BOT را دارد. کد منبع، ایمیج‌ها و نسخه‌های انتشار بعداً اینجا منتشر می‌شوند، بنابراین دستورهای زیر که به یک checkout از کد منبع یا ایمیج‌های منتشرشده نیاز دارند هنوز کار نمی‌کنند.

[English](./README.md) | فارسی

Evida BOT یک جایگزین متن‌باز و قابل میزبانی شخصی برای Grok Bot است.

هم‌تیمی‌های هوش مصنوعی ماندگار، با حافظه، روتین‌ها، اپ‌ها و کامپیوتر اختصاصی خودشان. آن را روی دستگاه خودتان و با مدل دلخواه خودتان اجرا کنید.

آن را به‌صورت میزبانی‌شده در [bot.evida.ir](https://bot.evida.ir) استفاده کنید، یا خودتان میزبانی کنید.

همچنین جایگزینی برای Meta Muse، OpenAI Dots، Instinct، OpenClaw، Hermes Agent و Claude Duet است.

## ویژگی‌ها

- روتین‌ها
- حافظه
- استفاده از کامپیوتر و مرورگر
- کامپیوترهای تیمی خصوصی یا اشتراکی
- سندباکس در Docker، در فضای ابری یا روی دستگاه خودتان
- گفتگوهای گروهی
- واگذاری کار و زیرعامل‌ها
- ساخت داشبورد و سند قابل اشتراک با لینک
- گفتگوی صوتی و تماس
- هر مدلی، با کلیدهای خودتان
- هزاران یکپارچگی با اپ‌ها، به‌علاوه MCP

<table>
<tr>
<td width="50%" valign="top">

### هر بات یک کامپیوتر دارد

مرورگر، ترمینال، فایل‌ها و یک دسکتاپ کامل. کار کردنش را تماشا کنید، برای ورود به حساب کنترل را در دست بگیرید و دوباره به او برگردانید.

</td>
<td width="50%" valign="top">

### باتی‌هایی که با هم کار می‌کنند

باتی‌ها را در یک گروه بگذارید و با @ منشن کنید. آن‌ها کار را بین خودشان تقسیم می‌کنند، کار همدیگر را بررسی می‌کنند و گزارش می‌دهند.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### روتین‌ها

یک بات را طبق زمان‌بندی، با ایمیل یا با وب‌هوک اجرا کنید و همه اجراها را ببینید.

</td>
<td width="50%" valign="top">

### صفحه‌ها

باتی‌ها داشبوردها و سندهای زنده می‌سازند که می‌توانید تمام‌صفحه باز کنید، به اشتراک بگذارید و درباره‌شان سؤال بپرسید.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### اپ‌های متصل

Gmail، Slack، GitHub، Notion، Linear و هزاران مورد دیگر، به‌علاوه سرورهای MCP و ابزارهای OpenAPI خودتان.

</td>
<td width="50%" valign="top">

### روی همه دستگاه‌ها

وب، دسکتاپ، iPhone، iPad و Android، که همه با همان یک سرور کار می‌کنند.

</td>
</tr>
</table>

## شروع سریع (ایمیج‌های منتشرشده)

به Docker Engine، افزونه Compose، curl و OpenSSL نیاز دارید. نیازی به clone یا نصب Node نیست. روی Linux، اگر نصب‌کننده با دسترسی root اجرا شود، Docker را برایتان نصب می‌کند.

```bash
mkdir -p rakazo && cd rakazo &&
curl -fsSLO https://raw.githubusercontent.com/evida360/evida-bot/HEAD/infra/compose/install-images.sh &&
bash install-images.sh
```

نصب‌کننده فایل‌های Compose را دانلود می‌کند، فایل `.env` را با رمزهای تصادفی می‌سازد و Evida BOT را راه‌اندازی می‌کند. اگر دوباره اجرا شود، `.env` موجود را حفظ می‌کند.

[http://127.0.0.1:5173](http://127.0.0.1:5173) را باز کنید، یک حساب بسازید و یک مدل متصل کنید.
کامپیوترهای Docker محلی به‌طور پیش‌فرض روشن هستند. ارائه‌دهنده‌های راه دور اختیاری: `e2b`، `novita`، `daytona`، `createos`، `boat`، `boxd`، `instabox` یا `railway`
با کلید API مربوطه.

نصب‌های جدید به‌طور پیش‌فرض از `latest` استفاده می‌کنند (نسخه‌های پایدار، `linux/amd64` + `linux/arm64`). باید یک
نسخه پایدار وجود داشته باشد؛ راه‌اندازی به ساخت‌های main برنمی‌گردد. جزئیات و تگ‌ها:
[راهنمای میزبانی شخصی](./docs/self-host.md#published-images-no-checkout).

در شبکه‌های محدود، می‌توانید آدرس پایه دانلود نصب‌کننده را تغییر دهید (`RAKAZO_DOWNLOAD_BASE`)، فایل‌های Compose موجود را رد کنید
(`--local` / `RAKAZO_DOWNLOAD_SKIP_EXISTING`)، یا آدرس اسکریپت راه‌اندازی را میرور کنید. به
[شبکه‌های محدود / دانلود از میرور](./docs/self-host.md#restricted-networks--mirror-downloads) نگاه کنید.

برای نصب با کمک یک عامل هوشمند، از [SETUP_PROMPT.md](./SETUP_PROMPT.md) استفاده کنید.

## اجرا روی سرور

وقتی بک‌اند روی سرور اجرا شود، باتی‌ها همیشه روشن می‌مانند. همان نصب‌کننده را روی یک VPS با 2 vCPU و
4 گیگابایت RAM اجرا کنید، سپس از اپ دسکتاپ، اپ موبایل یا مرورگر وصل شوید.

```bash
bash install-images.sh --prepare-only
# edit .env: SANDBOX_PROVIDER=boat (or e2b / daytona / createos) with its API key, RAKAZO_HOST=your.domain
bash install-images.sh
```

جلوی پورت 5173 را HTTPS بگذارید؛ [docs/self-host-production.md](./docs/self-host-production.md#public-single-vm-deployment)
راه‌اندازی Caddy و سخت‌سازی میزبان را توضیح می‌دهد. در اپ دسکتاپ گزینه **Existing instance** را انتخاب کنید و
آدرس `https://` را وارد کنید.

یا [روی Render مستقر کنید](https://render.com/deploy?repo=https://github.com/evida360/evida-bot) (با راهنمای راه‌اندازی).

## توسعه محلی (checkout از کد منبع)

به Node.js نسخه 24.15.0 یا بالاتر در شاخه 24.x، یا Node.js 26 به بالا؛ pnpm 12؛
و Docker نیاز دارید. Node.js 25.x پشتیبانی نمی‌شود.

```bash
git clone https://github.com/evida360/evida-bot.git
cd evida-bot
cp .env.example .env
```

مقدار `POSTGRES_PASSWORD` و `POSTGRES_APP_PASSWORD` را دو مقدار حاصل از `openssl rand -hex 16` بگذارید،
سپس آن‌ها را در `DATABASE_MIGRATION_URL` و `DATABASE_URL` قرار دهید. برنامه با لاگین اختصاصی خودش،
یعنی `rakazo_app`، وصل می‌شود که امنیت سطح ردیف (row-level security) روی آن اعمال می‌شود؛ مایگریشن‌ها با کاربر مالک اجرا می‌شوند
([نقش‌های پایگاه داده](docs/self-host-configuration.md#database-roles)). مقدار `BETTER_AUTH_SECRET`، `ENCRYPTION_KEY` و `SCREEN_PROXY_SECRET` را
مقادیر تصادفی بلند و مستقل از هم بگذارید. سندباکس‌های Docker به یک
`SANDBOX_SUPERVISOR_TOKEN` اختصاصی هم نیاز دارند. می‌توانید `OPENROUTER_API_KEY` را هم تنظیم کنید، یا در هنگام آغاز به کار
یک ارائه‌دهنده مدل پشتیبانی‌شده را وصل کنید.

برای توسعه روی خود میزبان با Docker Desktop، `SANDBOX_CONTROL_VIA_LOOPBACK=true`
را در `.env` تنظیم کنید. سوپروایزر سوکت کاربر Docker Desktop را خودکار پیدا می‌کند؛
برای محیط اجرای دیگر Docker می‌توانید با `DOCKER_HOST` یا `DOCKER_SOCKET` آن را تغییر دهید.

کاتالوگ‌های مدیریت‌شده اپ‌ها اختیاری هستند. برای Composio مقدار `COMPOSIO_API_KEY` را تنظیم کنید، یا برای Pipedream
Connect سه‌گانه `PIPEDREAM_CLIENT_ID`، `PIPEDREAM_CLIENT_SECRET` و `PIPEDREAM_PROJECT_ID` را. کاربران می‌توانند بدون
فعال کردن هیچ‌کدام از کاتالوگ‌های مدیریت‌شده، از بخش **Integrations** یک سرور MCP روی HTTPS یا یک سند JSON از نوع OpenAPI اضافه کنند.
سرورهای MCP محلی (stdio) خاموش هستند تا زمانی که
`MCP_STDIO_ENABLED=true` را تنظیم کنید و دستورهایشان را در `MCP_STDIO_ALLOWED_COMMANDS` فهرست کنید؛ به
[ابزارها و یکپارچگی‌ها](./docs/self-host-integrations.md) نگاه کنید. اعتبارنامه‌های اتصال‌ها روی سرور رمزنگاری می‌شوند و هرگز
از طریق API برگردانده نمی‌شوند.

سرویس‌های داده پولی (مکان‌های نقشه، نتایج جست‌وجو، ایمیل‌های کاری، پروفایل‌ها، داده‌های SEO) هم اختیاری هستند.
مقدار `PAID_SERVICES_PROVIDER=treg` و `PAID_SERVICES_API_KEY` را روی یک توکن در سطح سازمان از
[Treg](https://treg.to) تنظیم کنید، تا باتی‌ها بتوانند آن‌ها را پیدا کنند و با حساب همین استقرار فراخوانی کنند. وقتی
اعتبار مدل روشن باشد، هزینه هر فراخوانی با قیمت ارائه‌دهنده به‌علاوه 20٪ از اعتبار سازمان کسر می‌شود.

```bash
pnpm install
pnpm sandbox:build
pnpm dev
```

`pnpm dev` اگر Postgres موجود در `DATABASE_URL` اتصال را بپذیرد، از همان استفاده می‌کند. در غیر این صورت یک
کانتینر محلی `rakazo-dev-postgres` را با Docker راه می‌اندازد و همه checkoutها از همان یکی استفاده می‌کنند. اگر Docker نباشد،
به‌جایش با Postgres نصب‌شده روی سیستم شما (در `PATH` یا از Homebrew) یک کلاستر Postgres محلی اجرا می‌کند که آن هم بین همه checkoutها مشترک است.
پیش از شروع، مایگریشن‌ها را اعمال می‌کند و کلاینت Prisma را تولید می‌کند. شاخه‌ای که مایگریشن‌هایی دارد که main ندارد،
روی همان سرور پایگاه داده جداگانه خودش را می‌گیرد، که در صورت امکان از پایگاه داده مشترک کپی می‌شود،
تا تغییرات هنوز ادغام‌نشده در اسکیما به آن راه پیدا نکنند. وقتی پورت‌های پیش‌فرض اشغال باشند، برای مثال توسط
یک git worktree دیگر، به بلوک آزاد بعدی می‌رود و آدرس را چاپ می‌کند. برای انتخاب پورت‌ها به‌دلخواه، `WEB_PORT` و
`API_PORT` را تنظیم کنید.

برای امتحان یک checkout از گوشی یا کامپیوتر دیگر، [Tailscale](https://tailscale.com) را
روی هر دستگاه نصب کنید و `RAKAZO_DEV_TAILNET=1` را در `.env` تنظیم کنید. آن‌وقت `pnpm dev` اپ وب را روی
HTTPS در `https://<machine>.<tailnet>.ts.net:<web port>` ارائه می‌دهد، که فقط از دستگاه‌های داخل
tailnet شما در دسترس است و با خروج شما ارائه‌اش متوقف می‌شود. در همان آدرس روی هر دستگاه وارد شوید، از جمله
دستگاهی که آن را اجرا می‌کند. ممکن است در اولین اجرا از شما بخواهد گواهی‌های HTTPS را برای tailnet خود فعال کنید.

برای نگه داشتن کلیدها در یک مدیر رمزها به‌جای `.env`، `RAKAZO_DEV_RUN_WITH` را روی دستوری تنظیم کنید
که دستور دیگری را با رمزهای شما اجرا می‌کند، مثلاً `op run --env-file=dev.env --` یا
`infisical run --env=dev --projectId=<project> --`. آن‌وقت `pnpm dev` داخل آن شروع می‌شود و
مقادیری که اضافه می‌کند بر `.env` غلبه دارند.

برای اجرای Postgres از فایل Compose به‌جای روش بالا، آن را با overlay به نام `postgres-host` راه‌اندازی کنید، که
`127.0.0.1:5433` را روی loopback منتشر می‌کند، و `DATABASE_URL` و `DATABASE_MIGRATION_URL` را به آن اشاره دهید:

```bash
docker compose --env-file .env \
  -f infra/compose/docker-compose.yml \
  -f infra/compose/docker-compose.postgres-host.yml \
  up postgres -d
```

از یک `POSTGRES_PASSWORD` سازگار با URI استفاده کنید (`openssl rand -hex 16`). یک حجم `pgdata` موجود،
کاربر، رمز و پایگاه داده اولین راه‌اندازی را نگه می‌دارد، پس همان مقادیر را در `.env` بگذارید، یا آن‌ها را
با `ALTER ROLE` / تغییر نام درجا عوض کنید. حجم را فقط بعد از گرفتن پشتیبان (یا وقتی داده‌ها دور ریختنی هستند) دوباره بسازید؛
`docker compose down -v` تمام وضعیت Postgres را پاک می‌کند.

آدرس چاپ‌شده را باز کنید ([http://127.0.0.1:5173](http://127.0.0.1:5173) به‌طور پیش‌فرض)، یک حساب بسازید، یک مدل وصل کنید و
اولین بات خود را بسازید.

برای استقرار، انتخاب ارائه‌دهنده، پشتیبان‌گیری و ارتقا، به
[راهنمای میزبانی شخصی](./docs/self-host.md)، [استقرار در محیط عملیاتی](./docs/self-host-production.md)،
[پشتیبان‌گیری و بازیابی](./docs/self-host-backups.md) و [ارتقا](./docs/self-host-upgrading.md) نگاه کنید.

برای استفاده از CreateOS، مقدار `SANDBOX_PROVIDER=createos` و `CREATEOS_SANDBOX_API_KEY` را تنظیم کنید.
مقادیر اختیاری `CREATEOS_SANDBOX_BASE_URL`، `CREATEOS_SANDBOX_SHAPE` و
`CREATEOS_SANDBOX_ROOTFS` به‌طور پیش‌فرض به ترتیب `https://api.sb.createos.sh`، `s-2vcpu-2gb`
و `desktop:1` هستند.

برای استفاده از کامپیوترهای Railway، مقدار `SANDBOX_PROVIDER=railway`، `RAILWAY_API_TOKEN`
و `RAILWAY_ENVIRONMENT_ID` را روی API و worker تنظیم کنید. محیط سندباکس را
صریحاً انتخاب کنید؛ شناسه محیط خودکار Railway، محیط اپ میزبانی‌شده را مشخص می‌کند.
از محدودترین توکن API در Railway که کار می‌کند استفاده کنید: اگر برای عملیات سندباکس کافی باشد و
احراز هویت کلاینت از آن پشتیبانی کند، توکن پروژه را ترجیح دهید. این ارائه‌دهنده
فعلاً از احراز هویت bearer استفاده می‌کند، پس به‌جای توکن حساب شخصی از توکن تیم/workspace استفاده کنید.
صفحه زنده و دسکتاپ به شبکه `PRIVATE` نیاز دارند تا دامنه عمومی Railway
بتواند صفحه را ارائه دهد. کامپیوترها از این حالت استفاده می‌کنند و می‌توانند به سرویس‌های دیگر
در همان پروژه/محیط Railway و همچنین اینترنت عمومی دسترسی داشته باشند. پیشنهاد ما یک
پروژه Railway اختصاصی (یا دست‌کم یک محیط جدا) برای سندباکس‌هاست،
جدا از اپ و پایگاه داده. کامپیوترهای `ISOLATED` موجود را پیش از استفاده دوباره بسازید.
دسکتاپ در اولین راه‌اندازی نصب می‌شود. متوقف کردن یک کامپیوتر، home قابل‌حمل آن را ذخیره می‌کند
و سندباکس را نابود می‌کند؛ در راه‌اندازی بعدی همان home در یک سندباکس جدید بازیابی می‌شود.
مصرف سندباکس Railway اندازه‌گیری و محاسبه می‌شود.
کامپیوترهای جدید در منطقه پیش‌فرض Railway شروع می‌شوند. برای نگه داشتن آن‌ها نزدیک API، `RAILWAY_SANDBOX_REGION` را تنظیم کنید (برای مثال
`asia-southeast1-eqsg3a`)؛ کامپیوتر در حال اجرا در راه‌اندازی بعدی‌اش جابه‌جا می‌شود.
صادرات workspace فایل‌های بزرگ‌تر از 64 MiB را بدون بریدن آن‌ها رد می‌کند. برای تغییر این حد، `RAILWAY_MAX_WORKSPACE_FILE_BYTES` را تنظیم کنید.

## دسکتاپ و موبایل

اپ‌های Electron و Expo کلاینت همان API Evida BOT هستند که اپ وب از آن استفاده می‌کند.

کلاینت Evida BOT مبتنی بر Rust که با Exact ساخته شده، برای macOS، iOS و وب در مرحله **alpha** است.
به بسته‌بندی alpha برای macOS نگاه کنید یا
کلاینت Exact را از کد منبع اجرا کنید.

وقتی پشته توسعه در حال اجراست، Electron را این‌طور اجرا کنید:

```bash
pnpm --filter @rakazo/desktop dev
```

در اولین اجرا، اپ دسکتاپ می‌پرسد Evida BOT روی همین کامپیوتر اجرا شود یا به یک سرور موجود وصل شود. گزینه **This computer** می‌تواند بدون Docker روی Macهای Apple silicon با macOS 26 یا جدیدتر اجرا شود،
به شرطی که ساخت شامل یک بسته سرور باشد. راه‌اندازی‌های تازه از همین مسیر استفاده می‌کنند: اپ در صورت نیاز سرور
و محیط اجرای کامپیوتر را دانلود می‌کند. به راه‌اندازی‌های Docker موجود، تا وقتی Docker در حال اجراست، پیشنهاد انتقال داده می‌شود؛
با انتخاب **Keep Docker** روی Docker می‌مانند.

سایر ساخت‌ها و پلتفرم‌ها از Docker Compose برای نصب و راه‌اندازی ایمیج‌های منتشرشده استفاده می‌کنند (همان
فایل‌های `infra/compose/install-images.sh`) در پوشه داده‌های اپ. این مسیر به Docker
Desktop، OrbStack یا Docker Engine نیاز دارد. اگر هیچ‌کدام نباشد، راه‌اندازی دانلود Docker Desktop را پیشنهاد می‌دهد، یک
اپ Docker نصب‌شده را که در حال اجرا نیست باز می‌کند و به‌محض پاسخ دادن Docker خودش ادامه می‌دهد. ساخت‌های
نصب‌شده تگ ایمیج را به نسخه خودشان ثابت می‌کنند؛ ساخت‌های بسته‌بندی‌نشده `edge` را می‌گیرند. توسعه‌دهندگانی که
`pnpm dev` را اجرا می‌کنند باید به‌جای آن **Existing instance** را با `http://127.0.0.1:5173` انتخاب کنند. سرورهای عمومی
باید HTTPS داشته باشند؛ HTTP فقط برای آدرس‌های loopback و LAN خصوصی پذیرفته می‌شود (نه link-local). اپ
پیش از ذخیره، endpoint سلامت Evida BOT را بررسی می‌کند و اجراهای بعدی مستقیم به همان
نمونه می‌روند. پشته Docker پس از بستن اپ به کار خود ادامه می‌دهد؛ سرور بدون Docker همراه با اپ متوقف می‌شود.
گزینه **Quit and Stop Bots** در منوی برنامه، پشته مدیریت‌شده را متوقف می‌کند و خارج می‌شود؛ جابه‌جایی به
سرور دیگر هم آن را متوقف می‌کند.

روی Linux اپ دسکتاپ به‌صورت AppImage ارائه می‌شود که به FUSE 2 (`libfuse.so.2`) نیاز دارد. توزیع‌هایی
که فقط FUSE 3 دارند، مثل Fedora Silverblue یا Ubuntu 24.04، این خطا را نشان می‌دهند:
`dlopen(): error loading libfuse.so.2`. کتابخانه FUSE 2 را نصب کنید (`fuse-libs` روی Fedora،
`libfuse2t64` روی Ubuntu 24.04، `libfuse2` روی Ubuntu و Debian قدیمی‌تر)، یا AppImage را بدون
FUSE اجرا کنید:

```bash
chmod +x Rakazo-*.AppImage
./Rakazo-*.AppImage --appimage-extract-and-run
```

مسیر Docker گزینه **This computer** دنبال CLI با نام `docker` می‌گردد و Podman را تشخیص نمی‌دهد. برای امتحان یک CLI
سازگار با Docker که از دستورهای `compose` پشتیبانی می‌کند، پیش از اجرای اپ مقدار `RAKAZO_DOCKER_BINARY` را روی مسیر آن بگذارید.

برای اتصال دوباره از **Change Evida BOT Server…** در منوی برنامه استفاده کنید. بستن آن پنجره بدون
ذخیره، به نمونه قبلی برمی‌گردد. برای خودکارسازی در توسعه، `RAKAZO_WEB_URL` را تنظیم کنید تا
شل را بدون تغییر نمونه ذخیره‌شده جای دیگری هدایت کند، یا `RAKAZO_FORCE_SETUP=1` را تا
راه‌اندازی دوباره اجرا شود.

راهنمای ساخت و انتشار موبایل در [docs/mobile-release.md](./docs/mobile-release.md) است.

## زبان رابط کاربری

رابط وب (و رابط میزبانی‌شده در Electron) از English، Deutsch، 한국어، Türkçe، हिन्दी،
Português (Brasil)، 简体中文، 繁體中文، Español، Русский، Français، עברית، Nederlands، 日本語، Polski و ไทย
در **Settings → Language** پشتیبانی می‌کند. اپ Expo همین 16 زبان را در
**Account → Language** ارائه می‌دهد. زبان دستگاه یا
`EXPO_PUBLIC_DEFAULT_UI_LOCALE` همچنان پیش از انتخاب ذخیره‌شده، کاتالوگ آغازین را تعیین می‌کند.
راه‌اندازی و منوهای بومی Electron هم از زبان‌های رابط وب پشتیبانی می‌کنند و از انتخاب ذخیره‌شده اپ پیروی می‌کنند،
یا در اولین اجرا از زبان سیستم. صفحه اصلی بازاریابی (`apps/www`)
15 زبان را از طریق لینک‌های پایین صفحه ارائه می‌دهد، از جمله `/zh/` و `/zh-tw/`؛ سایر صفحه‌های بازاریابی
عمدتاً انگلیسی می‌مانند.

## توسعه

```text
apps/       web, api, worker, desktop, mobile, and public website
packages/   domain, contracts, persistence, adapters, UI, and test tooling
infra/      local services and computer images
docs/       architecture, operations, and release guides
```

بررسی‌های رایج:

```bash
pnpm lint
pnpm check
pnpm test
pnpm test:integration
pnpm test:e2e
```

برای روند توسعه و ماتریس تست‌ها به CONTRIBUTING.md نگاه کنید.

## مستندات

- [میزبانی شخصی](./docs/self-host.md)
- [پیکربندی میزبانی شخصی](./docs/self-host-configuration.md)
- [رمزها در میزبانی شخصی](./docs/self-host-secrets.md)
- [ورود و حساب‌ها](./docs/self-host-accounts.md)
- [مدل‌ها](./docs/self-host-models.md)
- [ابزارها و یکپارچگی‌ها](./docs/self-host-integrations.md)
- [ارائه‌دهنده‌های کامپیوتر](./docs/self-host-sandbox-providers.md)
- [کامپیوترهای Docker](./docs/self-host-docker-computers.md)
- [نصب Kubernetes / k3s](./docs/self-host-kubernetes.md)
- [ذخیره‌سازی و رمزنگاری](./docs/self-host-storage.md)
- [استقرار در محیط عملیاتی](./docs/self-host-production.md)
- [پشتیبان‌گیری و بازیابی](./docs/self-host-backups.md)
- [ارتقا](./docs/self-host-upgrading.md)
- [لاگ‌ها و پایش](./docs/self-host-observability.md)
- [لاگ ممیزی](./docs/self-host-audit-log.md)
- [اپ‌ها و کلاینت‌ها](./docs/self-host-clients.md)
- [صورت‌حساب](./docs/self-host-billing.md)
- [محیط اجرای کامپیوتر و ایزولاسیون](./docs/computer-runtime.md)
- [انتشار نسخه‌های دسکتاپ](./docs/desktop-release.md)
- [انتشار نسخه‌های موبایل](./docs/mobile-release.md)
- [تست کارایی](./docs/performance.md)
- [باتی‌هایی که باتی‌ها را مدیریت می‌کنند](./docs/fleet-management.md)

## پشته فناوری

- TypeScript
- React 19، Vite و Tailwind CSS
- Electron و Expo
- Hono و oRPC
- PostgreSQL و Prisma
- Better Auth
- Graphile Worker
- Pi
- Docker، E2B، Daytona، CreateOS و Boat
- یکپارچگی‌های Composio، Pipedream Connect، MCP و OpenAPI

## مشارکت

مشارکت شما خوشحالمان می‌کند. لطفاً پیش از باز کردن pull request،
CONTRIBUTING.md را بخوانید. برای آسیب‌پذیری‌های امنیتی، به‌جای ثبت issue عمومی، از [SECURITY.md](./SECURITY.md) پیروی کنید.

Evida BOT تحت [Apache License 2.0](./LICENSE) منتشر شده است.

## مبتنی بر Rakazo

Evida BOT یک فورک تغییریافته از [Rakazo](https://github.com/elie222/rakazo) است که تحت Apache License 2.0 منتشر شده است. این پروژه وابسته به پروژه Rakazo نیست و از سوی آن تأیید نشده است. [NOTICE](./NOTICE) را ببینید.

نام‌ها و لوگوها: Evida و Evida BOT علامت‌های متعلق به مالک هستند؛ Rakazo فقط برای مشخص کردن پروژه بالادستی نام برده شده است.

</div>
