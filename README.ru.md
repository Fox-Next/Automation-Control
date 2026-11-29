[English](README.md) | [فارسی](README.fa.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [简体中文](README.zh.md)

<p align="center">
  <img src="assets/foxnext-logo.png" alt="Fox Next Logo" width="88" />
</p>

<h1 align="center">Automation Control v3.0.0 — от Fox Next</h1>

<p align="center">
  <strong>Платформа оркестрации 8 ИИ-агентов, настольное приложение Local-First и открытый Smart Support Bot</strong>
</p>

<p align="center">
  <a href="https://foxnext.net/ru/">Официальный сайт</a> •
  <a href="https://foxnext.net/ru/download.html">Страница загрузки (foxnext.net)</a> •
  <a href="https://github.com/Fox-Next/Automation-Control/releases/latest">GitHub Releases (v3.0.0)</a> •
  <a href="https://foxnext.online/ru/">Облачная панель</a> •
  <a href="ARCHITECTURE.md">Архитектура</a> •
  <a href="SECURITY.md">Безопасность</a>
</p>

---

## 1. Обзор и официальные релизы (`v3.0.0`)

**Automation Control** (от **Fox Next**) координирует **8 специализированных ИИ-агентов** для продаж, технической поддержки, мониторинга Linux-инфраструктуры, финансового контроля, омниканального маркетинга и креативного продакшена.

Все официальные сборки (`v3.0.0`) с контрольными суммами `SHA256SUMS.txt` опубликованы на **[GitHub Releases](https://github.com/Fox-Next/Automation-Control/releases/latest)** и **[foxnext.net/ru/download.html](https://foxnext.net/ru/download.html)**:

| Пакет | Платформа | Назначение |
| :--- | :--- | :--- |
| **`AutomationControl.exe`** | Windows | Единое приложение (~29 МБ) в светлой теме `foxnext.online` с автомаршрутизацией по email (`Cloud`, `Self-Hosted VPS`, `Local Engine`), шлюзом `connect_vps_strict`, Multi-GPU-воркером (`>= 6 ГБ VRAM`) и загрузкой `ComfyUI` / `FFmpeg` по требованию |
| **`automation-control-linux.tar.gz`** | Linux VPS | Очищенный пакет Self-Hosted для автоматической загрузки скриптом `install.sh` |
| **`SHA256SUMS.txt`** | Все | Криптографические хеши `SHA-256` для проверки подлинности пакетов |

---


> **Предварительная версия Android ACFN:** [Скачать `ACFN.apk`](https://github.com/Fox-Next/Automation-Control/raw/refs/heads/main/downloads/ACFN.apk). Клиенту нужен интернет: он открывает рабочее пространство Fox Next на `app.foxnext.online`. APK подписан отладочным ключом Android для предварительной проверки, а не производственным ключом; контрольная сумма указана в [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).
>
> **Предварительная версия ACFN для Windows:** [Скачать `AutomationControl.exe`](https://github.com/Fox-Next/Automation-Control/releases/download/acfn-preview-2026-11-29/AutomationControl.exe). Эта версия не подписана Authenticode, поэтому Windows может показать предупреждение безопасности. SHA-256 указан в [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).

## 2. Ключевые возможности

- **8 агентов в режимах Simple (`Grok Bot`) и Advanced:** компактный 3-колоночный чат или полная панель с 6 вкладками.
- **Вход через Google OAuth и One Tap:** быстрая авторизация с поддержкой 10 языков интерфейса.
- **Минималистичная панель чата, живой голос в Переговорной и единый аккордеон Swarm:** 3 локализованных выпадающих меню (`Инструменты и чат`, `Быстрая настройка`, `Готовые сценарии`), композитор только с иконками и 4-полосным эквалайзером диктовки (без автоотправки), живой двусторонний голосовой режим с маскотом `#38bdf8` поверх размытого фона как в чате агента, так и в Переговорной комнате, а также свёрнутая по умолчанию единая таблица Swarm (пагинация по 10 строк, свежие сверху, групповое удаление и отправка в чат).
- **Двухуровневый движок `Chat-First` для DM и комментариев:** экономичная обработка сообщений в Instagram и Telegram.
- **Трёхуровневая система памяти:** автоматическое сжатие контекста и база знаний бренда для снижения расхода токенов.
- **Интеграция `cPanel / SSH / SFTP` без браузера и Commerce Hub:** прямое подключение с немедленной очисткой временных паролей, а также единый центр финансов, магазина и склада (с сайтом или без него).
- **Единое приложение Windows и маршрутизация по лицензии:** Один компактный `AutomationControl.exe` (~29 МБ) в светлой теме `foxnext.online`, автовход по email/Google, строгая онлайн-проверка лицензии для VPS и загрузка `ComfyUI`/`FFmpeg` по требованию.
- **Двухслотовая политика сеансов (`Web + Desktop`):** Единообразно для всех тарифов (`Free`–`Lifetime`) разрешает **1 активный Web-сеанс + 1 активный Desktop-сеанс** одновременно; повторный вход на той же платформе заменяет только её предыдущий сеанс.
- **Поддержка Multi-GPU (`CUDA`, `ROCm`, `DirectML`):** Полный поиск всех GPU (`NVIDIA`, `AMD Radeon`, `Intel Arc`, `>= 6 ГБ VRAM`) и ручной выбор видеокарты в настройках.
- **Настройки → Инструменты и MCP (`find_tools` и `register_tool_or_mcp`):** Все 8 агентов автономно находят, регистрируют и вызывают инструменты; в Desktop и Self-Hosted доступны собственные MCP-серверы, а в Shared Cloud — изолированные безопасные `https://` webhook/API-инструменты (лимит 32 КБ).
- **Двухуровневое наследование ИИ, обнуление расхода квоты BYOK и немедленная очистка GDPR:** Чистое создание своих агентов с шифрованием личных ключей (`enc:v1:`), справкой `?` по бесплатному ключу Gemini (`aistudio.google.com`) и **нулевым расходом облачных токенов** в чате, Переговорной и Креативной студии; тема `Studio` по умолчанию, нейтральные к бренду правила на 10 языках с многострочным редактором, необратимое удаление истории чата с диска, 16 подсказок `?` и мгновенное удаление каталога рабочего пространства (`shutil.rmtree`) при подтверждённом самоудалении аккаунта.
- **10-язычный интерфейс без мерцания, аватар Google и 16 подсказок `?`:** Мгновенный выбор языка и LTR/RTL до отрисовки (`i18n-prepaint`), защита `MutationObserver` от циклов перевода (`window.__bfI18nTranslating`), отображение круглой аватарки Google в шапке и 16 интерактивных кнопок `?` на всех вкладках и в настройках.
- **Дневные и недельные квоты с таймером сброса и финансовый мониторинг «только для чтения»:** Настраиваемые дневные и недельные лимиты (`daily_token_cap`, `weekly_token_cap`), автоматический сброс по UTC с процентными шкалами и обратным отсчётом на дашборде (без раскрытия сырых токенов), корректные уведомления `HTTP 429` и строго read-only мониторинг входящих платежей без исходящих переводов.
- **Иерархия управления суперадмина, динамические `Annual USD` и `Storage MB`, пополнение `$1–$10` и Danger Zone:** Разделение Primary (закреплён в строке №1, защищён от удаления) и Secondary суперадминов с проверкой `Email OTP + Reason`, метрика `Online Now`, пагинация по 10 строк, живой редактор тарифов (`Monthly USD`, `Annual USD`, `Daily Cap`, `Weekly Cap`, `Tokens / mo`, `Storage MB`) с мгновенным обновлением лимита загрузки `HTTP 413` без перезапуска, пополнение `$1–$10`, табличный журнал аудита (`update_pricing_policy`, без сырых ключей), двухстрочный режим кампаний (`Publish Immediately` + `datetime-local`), 5 полноширинных пулов API, локализованная диагностика на 10 языках и самоудаление аккаунта через Email OTP с мгновенным отзывом Web/Desktop-сеансов.
- **Интерактивный граф `Spotlight`, 8 социальных шлюзов, мобильный фолбэк и кросс-постинг Meta (`∞ Meta`):** Незаметные фоновые линии (`0.10`) при наведении или клике подсвечивают только активные связи анимированным потоком, затемняют посторонние узлы (`0.28`) и размещают компактные подписи без наложений поверх карточек для 8 выходных шлюзов (`Telegram`, `Instagram`, `Facebook`, `WhatsApp`, `YouTube`, `LinkedIn`, `X`, `Reddit`) и сайта из Brand Brain; неподключённые шлюзы блокируются (`HTTP 400 gateway_not_configured` + кнопка перехода в `Настройки → Соцсети`), на мобильных экранах (`<= 768px`) показываются только нижние карточки узлов, а `Meta Accounts Center Cross-Posting` добавляет значки `∞ Meta` и отправляет API-запрос только через основного издателя Meta без дублирования (при полной независимости DM и комментариев).
- **Мобильная панель `70%`, ответы с `UUID`, `FileRegistry` и предпросмотр `HTTP 206`:** Адаптивная шторка (`<= 768px`), переходы по ответам `UUID`, изоляция файлов `FileRegistry` с очисткой `SVG` и потоковый плеер байтовых диапазонов (`media_preview.js`).
- **Единый `StorageManager` (`Google Drive drive.file`, `Cloudflare R2`, диск):** OAuth-подключение `drive.file` с шифрованием `enc:v1:`, прямая передача файлов и безопасная очистка с проверкой активных публикаций.
- **4-уровневый `MemoryManager` и редактируемый `Timeline Manifest`:** Гибридный поиск `SQLite FTS5` + 64-мерные векторы, блокировка секретов (`HTTP 422`), история версий и многосценовый видеомонтаж (`style_bible`, перегенерация одной сцены, Cloud CPU Shield и проверка `ffprobe`/`blackdetect`).
- **Google One Tap, обязательное принятие правил, заголовки безопасности и локальные шрифты:** Кросс-доменный `CORS` (`foxnext.online` и `app.foxnext.online`), однократная проверка `terms_accepted_at` (`HTTP 403 terms_not_accepted` до `#modalMandatoryTermsGate`), заголовки `HSTS`/`XFO: DENY`/`CSP` и 35 локальных шрифтов `.woff2` без обращений к внешним CDN.
- **5-часовой скользящий лимит, 12-польный Cloud Media Pool и живой курс валют:** Карточка медиа-пула из 12 полей (`span 2`, фото/аудио/видео с привязкой к `HybridComputeRouter`), выровненные шапки пулов, скользящий **5-часовой лимит** с таймером (без раскрытия токенов) и живой редактор курса (`275 000` томанов/USD).
- **Омниканальная коммерция (`70+` параллельных клиентов), универсальный OCR чеков и закрытие заказов:** По-тенантная изоляция диалогов SQLite `WAL` (`168ч` хранения в Telegram, Instagram, WhatsApp и Facebook) с нагрузочным тестом `70+` одновременных клиентов без блокировок; мультимодальный OCR чеков и строго read-only проверка активных шлюзов (`BEP-20`/`TRC-20`/`TON`, `Dodo Payments`, `Stripe`, `PayPal`, `Visa/Mastercard` через `HTTP GET` без исходящих переводов); естественные ответы `Comment-to-DM` на базе `Brand Brain` и автозакрытие физических (доставка + индекс) и цифровых (`FulfillmentService`) заказов.
- **Креативная студия Shahla Pro (`bf_creative`, 7 авторизованных инструментов):** Анализ палитры сайта (`fetch_webpage`, `web_search`), композитинг товара и логотипа с защитой изоляции тенанта (`edit_reference_image`, `HTTP 403`), чёткая RTL/LTR-типографика без искажённого ИИ-текста (`render_typography_overlay` на `Pillow`, `arabic-reshaper`, `python-bidi`), пакетный экспорт `9:16` · `1:1` · `16:9` в `FileRegistry`, синхронизированные субтитры `.srt`/`.ass` (с защитой облачного CPU) и визуальная самопроверка QA с жёстким лимитом не более `1` автоповтора.
- **Блокировка Simple Mode на мобильных, портал профиля в шапке, живая проверка бота и встроенные флажки Meta:** На экранах `<= 768px` интерфейс жёстко фиксируется в `Simple Mode` с 3-секционной панелью `70vw` (`#mobileDrawerProfileFooter` + 3-вкладочное окно `#mobileSettingsModal` для квот/выхода/GDPR-удаления, языка/темы и подключений); `#headerUserDropdownMenu` выводится в `document.body` (`z-index: 10550`) поверх `.chat-dropdowns-bar`; компактная таблица заказов `.orders-compact-table` без лишних кнопок; автоопределение языка каждого клиента во всех каналах; реальная проверка `Telegram getMe` для `Smart Support Bot` (`off` до подключения) и встроенные флажки `Meta Linked` / эксклюзивный `Primary Meta Publisher` прямо в карточках Instagram, Facebook и WhatsApp (`?v=5.4.0`).
- **Блокировка `BYOK` на Free, песочница 5 уровней (лимит 2 агента), платный Mamali, мультисайтовый краулер и автоочистка 80%/90%:** Персональные ключи `BYOK` заблокированы на тарифе `Free` (`HTTP 403` + значок апгрейда) и доступны от `Basic` и выше; пользовательских агентов строго не более `2/2` с 5-уровневой защитой `HARD DENY` (инфраструктура, финансы/лицензии, админка, прямая публикация/массовое удаление и закрытые области памяти); инструменты Mamali (`bf_platform`) доступны платным тарифам (`HTTP 403` на Free) с `web_search`, самовосстановлением тенанта, анти-SSRF защитой, подтверждением `HTTP 428`, бэкапом `.bak` и `Fernet enc:v1:`; Asghar (`bf_support`) индексирует несколько сайтов в рамках общего квотного бюджета (`25/100/400/600/1500` страниц с тегом `site_domain` + соцсети без сайта); загрузка файлов для всех 8 агентов защищена фильтром исполняемых файлов/сигнатур и 4-уровневой проверкой `ZIP` (`safe_ingest.py`); при заполнении `>= 80%` выполняется автоочистка, а при `>= 90%` отображается `#storageCriticalAlertBanner` (цель `< 60%`).
- **Локальные `MCP / Skills / Plugins` и `Local-First`:** локальная экосистема для ПК и Linux, шифрованный Vault, перенос `.fnbackup`, режим `BYOK` и локальный `ComfyUI`.
- **Усиление безопасности AppSec (`Фаза 22-C`):** Патченные зависимости без известных CVE (`fastapi`, `starlette`, `pillow`, `cryptography`, `jinja2`, `python-multipart`, `defusedxml`, `pyinstaller`), строгий `autoescape` в Jinja2, парсинг SVG через `defusedxml`, проверка ключей хоста SSH (`known_hosts` / `RejectPolicy()`), безопасные DOM API без `document.write`/`innerHTML`, защита распаковки `TAR` от symlink/traversal, проверки SSRF и путей, `persist-credentials: false` в CI и отказ от `assert` в рантайме.
- **Умная переговорная, голосовой круглый стол, контролируемая дорожная карта и провайдер-независимая векторная память (`Фаза 23`):** `Titil` автоматически отбирает только профильных специалистов (`В сессии` против приглушённого `В ожидании`), проводит поочерёдные голосовые дискуссии с индивидуальным голосом каждого агента (`gv:speakerChanged` + пульсация аватара), формирует и реально выполняет пошаговые `Дорожные карты` (`workspaces/{user_id}/roadmaps.db` с отметкой `✅ Готово`) и сохраняет `100%` локальной памяти `SQLite FTS5` + векторов при любой смене API-ключа, провайдера или модели на всех тарифах.
- **Автоматический 6-станционный QA-краулер Playwright и очистка SaaS-интерфейса (`Фаза 24`):** Пройден аудит с `0` ошибок по 6 станциям × 3 ролям × 2 разрешениям × 2 языкам + контракт `OpenAPI` и проверка `onclick` (`scripts/qa_full_crawl.py`); выровнены формы 8 соцплатформ во всех 10 языках, строго разделены календарь/хром интерфейса и язык диалога, локализованы окна инструментов и памяти (`Auto-Memory = ON` по умолчанию), подключены все 5 действий `Quick Setup` и убран технический жаргон во всех 10 локалях (`?v=5.6.0`).

---

## 3. Тарифы и редакции

| Тариф | Цена | Активные агенты | Основные возможности |
| :--- | :--- | :--- | :--- |
| **Free** | **`$0`** | **8 агентов** | Базовый дневной/месячный лимит токенов + бонус 48ч, 1 соцканал, 1 каталог, 20 МБ хранилища, локальный `ComfyUI` |
| **Basic** | **`$5/mo`** (`$50/yr`) | **8 агентов** | Расширенный месячный лимит, 10 соцканалов и каталогов, 200 МБ, Cloud Media API + перенос остатка до 3 месяцев |
| **Pro** | **`$12/mo`** (`$120/yr`) | **8 агентов** | Увеличенный пакет токенов, полная омниканальная публикация и облачные медиа + перенос остатка до 3 месяцев |
| **Pro Plus** | **`$19/mo`** (`$190/yr`) | **8 агентов** | Максимальная производительность облака для команд и масштабных кампаний + перенос до 3 месяцев |
| **Lifetime** | **`$49`** (разово) | **8 агентов** | **1 переносимая установка** (единая `AutomationControl.exe` в режиме `Local Engine` для Windows **или** Linux VPS + Smart Support Bot), 48ч тест, `BYOK`, `.fnbackup` |

---

## 4. Команды установки в одну строку

### 1) Windows Desktop — Automation Control (`PowerShell`)
```powershell
irm https://raw.githubusercontent.com/Fox-Next/Automation-Control/main/install.ps1 | iex
```

### 2) Windows — Local ComfyUI GPU Worker (`PowerShell` / `scripts/Setup-ComfyUI.bat`)
```powershell
irm https://raw.githubusercontent.com/Fox-Next/Automation-Control/main/scripts/setup-comfyui.ps1 | iex
```

### 3) Windows — Smart Support Bot (`PowerShell`)
```powershell
irm https://raw.githubusercontent.com/Fox-Next/Automation-Control/main/scripts/install-smart-support-bot.ps1 | iex
```

### 4) Linux VPS — Automation Control + Smart Support Bot (`bash`)
```bash
curl -fsSL https://raw.githubusercontent.com/Fox-Next/Automation-Control/main/install.sh | sudo bash
```

---

## 5. Интеграция с панелью (`panel_conversation_hook.py`)

Модуль `smart-support-bot/src/panel_conversation_hook.py` подключается к панели исключительно через переменные окружения (`CONTROL_PANEL_URL`, `CONTROL_PANEL_TOKEN`, `CONTROL_PANEL_ROOT`).

---

## 6. Структура репозитория

```text
Automation-Control/
├── assets/
│   └── foxnext-logo.png
├── scripts/
│   ├── Setup-ComfyUI.bat
│   ├── install-smart-support-bot.ps1
│   └── setup-comfyui.ps1
├── smart-support-bot/
│   ├── requirements.txt
│   └── src/
│       └── panel_conversation_hook.py
├── .env.example
├── .gitignore
├── ARCHITECTURE.md
├── CODE_OF_ETHICS.md
├── LICENSE
├── SECURITY.md
├── install.ps1
├── install.sh
└── README*.md
```

---

## 7. Безопасность, этика и лицензия

- Политика безопасности и Vault: [SECURITY.md](SECURITY.md)
- Принципы этичного ИИ: [CODE_OF_ETHICS.md](CODE_OF_ETHICS.md)
- Архитектура: [ARCHITECTURE.md](ARCHITECTURE.md)
- Copyright © 2026 **Fox Next**.
