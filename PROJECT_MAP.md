# PROJECT_MAP — antonovvladimirchebara-debug.github.io

## Обзор

- **Название:** корневой сайт GitHub Pages Synth Labs
- **Стек:** статический HTML/CSS, GitHub Pages
- **Назначение:** корневая посадочная страница `https://antonovvladimirchebara-debug.github.io/` с единой визуальной идентичностью `◆ Synth Labs | ИИ и технологии` и кнопками каналов Telegram, MAX и VK
- **Выходные артефакты:** `index.html`, `README.md`, `robots.txt`, ключ IndexNow, мета-теги верификации поисковиков

## Архитектура

```
/
├── index.html                              # посадочная карточка, светлая/тёмная тема
├── README.md                               # описание репозитория и каналов
├── robots.txt                              # Allow: / и sitemap витрины
├── 7c9e4b2a8f1d4e6a9b3c5d7e8f0a1b2c.txt     # ключ IndexNow — не изменять
└── PROJECT_MAP.md                          # карта проекта
```

Связанная витрина живёт в отдельном репозитории `f1h-journalist` и открывается по ссылке с корневой страницы. В этом репозитории других HTML-страниц нет.

### Потоки

1. Посетитель открывает корень GitHub Pages.
2. `index.html` показывает карточку Synth Labs.
3. Основная кнопка ведёт на витрину `/f1h-journalist/`.
4. Кнопки каналов ведут на Telegram, MAX и VK.

## Компоненты

### `index.html`

- Мета-теги Yandex и Google verification сохраняются без изменений.
- Тема через `prefers-color-scheme`: тёмная по умолчанию, светлая в light-режиме.
- Карточка по центру, `max-width: 560px`.
- Кнопки: высота `min-height: 48px`, `border-radius: 28px`, `font-weight: 600`.
- Telegram: градиент `#0E7490` → `#155E75`.
- MAX: градиент `#7C3AED` → `#6D28D9`.
- VK: градиент `#2688EB` → `#0077FF`.
- Три кнопки каналов стоят столбиком на всю ширину карточки, чтобы подписи `Telegram · Synth Labs`, `MAX · Synth Labs` и `VK · Synth Labs` не обрезались.
- Подпись: `◆ Synth Labs · Telegram | MAX | VK`.

### Каналы

| Платформа | URL |
|-----------|-----|
| Telegram | `https://t.me/F1H_journalist` |
| MAX | `https://max.ru/channel_SynthLabs` |
| VK | `https://vk.ru/journalistpro` |
| Витрина | `https://antonovvladimirchebara-debug.github.io/f1h-journalist/` |

## Хронология

| Дата | Коммит | Что и зачем |
|------|--------|-------------|
| 2026-12-30 | `1a66319` | Initial commit |
| 2026-12-30 | `aa35848` | Корневая посадочная Synth Labs, верификация Yandex/Google, IndexNow, `robots.txt` |
| 2026-12-30 | текущая ветка | Добавлена кнопка VK и подпись `Telegram \| MAX \| VK` |

## Текущее состояние

- [x] Корневая посадочная страница открывается
- [x] Светлая и тёмная тема
- [x] Кнопки Telegram и MAX
- [x] Кнопка VK `https://vk.ru/journalistpro`
- [x] Подпись `◆ Synth Labs · Telegram | MAX | VK`
- [x] Мета-теги верификации на месте
- [x] Ключ IndexNow на месте
- [x] Нет ссылок на сторонние соцсети кроме Telegram, MAX и VK; нет упоминаний аккаунтов через символ собаки

## Сборка и деплой

Сборки нет: статический сайт. GitHub Pages публикует `main`.

Локальная проверка:

```bash
python3 -m http.server 8080
```

Открыть `http://127.0.0.1:8080/`.

Проверить, что verification-файлы не менялись:

```bash
git diff main -- robots.txt 7c9e4b2a8f1d4e6a9b3c5d7e8f0a1b2c.txt
```

## Паттерны

- Кнопки каналов используют одинаковую высоту, радиус и типографику; отличается только фирменный цвет платформы.
- Текст кнопок не обрезается: `white-space: nowrap`, достаточный внутренний отступ, на узких экранах кнопки складываются в столбик.
- Подпись каналов всегда в формате `◆ Synth Labs · Telegram | MAX | VK`.

## Антипаттерны

- Не удалять и не править `7c9e4b2a8f1d4e6a9b3c5d7e8f0a1b2c.txt`.
- Не снимать мета-теги `yandex-verification` и `google-site-verification`.
- Не добавлять ссылки на сторонние соцсети кроме Telegram, MAX и VK.
- Не писать имена аккаунтов через символ собаки вместо полных URL каналов.
- Не ставить три кнопки с подписью `· Synth Labs` в трёхколоночную сетку: на карточке шириной 560px текст обрезается.

## Словарь

- **Synth Labs** — бренд техно-канала «ИИ и технологии».
- **Витрина** — сайт `f1h-journalist` на GitHub Pages.
- **IndexNow key** — файл подтверждения ключа индексации; содержимое менять нельзя.
- **VK** — канал ВКонтакте `https://vk.ru/journalistpro`.
