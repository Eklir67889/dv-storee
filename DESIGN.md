# D&V STORE — дизайн-бриф (актуальное состояние)

## 1. Позиционирование
D&V STORE (dv-store.ru) — магазин новой и выкупленной техники в Москве. Сайт должен ощущаться как
точный, спокойный, слегка премиальный инструмент подбора, а не как витрина с кричащей скидкой.
Плотная типографика, тонкие линии 1px, минимум декоративных теней.

## 2. Тема: black & gold
- `#0b0b0b` — фон страницы (графит)
- `#101010` — альтернативные секции
- `#151515` / `#1c1c1c` — карточки и поверхности
- `#2a2a2a` — линии и границы
- `#d4af37` — золото: акцент, цены, CTA, номера, один акцент в H1
- `#f2f2f0` — основной текст, `#a5a5a0` — вторичный текст

Золото дозировано: цена, один акцент в H1, счётчики, иконки контактов.
Типографика — системный стек `Inter, Segoe UI, system-ui, -apple-system, Arial`, без внешних CDN.
H1 — `clamp(30px, 5.2vw, 54px)`, интерлиньяж 1.15, трекинг −0.01em; подписи — капитель с разрядкой 0.12–0.16em.

## 3. Структура разделов
- `index.html` — главная: hero, плитки категорий с новыми обложками, блок «О компании» с фото входа
  салона `images/store/facade_entrance.jpg`, блок заявки на выкуп (`POST /f/buyout`).
- `akcii.html` — акции и спецпредложения.
- `uslugi.html` — услуги: выкуп техники, ремонт и оплата.
- `catalog/` — 10 страниц категорий: smartphones, planshety, aksessuary, bu, vse-modeli,
  chasy-naushniki-kamery, igrovye-pristavki, noutbuki-kompyutery, tovary-dlya-doma, krasota-i-zdorove.
- `docs/` — privacy, terms, consent.
- `assets/css/` — style, categories, lp, premium, anim, nobadge.
- `assets/js/` — catalog, catalog_data, products, site, trade, motion, anim, assistant, lead, lp.
- `assets/data/` — prices.json, photos.json, own_photo_map.json, market_ipoint.json,
  ipoint_photos_manifest.json, catalog_photos_manifest.json, illustr_photos_manifest.json,
  store_photos_manifest.json.
- `images/` — products (фото товаров), ipoint (рыночные товары), illustr (баннеры), tiles (новые обложки
  категорий), brands (логотипы), store (вход), stock (фото работ), placeholder.svg.

## 4. Что изменилось в текущей ревизии
- Новые обложки категорий (`images/tiles/*.jpg`, иллюстрации `images/illustr/*.jpg`).
- Премиальная тёмная тема (black & gold): `assets/css/premium.css`, `assets/css/lp.css`.
- Раздел «О компании» с фото входа `images/store/facade_entrance.jpg`.
- Галерея салона удалена: страница-галерея и её медиа (`images/store/showcase_*`,
  `images/store/banner_new_showcase.jpg`, `images/catalog/*`) больше не входят в сборку.
- Фото товаров вынесены в `images/products/` (`own_*` — фирменные съёмки, `photo_*` — рабочие фото),
  рыночные позиции — в `images/ipoint/`.

## 5. Каталог и медиа
Каталог рендерится из `assets/data/prices.json` + `assets/js/catalog.js`.
Фото товара: `item.photo`, иначе карта `PHOTOS`, иначе логотип бренда (`images/brands/*.svg`),
иначе `images/placeholder.svg`.
Финальная карточка варианта берёт фото из `assets/js/products.js` (данные вариантов).

## 6. Источники фото и лицензии
- `images/brands/*.svg` — официальные логотипы брендов.
- `images/products/own_*` — собственные фирменные съёмки D&V STORE, лицензия владельца.
- `images/products/photo_*` и `images/store/*` — рабочие фото магазина, лицензия владельца.
- `images/ipoint/*` — фото с i-point (avito/i-point): лицензия **не подтверждена**, использовать с осторожностью.
- Фоны и стоковые иллюстрации — Pexels (free license), атрибуция ведётся в `CREDITS-photos.md`.
- `images/illustr/*` — иллюстрации с Wikimedia Commons и Pexels, авторы указаны в `CREDITS-photos.md`.

## 7. Интеграции
- Цены в реальном времени: `https://dvstore-prices.spru.run/api/prices`.
- Заявки: `POST /f/buyout` (форма `data-spru-form`), обработчик скрытого поля `_gotcha` добавляется Pages-интеграцией.
- Локальная сборка: `build_dvstore_v2.py` (Python 3.12, /home/sandbox/venv), вход — `dv_store_shop_bot/data/seed.json`
  и `/workspace/tmp/photos`. Сборка детерминирована: две сборки дают одинаковый md5 `index.html`.
- Синхронизация с live: workflow `.github/workflows/import-site.yml` тянет файлы с `https://dv-store.ru`,
  вычищает вставку Spru (строка с `spru.site/badge.js` и поле `_gotcha`) и подчищает устаревшие файлы.
