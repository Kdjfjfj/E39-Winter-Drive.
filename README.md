# E39 Winter Night Drive v3.2

Мобильный браузерный прототип зимнего ночного драйва на BMW E39.

## Что обновлено
- Настоящая 3D-модель BMW E39 M5 из переданного архива (FBX + текстуры); встроенная геометрическая машина остаётся резервом, если загрузка модели не удалась.
- Сенсорное управление на Pointer Events: iPhone Safari и Android Chrome/другие современные браузеры.
- Кнопки управления закреплены внизу, размеры адаптируются под портретный и альбомный экран и safe-area.
- Процедурный звук двигателя, зависящий от скорости и газа, звук ветра/дороги и радио-шум и синтезированный тон выбранной станции. Аудио запускается после нажатия «Поехали» (ограничение мобильных браузеров).
- Настройки громкости двигателя, радио и окружения связаны с аудиодвижком.
- Добавлен базовый PWA manifest и service worker для установки на Android через браузер.

## Запуск
Открой `index.html` через локальный сервер или размести папку на GitHub Pages / другом HTTPS-хостинге. Three.js и FBXLoader загружаются с CDN, поэтому при первом запуске нужен интернет.

На Android: открыть HTTPS-ссылку в Chrome → меню браузера → «Установить приложение» / «Добавить на главный экран».
На iPhone: открыть HTTPS-ссылку в Safari → «Поделиться» → «На экран Домой».

## Важное про звук
Звук синтезируется через Web Audio API, а не является записью настоящего двигателя или лицензированным музыкальным потоком. Он динамически меняется от скорости/газа и настроек громкости. Для реального аудио-движка с записями конкретного мотора и радиотреками нужны отдельные аудиофайлы с разрешённой лицензией.

## Проверка
Проверена синтаксическая корректность встроенного JavaScript через Node.js. Полноценный запуск WebGL и проверка на физических iPhone/Android-устройствах в этой среде недоступны. FBX-модель и внешний вид материалов необходимо окончательно проверить в опубликованном браузере.


## v3.4 detail update
- Added procedural E39 exterior detail pack: multi-spoke alloy wheels, brake discs/calipers, grille slats, headlamp projectors, side trim/handles/mirrors, rear lamps, exhaust tips and badges.
- Added cabin detailing: seat stitching, console buttons/dials, pedals, door handles and speaker grilles.
- Kept geometry procedural and lightweight for mobile browsers; archive size is intentionally below 100 MB rather than padded with unused data.
