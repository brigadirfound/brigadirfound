# Максим (Макс Бригадир)

AI Product Builder, разработчик Telegram-ботов, сетевых open-source утилит, веб-приложений и автоматизации на LLM. В веб-разработке с 2016 года.

Проектирую и довожу до продакшена цифровые продукты: подписочные Telegram-сервисы с биллингом и трекингом, локальные браузерные сетевые утилиты без рекламы и трекеров, LLM-агенты с tool calling, сайты со статическим SEO, кросспостинг-боты, парсеры, медиа-пайплайны и браузерные 3D-игры.

- Портфолио: [brigadirfound.ru](https://brigadirfound.ru)
- Статьи и разборы: [Dev.to](https://dev.to/brigadirfound) · [DTF](https://dtf.ru/id3582842) · [Пикабу](https://pikabu.ru/@brigadirfound) · [Хабр](https://habr.com/ru/users/brigadirfound/)
- Игры в браузере: [brigadirfound.github.io/games](https://brigadirfound.github.io/games/)
- Telegram: [@brigadirfound](https://t.me/brigadirfound)
- Email: brigadirfound@gmail.com

## Избранные публичные проекты

| Репозиторий | Что внутри | Стек |
| --- | --- | --- |
| [net-path-probe](https://github.com/brigadirfound/net-path-probe) | Zero-dependency Python CLI (`v1.1.0`, MIT) для многопротокольной диагностики маршрута: живой DNS TTL (RFC 1035), ICMP, TCP/TLS 1.3, RFC 9000 QUIC/UDP Version Negotiation с кросс-проверкой второго эндпоинта (`--quic-ref`), поиск Path MTU, `--bind` и авто-вердикт (`UDP_PATH_FILTERED` / `UDP_TARGET_NO_REPLY`). **9 автотестов, CI на Linux/Windows/macOS**. | Python 3.10+ (stdlib only), RFC 1035/9000, GitHub Actions CI |
| [wifi-channel-audit](https://github.com/brigadirfound/wifi-channel-audit) | Zero-dependency аудитор загруженности каналов Wi-Fi 2.4 / 5 ГГц (`v1.0.0`, MIT): парсит EN/RU Windows `netsh wlan`, Linux `nmcli` и macOS `system_profiler`, считает `LoadScore` с перекрытием `±2` канала и 80 МГц блоками без DFS + отдельный скрипт `wifi-audit.ps1`. **CI на Linux/Windows/macOS**. | Python 3.10+ (stdlib only), PowerShell, GitHub Actions CI |
| [@mp3_for_voice_bot](https://t.me/mp3_for_voice_bot) · [кейс](https://brigadirfound.ru/cases/mp3-to-voice-bot/) | Бесплатный 4-в-1 Telegram медиа-конвертер до **150 МБ** на собственном Local Bot API Server: MP3/WAV/FLAC → голосовые с живой волной (mono 48 kHz Opus), видео → кружки 640×640, голосовые → MP3, кружки → MP4, обрезка по таймкоду (`0:45-1:30`), скорость и `loudnorm` без хранения файлов на сервере. | Python, aiogram 3, Local Bot API (Docker), FFmpeg, SQLite |
| [creator-scout-agent](https://github.com/brigadirfound/creator-scout-agent) | Автономный AI-агент поиска, антифрод-аудита и скоринга YouTube/Shorts авторов и Telegram-каналов с локальным веб-дашбордом, SQLite-памятью, **11 автотестами и 5/5 авто-эвалами PASS** (0 внешних зависимостей). [Кейс](https://brigadirfound.ru/cases/creator-scout-agent/) | Python 3 (stdlib only), SQLite, LLM API, GitHub Actions CI |
| [mtproto-faketls-tools](https://github.com/brigadirfound/mtproto-faketls-tools) | Zero-dependency JS-библиотека и CLI (`v1.1.0`, MIT): генерация и валидация FakeTLS (`0xee` + SNI) секретов, конфигов `telemt.toml` + локальный живой пробер задержек с крипто-проверкой HMAC-SHA256 и массовым ранжированием `tg://proxy` списков. [Генератор](https://ladno-proxy.cloud/generator-mtproto-proxy/) · [Проверялка](https://ladno-proxy.cloud/proverit-proxy-telegram/) | JavaScript (ESM), Node.js / Web Crypto API, `node:test` |
| [happ-routing-presets](https://github.com/brigadirfound/happ-routing-presets) · [live checker](https://brigadirfound.github.io/happ-routing-presets/) | Модульные JSON-пресеты раздельной маршрутизации (split tunneling) для РФ: банки, СБП, Ozon/Wildberries (включая CDN-домены), госсервисы и приватные LAN-подсети напрямую (`direct`). | JSON, Routing Rules, MIT |
| [personal-assistant-bot](https://github.com/brigadirfound/personal-assistant-bot) | Личный Telegram AI-ассистент: задачи, напоминания, дневник, голосовой ввод через Groq Whisper, tool calling с подтверждением действий и fallback-провайдерами. **103 офлайн-автотеста**. | Python (stdlib only), SQLite, OpenAI-совместимый API, unittest |
| [tg-max-bot](https://github.com/brigadirfound/tg-max-bot) | Кросспостинг из Telegram-канала в MAX: альбомы, HTML-разметка, кнопки-ссылки, фильтр маркированной рекламы по `erid`, защита от дублей и systemd. **47 автотестов**. | Node.js 22, grammY, MAX Bot API, `node:test` |
| [brigadirfound.ru](https://github.com/brigadirfound/brigadirfound.ru) | Личный сайт-портфолио и коммерческие страницы услуг со статическим SEO-пререндером 19 маршрутов, JSON-LD, WebGL-фоном и автодеплоем на GitHub Pages. | TypeScript, React, Vite, Tailwind CSS, GitHub Actions |
| [ghostfire](https://github.com/brigadirfound/ghostfire) | Браузерный воксельный FPS 1v1 против записи реального игрока-призрака, 6 пушек, процедурный звук Web Audio и встроенный редактор карт и скинов. [Играть](https://brigadirfound.github.io/ghostfire/) | JavaScript, Three.js, WebGL, Web Audio API |
| [games](https://github.com/brigadirfound/games) | Витрина 5 играбельных браузерных и 3D-игр (`Not a Sound`, `Ghostfire`, `Gaff Ice Duel`, `Autopark`, `S.T.A.`) на GitHub Pages. [Открыть](https://brigadirfound.github.io/games/) | Three.js, Phaser 3, JavaScript, WebGL |
| [yt-digest](https://github.com/brigadirfound/yt-digest) | CLI-утилита для массовой выгрузки расшифровок YouTube по ссылкам и поисковым запросам с фильтром просмотров и таймкодами для LLM-ресёрча. | Python, requests, YouTube Transcript API, unittest |

## Основной стек

- **Backend, боты и сети:** Python, Node.js / TypeScript, Telegram Bot API, grammY, SQLite, Linux / systemd / nginx, TCP BBR, MTProto FakeTLS, `unittest` / `node:test`
- **LLM и автоматизация:** OpenAI / Claude API, Tool Calling, Groq Whisper, fallback-цепочки моделей, RSS и веб-парсинг, n8n
- **Frontend и 3D:** React, Vite, Tailwind CSS, Three.js, Phaser 3, Godot, Web Audio API
- **Медиа и рост:** AI-видео и графика через API, ffmpeg, YouTube Shorts (428K просмотров за 28 дней), GetCourse, SEO/GEO и сквозной трекинг трафика
