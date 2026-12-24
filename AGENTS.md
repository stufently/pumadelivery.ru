# pumadelivery.ru

Статический сайт курьерской службы Puma Delivery (Таиланд, передачи Россия ↔ Таиланд
через экипажи). Без сборщика: HTML лежит как есть, GitHub Pages публикует ветку
`main` (`CNAME` = pumadelivery.ru). Push в `main` = выкладка.

## Структура
- `index.html`, `about.html`, `reviews.html`, `<город>.html` — основные страницы.
- `blog/*.html` — статьи, `blog/index.html` — список; `uslugi/*.html` — услуги.
- `assets/css/main.min.css`, `assets/js/bundle.min.js` — собственная тема (M11).
- `sitemap.xml`, `robots.txt`, `llms.txt` — обновлять при каждом новом URL или смене title.
- `docs/CHANGELOG.md` — журнал изменений; `docs/specs/` — спеки вех, пакеты фактов
  `facts-*.md` и чекеры `check_*.py` (только stdlib, запуск из корня репо).

## Правила
- Новая статья: шапка, счётчики GA4/Метрики, header/footer — копией из соседней
  статьи; FAQ в JSON-LD = видимый текст дословно; дата в «обновлено» = `dateModified`.
- Цены, тарифы, условия доставки — только из источника владельца или первоисточника
  с датой; рублёвые цены в статьях запрещены чекером.
- Проверка: `python3 docs/specs/check_articles.py --group all`, `check_m3..m10.py`
  (`check_m6.py --group ru-th|th-ru`). `check_theme.py` сверяет с базой M11 и
  законно показывает R-TEXT/R-HEAD на правленых после M11 страницах.
- **Геолокация (решение владельца 24.12.2026):** геопозицию браузера спрашиваем только при нажатии на контакт, никогда при загрузке страницы. Это делает общий скрипт `https://geo.hqdthai.ru/v1/contact.js` (исходник: `9qw/hqdthai-images`, `geo/contact.js`). Свой вызов `getCurrentPosition` не добавлять, тег скрипта не убирать: он же подставляет город и IP в сообщение.
