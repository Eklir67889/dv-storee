# Импорт рыночных фото (D&V STORE)

Ветка `feature/media-import` — отдельная от ветки Pages-источника.

- `media/<категория>/<артикул>.jpg` — локальные копии фото (JPEG, ширина 800 px, quality 72).
- `media/map.json` — ключ позиции `brand|model|memory|color` -> относительный путь файла.

Источник: `Eklir67889/dvstore-media` (собран workflow `Import market photos`).

Публичный хостинг картинок: https://dvstore-media.spru.run/img/<категория>/<артикул>.jpg
Резервные ссылки: https://raw.githubusercontent.com/Eklir67889/dvstore-media/main/media/<категория>/<артикул>.jpg
и https://eklir67889.github.io/dvstore-media/media/<категория>/<артикул>.jpg
